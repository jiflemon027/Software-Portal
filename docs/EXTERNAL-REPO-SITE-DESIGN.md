# Design: shipping the Software Portal as an External Repository Site

**Design version 1.1.0** (2026-12-08). Status: **decisions made** (see section 0). Not built yet.

Release Build will live in the company Git repository and be added to each BigFix
environment as an **External Repository Site** (BigFix 11.0.7+). That site is read-only in
the Console and over REST. Today's dashboards assume they own a writable custom site, so
the design has to change.

---

## 0. Decisions (2026-12-08)

| # | Decision |
|---|---|
| A | **A2.** The sqlite zip, `Sqlite-Helper.ps1` and `Assign-RoleMapping.ps1` ship as client files (`OtherFiles/`) in the Git site. Init becomes a static Task in Git. |
| B | **The config lives in the custom work site**, next to the role groups and the catalog of role-aware software installers. There is no Git default. If the work site is missing, the Prerequisites panel **creates it**, then **generates `dsp_config.json`** for the operator to upload (Manage Site Files). This replaces options B1 and B2 in section 6. |
| C | The new Git site is called **Role Smart Software**. |
| D | **Existing names are not rebranded**, because too much of this is in production. Unchanged: "Dereso", the "DSP" titles, the MIME fields, the work site name **Dereso Software Portal**, Analysis and property names, and `EC\SoftwarePortal`. Only the *new* Git site gets the new name. |
| E | All prod endpoints that need roles are on 11.0.7+. |

---

## 1. Core idea: two sites

| Site | Type | Contents | Who changes it |
|---|---|---|---|
| **Content site** "Role Smart Software" (Git) | External Repository Site | Dashboards, Analyses, static Tasks/Fixlets, client files | A commit to the Git repo |
| **Work site** "Dereso Software Portal" | Custom site, one per environment | Everything the dashboards create: role computer groups, Assign tasks, the installer catalog, and `dsp_config.json` (uploaded by the operator) | The dashboards, over REST, plus the operator |

The existing custom site **Dereso Software Portal** becomes the work site. Its role
groups, tasks and policy actions keep working, so nothing already published has to move.
The content site therefore needs a **different name**. On dev it is currently
`SoftwwarePortal` (the name has a typo: double w).

---

## 2. What dev looks like today (checked 2026-12-04)

- The repository site `SoftwwarePortal` (`ESM-Technology/SoftwarePortal.git`, branch `main`) already exists. It holds:
  - the 4 Analyses (1756, 46390, 46458, 46702);
  - 2 SSA Tasks (10001, 10002) and 3 Baselines;
  - both dashboards.
- `Dereso Software Portal` (custom) **also** holds copies of the same Analyses.
- **This already breaks the dashboards.** Each property name now exists twice, for example
  "Client Prefetch Port" and "Saved Roles" in both sites. The Role Manager looks properties
  up with a singular `bes property whose (name of it = "...")`, which fails on a
  non-unique match. The error is swallowed, so the result is just empty. This affects 8
  lookups (port, saved roles, root prerequisites and others).
- The Repository Cache Analysis in the repository site evaluates on the root server (GPBFS
  reports port 52311). So root-server-only Analyses do work from a repository site.
- Client versions on dev:
  - 19 on 11.0.7.61
  - 2 on 11.0.6.137
  - 1 on 11.0.5.204

  **Repository-site content only reaches 11.0.7+ clients.** Check prod before cutover.

---

## 3. Inventory: everything that assumes a writable site

| # | What | Today | Problem in a repository site | Proposed |
|---|---|---|---|---|
| 1 | Role computer groups | `POST computergroups/custom/<site>` | Groups cannot be created there | Work site (no change) |
| 2 | Assign Role Mapping tasks | `POST/PUT tasks/custom/<site>` | Read-only | Work site (no change) |
| 3 | Role policy actions | `POST actions`, targeted with `member of group N of site "<site>"` | Not affected (actions are not site content) | Target relevance names the work site (no change) |
| 4 | Init RoleDB task | Generated with the port baked in, `POST/PUT tasks/custom/<site>` | Read-only; a static file cannot hold a per-environment port | **Decision A** |
| 5 | Sqlite zip, `Sqlite-Helper.ps1`, `Assign-RoleMapping.ps1` | Uploaded or staged into `wwwrootbes\Uploads\CustomRepository`, downloaded by prefetch with a pinned SHA1 | None, but it is the most fragile part of setup (port, whitelist, hash pin) | **Decision A** |
| 6 | `dsp_config.json` | Site file in the custom site, uploaded by hand, read through `site/custom/<site>/file/<id>` | Can't be uploaded to the repository site | **Decision B** |
| 7 | Analyses | Imported into the custom site | Duplicates break the singular lookups (section 2) | Content site only. Lookups made plural and site-aware |
| 8 | Dashboards | Imported into the custom site | None: they belong in `NonClientFiles/` | Content site only |
| 9 | Fixlet Console copy/edit/delete | Writes to whichever custom site is selected | Repository sites must not be selectable targets | Filter target sites to `custom site flag` |
| 10 | Hard-coded site name | `PORTAL_CONFIG.siteName` and `DSP_CONFIG_SITE` = "Dereso Software Portal" | Two names are needed now | `CONTENT_SITE` (discovered), `WORK_SITE` (configurable) |

---

## 4. Dashboard changes (both decisions aside)

1. **Two site names.**
   - `CONTENT_SITE` is discovered at load time: the site that holds the Analysis
     "Dereso SWD Repository Cache" and is not a custom site. Then no environment-specific
     name has to be built into a file that comes from Git.
   - `WORK_SITE` defaults to "Dereso Software Portal" and can be overridden by `workSite` in
     the config.
   - The Prerequisites panel shows both, plus a red error if the work site doesn't exist.
2. **Property lookups become plural and site-aware.**
   - Query `bes properties whose (name of it = X and display name of site of source analysis of it = CONTENT_SITE)`.
   - If that finds nothing, fall back to any site, so environments mid-migration still work.
   - This also fixes dev today.
3. **Every write goes to `WORK_SITE`**: groups, tasks, the Init task, and the config
   override.
4. **The Fixlet Console offers only custom sites as write targets.** A repository site
   can still be a source site.
5. Version bumps: Role Manager → **v2.13.0**, Fixlet Console → **v1.3.0** (behaviour change).

---

## 5. Decision A: how endpoints get sqlite3, Sqlite-Helper.ps1 and Assign-RoleMapping.ps1

**A1: keep today's method (prefetch from wwwrootbes).** The Init task is still generated
into the work site with the port baked in. Setup still needs the zip upload, the download
whitelist, script staging and SHA1 pins. Nothing changes for endpoints.

**A2 (recommended): ship them as client files in the content site (`OtherFiles/`).**
- Every subscribed client receives them in `__BESData\<content site>\`, verified by the site gather.
- **Init becomes a static Task in Git** (`Fixlets/Tasks/`). It copies or extracts from its
  own site folder, with no prefetch, no port and no whitelist. Updating the scripts is a
  commit.
- The policy action copies `Assign-RoleMapping.ps1` from
  `client folder of site "<content site>"` instead of downloading it.
- The following go away:
  - setup steps 1 and 4 (upload and whitelist; stage and verify hash);
  - the port-literal problem: prefetch URLs must have the port written in;
  - the `createfile` hash drift: staged files don't match a hash pinned from the local copy.
- Costs:
  - The 6.5 MB zip goes to every subscribed computer once, though Init needs it on those computers anyway.
  - Endpoints must be subscribed to the content site, and must be 11.0.7+.
  - The sqlite zip and its exe are stored in Git (use Git LFS if the company repo requires it).
- Root server: it is also a client, so the same Init task covers it.

## 6. Decision B: where `dsp_config.json` lives

**B1: Git only.**
- The default file is in `NonClientFiles/dsp_config.json`, read through `site/external/<content site>/files`. The dev REST server lists repository-site files at that path.
- Settings → Generate JSON produces the text to commit.
- One source of truth, reviewed through Git, but every change waits for a commit and a gather.

**B2 (recommended): Git default plus an optional work-site override.**
- Same Git default as B1.
- If the work site has a `dsp_config.json`, it replaces the default as a whole file (not merged key by key, so there are no surprises).
- An environment can then differ, for example in its regions, without a branch per environment. The override is still uploaded by hand (Manage Site Files), as today.
- The Settings tab shows which file is in effect.

---

## 7. Repository layout (Release Build → Git)

HCL's layout is required. Content in other folders is not published, and every `.bes` file
needs an ID prefix.

```
Fixlets/
  Analyses/1756- Dereso SWD Repository Cache.bes
  Analyses/46390- Dereso SWD.bes
  Analyses/46458- Dereso SWD Role Publication.bes
  Analyses/46702- IDP Users and Groups.bes
  Tasks/10001- Deploy the latest version of BigFix Self-Service Application on Windows (v3.4.2).bes
  Tasks/10002- DSP_SSA Custom Settings- v 1.0.1.bes
  Tasks/10010- Initialize Current User and UserRole DB.bes        (A2 only)
NonClientFiles/
  fixlet_role_manager.ojo
  fixlet_console.ojo
  dsp_config.json
OtherFiles/                                                       (A2 only)
  sqlite-tools-win-x64-3530100.zip
  Sqlite-Helper.ps1
  Assign-RoleMapping.ps1
docs/SETUP.md          (ignored by BigFix, kept for admins)
```

- Not committed: `.rc/`, `sqlite_util/SQLite_dlls.zip` and `System.Data.SQLite.zip`
  (retired), the SSA Dashboard `BFArchive.exe`/zip (separate deliverable), and
  `DownloadWhitelist.txt` (A2 only).
- Before every commit, run the `<GroupRelevance>` check: one such file blocks the whole
  site.

## 8. Migration (environments that already have the custom site)

1. Add the content site and subscribe the relevant computers to it.
2. Import nothing more into the work site. **Delete the work site's copies** of the four
   Analyses and both dashboards, which removes the duplicate properties.
3. Activate the content site's Analyses.
4. A2 only: run the new Init once everywhere. Old prefetch-based Inits can stay until then.
5. Existing groups, Assign tasks and policy actions stay in the work site. Re-Publish each
   role once so its action uses the new script source (A2).

## 9. To verify live on dev before building

- [ ] The Init task can read its own site's `OtherFiles` from `__BESData\<content site>\`, and a SingleAction can read the same files through `client folder of site`.
- [ ] Analyses in a repository site can be activated from the Console.
- [ ] The `display name of site of source analysis` filter behaves the same in the console's dashboard relevance engine.
- [ ] A dashboard running from a repository site can create a custom site (`POST sites`). This needs an operator with the right to create custom sites. If it can't, the panel shows manual steps instead.
- [ ] Replace dev's `SoftwwarePortal` with **Role Smart Software** (it means deleting and re-adding the site; site identity = URL + branch).

## 10. Work site setup (Prerequisites panel, decision B)

1. **Check** whether the custom site `Dereso Software Portal` exists. If it doesn't, offer **Create work site**, which runs `POST sites` with a `<CustomSite>` body. Then subscribe computers: all computers, or as the operator chooses.
2. **Check** whether `dsp_config.json` is in the work site. If it isn't, show **Generate config** (the existing Settings → Generate JSON). Upload stays manual (Manage Site Files), because site-file writes over REST did not work on this server (2026-11-17).
3. Save, Publish and the Fixlet Console are blocked until both checks pass. This follows the same pattern as the v2.12.3 "Root server initialised" check.
