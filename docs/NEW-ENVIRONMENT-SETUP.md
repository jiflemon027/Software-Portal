# Dereso Software Portal: New Environment Setup

**Runbook version 1.0.0** (2026-12-03). Matches Role Manager **v2.12.3** and Fixlet Console **v1.2.1**.

This runbook installs the Software Portal role pipeline on a BigFix environment that has never had it.
It is based on the production pilot of 2026-12-02. Do the steps **in order**. Each step has a check
that must pass before you move on, because several failures in this pipeline do not report an error.

All files come from the `Release Build` folder (paths below are relative to it).

---

## How the pipeline works

1. **Role Manager → Save** sends an action to the **root server**. That action writes the role's username list into
   `BES Client\EC\SoftwarePortal\RolePublish.db` on the root server.
2. **Role Manager → Publish** creates three objects for each role (and region):
   - Computer Group `DSP Role [Region] - <Role>`, whose members are the computers where a listed user is logged on.
   - Task `Assign Role Mapping [Region] - <Role>`.
   - Policy action `DSP RoleMap [Region] - <Role>`, which reapplies daily and has no end date.
3. On each endpoint, the policy action runs `Assign-RoleMapping.ps1`. The script writes a row to the
   `Map` table of `RoleAwareness.db`. The Software Portal offers then read that row.

Steps 1 and 3 both need `Sqlite-Helper.ps1` and `sqlite3.exe` on the machine where they run, and that
includes the **root server**. Those files are installed by the **Init RoleDB** task.

---

## Before you start

- You need a BigFix console operator with authoring rights on the **Dereso Software Portal** custom site.
  The operator also needs rights to target the root server's computer.
- You need write access to the root server's `wwwrootbes\Uploads\CustomRepository\` folder.
- Find the root server's **port** (52311, 53311, …). The dashboards read it from the masthead
  automatically. You only need it yourself for the download whitelist (step 1).

---

## Step 1: Root server files

| Do | Check |
|---|---|
| Copy `sqlite_util/sqlite-tools-win-x64-3530100.zip` to `<wwwrootbes>\Uploads\CustomRepository\sqlite_util\` on the root server | File present. SHA1 `184d4d0b75cd75c2118fb22a1727e9220f843b98`, size 6,511,283 bytes |
| Merge `DownloadWhitelist.txt` into the root server's download whitelist. **If the port is not 52311, edit both lines to your port first** | The whitelist file contains lines for `127.0.0.1:<port>` |

`sqlite_util/SQLite_dlls.zip` and `sqlite_util/System.Data.SQLite.zip` belong to the retired DLL method.
They are **not** needed.

## Step 2: Analyses

Import these into the **Dereso Software Portal** site, then **activate** each one:

| File | Target | Used for |
|---|---|---|
| `Analyses/1756- Dereso SWD Repository Cache.bes` | Root server only (gated on `main gather service`) | Port lookup, staged-file check, **Role Manager Root Prerequisites** (property 4, new in v2.12.3) |
| `Analyses/46458- Dereso SWD Role Publication.bes` | Root server only | "Saved Roles": what Save wrote to RolePublish.db |
| `Analyses/46390- Dereso SWD.bes` | Endpoints that have RoleAwareness.db (i.e. after Init) | users, mappings, sources and regions read from RoleAwareness.db |
| `Analyses/46702- IDP Users and Groups.bes` | Optional | Identity-provider reporting (needs BigFix 11.0.7 clients) |

**Upgrading an existing environment?** Re-import **Repository Cache** so that it gains property 4.

**Check:** in the console, each Analysis shows results from its target within about 5 minutes.

## Step 3: Shared config and dashboards

| Do | Check |
|---|---|
| Add `config/dsp_config.json` as a **site file** of **Dereso Software Portal** (console: *Manage Site Files*). The dashboards cannot upload it over REST. | The site lists `dsp_config.json` |
| Import `dashboards/fixlet_role_manager.ojo` and `dashboards/fixlet_console.ojo` into the site. **Never open or save .ojo files in VS Code**, because it corrupts them. | Each dashboard shows its version badge (top right): v2.12.3 / v1.2.1 |
| Open Role Manager → **Settings** | The role list loads from `dsp_config.json` |

## Step 4: Stage the endpoint script

In Role Manager → Roles → **Prerequisites**, click **Stage endpoint script on root server**.
This puts `Assign-RoleMapping.ps1` in `Uploads\CustomRepository\SoftwarePortal\rolegroups\`.

**Check:** on the root server, run:

```powershell
Get-FileHash "<wwwrootbes>\Uploads\CustomRepository\SoftwarePortal\rolegroups\Assign-RoleMapping.ps1" -Algorithm SHA1
```

The result must be `EEEAE841D9CC88D411C0B935AF890F2B4F3A9AAD`, and the file size must be **9674** bytes.
If it differs, endpoints will fail to download the script.

That would be a developer fix: re-pin `bes/Assign-RoleMapping.bes` and the dashboard template
from the *staged* file. Never pin from a hash of the local copy, because staging does not write the
file byte-for-byte.

## Step 5: Publish the Init RoleDB task

Prerequisites → **Publish Init RoleDB task**. This creates
**Initialize Current User and UserRole DB (2.1.0)**, with this environment's port written into its
download link. Do **not** import an older Init `.bes`. Older versions do not install
`Sqlite-Helper.ps1`.

**Check:** the task is in the site and its title ends in **(2.1.0)**.

## Step 6: Run Init on the root server

Deploy **Initialize Current User and UserRole DB (2.1.0)** to the **root server's own computer**.

**Check:** wait up to 5 minutes, then click **Recheck**. Prerequisites → **Root server initialised** should show ✔.

*If you skip this step, every Save fails with exit code 5401 and no RolePublish.db is ever created.*

## Step 7: Run Init on endpoints (pilot first)

Deploy the Init task to one pilot machine. Roll it out more widely only after that machine passes step 10.

**Check on the endpoint:** all three files must exist.

```powershell
$bes='C:\Program Files (x86)\BigFix Enterprise\BES Client'
"$bes\EC\SoftwarePortal\RoleAwareness.db","$bes\EC\SoftwarePortal\Sqlite-Helper.ps1","$bes\EC\sqlite\sqlite3.exe" | % { "{0} {1}" -f (Test-Path $_), $_ }
```

## Step 8: Save each role

In Role Manager → Roles, pick the role and region (identity), enter the usernames, then click **Save**.

**Check:**
- The `DSP RoleSave - …` action shows **Fixed**. Since v2.12.3, any script error shows as **Failed**.
- `BES Client\EC\SoftwarePortal\RolePublish.db` exists on the root server.

## Step 9: Publish each role

Click **Publish**.

**Check:**
- Computer Group `DSP Role [Region] - <Role>` exists.
- Task `Assign Role Mapping [Region] - <Role>` exists.
- Policy action `DSP RoleMap [Region] - <Role>` exists and is **Open** with **no end date**.

A role published with Role Manager older than v2.12.2 has an action that expires after about 2 days.
Publish it again once.

## Step 10: Verify on the pilot endpoint

The pilot user must be the **only** logged-on user. A disconnected RDP session still counts as logged on.
The username (lowercase) must match an entry in the role.

| Check | Expected |
|---|---|
| Group membership | The computer appears in `DSP Role [Region] - <Role>` |
| Assign task relevance | **True** |
| Policy action status for this computer | **Fixed** |
| `Map` table | One row for the user, role and region |

```powershell
& "$bes\EC\sqlite\sqlite3.exe" -header "$bes\EC\SoftwarePortal\RoleAwareness.db" "select * from Map;"
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No `RolePublish.db` on the root server after Save (action Fixed before v2.12.3, Failed from v2.12.3) | Root server never ran Init: exit **5401** (no Sqlite-Helper.ps1) or **5402** (no sqlite3.exe) | Step 6, then Save again |
| Save says "root server Computer ID not resolved" | The `BES Relay Service Installed` property does not report "BES Root Server" for exactly one computer | Fix that property / remove duplicate root-server entries |
| Assign task relevance **False** on an endpoint | Missing Sqlite-Helper.ps1 (older Init), or not exactly one logged-on user | Run Init 2.1.0 (step 7); sign out other sessions |
| Policy action shows **Expired** | Published before v2.12.2 | Publish the role again |
| Policy action stuck on download | Staged script hash differs from the pin (step 4) or the whitelist is missing the port (step 1) | Re-check steps 1 and 4 |
| Role group never gains the computer | Username typed differently from the logged-on name | Compare lowercase `quser` output with the role's user list |
| Prerequisites shows "Status unknown" | Repository Cache Analysis not re-imported/activated (property 4 missing) | Step 2 |

## Exit codes (Upsert-RolePublish.ps1, the Save action)

| Code | Meaning |
|---|---|
| 5401 | Sqlite-Helper.ps1 not found |
| 5402 | sqlite3.exe not found |
| 5410 | Payload missing or invalid (bad JSON, blank role or published_by, users not an array) |
| 5411 | More than 5000 users in one role |
| 1 | Unexpected error writing to the database (see the [ABORT] line in the output) |
