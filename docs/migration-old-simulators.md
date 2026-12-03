# Migrating a simulator of an old install (opensim-debian layout) to v3

Operator steps around `opensim import --simulator`. Nothing here is run without the typed go of the owner of the server.

Facts known (inventory 2026-11-15, residences): Debian 12, core 0.9.2.2 on mono, `/opt/opensim` layout, files owned by `magic`
(mode 640), one `screen` session per simulator as user `magic`, no systemd unit for the simulators, an hourly cron
(`/etc/cron.hourly/opensim` running `opensim start`) that restarts what is down.

Read on residences 2026-11-17 (read-only, Olivier's go typed in the session): the facts below marked "residences". Marked **verify** = still to check.

## 0. Before

- Backup done and checked (DB dump gzip -t, OAR, config tar): see `old-backup` results in `/var/backups/<short>/magic/opensim-charm/`.
- v3 packages installed on the server (they create the user and group `opensim`); the target grid exists on the machine (plan against it, not against a test grid).
- Plan read and accepted: `opensim import --simulator FILE [--simulator FILE …] GRID` (plan only, nothing written).
- When the grid runs on another server: an API key of the grid's engine, made there (`sudo -u opensim opensim api-key create SIM-HOST`, shown once),
  and the address of that engine's API, reachable from this server. With them, the import gives the console of each simulator to the grid
  (step 3). The key is given in `OPENSIM_GRID_API_KEY` or typed when asked, never on the command line.

## 0b. What the plan does before writing (engine f6478f4, CLI fe35af0)

- The plan starts with a backup of the source (`backup` in the plan): the databases named by the ini (here the simulator's own, `osestate`,
  `osgloebit`), with the credentials of the ini, the config and its includes, the region files, in
  `/var/backups/opensim/<grid>/<sim>/<grid>-<sim>-<stamp>-source.tar.gz`. A source alone: `opensim backup --simulator FILE [GRID]`.
  The disk needs the room: residences has 24 GB free on `/` (13 GB used; `/var/backups` is on it), `var/cache` of the 8 sims is 4.8 GB in total
  (reaction 1.7 GB, residences 1.3 GB, rebelle 0.9 GB, refraction 0.5 GB, regain 0.4 GB, reality 0.1 GB, recital and rehab 41 MB each), the databases 49-60 MB each.
- The script state (`ScriptEngines` of the old cache folder) is copied to the new simulator's data folder; `--no-scripts` skips it. It needs the read access of step 1
  on `/opt/opensim/var/cache`.
- Modules (engine 69dd8a1): the scan looks only at this core's bin and its modules folder (`/usr/share/opensim-modules/<core>/`, here `0.9.3.0`). A module the kit packages
  gives `import-module-package` ("install its package, add <name> to EnabledModules of w4os.conf, or leave the setting out"); another gives
  `import-module-missing` naming the lowercase folder `<ModulesRoot>/<core>/<name>`. A module is built for a version of OpenSimulator: an old DLL (core 0.9.2.2) is never copied.
  For residences, each of the 8 sims reports the same three:
  - `OpenSimSearch` ([Search] Module), `import-module-package`: `sudo apt install opensim-0.9.3.0-opensimsearch` (the fork, built for 0.9.3.0), then `opensimsearch` in `EnabledModules`.
  - `Gloebit` ([Economy] economymodule), `import-module-package`: `sudo apt install opensim-0.9.3.0-gloebit` (the official build for 0.9.3.0, checked by hash), then `gloebit` in `EnabledModules`.
  - `DTLNSLMoneyModule` ([Economy] EconomyModule), `import-module-missing`: not used any more (owner's decision 2026-11-17: every region uses Gloebit); the old install has
    no DLL for it, it never loaded there. Leave the setting out; ignore the notice.
  The packages install into `/usr/share/opensim-modules/0.9.3.0/opensimsearch` and `/gloebit` (not loaded until enabled).
- Shared databases (`osestate`, `osgloebit`) are dumped once per import; each simulator's backup keeps its own copy.
- `opensim start` refuses a simulator whose http port is still taken (`port-taken`): a second guard after step 2.4.

## 1. Read access for the import (user `opensim` reads files of `magic`)

What the import reads (all checked first; unreadable paths are listed in the plan, none on the local copy): the simulator's ini and its includes
(`/opt/opensim/etc/grids/<Grid>/*.ini`, `config-include/*.ini`), its region files (`sims/<sim>/regions/*.ini`), the module DLLs of the old install (next to the
config, or its BinDir), `/opt/opensim/var/cache/<Grid>/<sim>` (script state), and the databases named by the ini (read with its credentials, nothing from `magic`'s account).
Residences: nothing to grant. The config files are mode 644 and the folders 755 (`/opt/opensim/etc`, `var/cache`, `var/data`, the sims'
configs and regions, the DLLs of the grid folder), owner `magic:magic`; `setfacl`/`getfacl` are installed; the user and group `opensim` do not
exist yet (the v3 packages create them). Do the check below once the packages are installed; the ACL is the answer for a server where the
files are 640. Other servers: **verify** the modes the same way (`stat -c '%A %U:%G %n'`).

The import reads: `/opt/opensim/etc` (opensim.d, grids/<Grid>/ with its includes and `sims/<sim>/regions`), and, for the copy of
the script state, `/opt/opensim/var/cache/<Grid>/<sim>` and `/opt/opensim/var/data/<Grid>/<sim>`.

Grant (ACL, removable, changes no owner or mode):

```bash
sudo setfacl -R -m u:opensim:rX /opt/opensim/etc /opt/opensim/var/cache /opt/opensim/var/data
sudo -u opensim test -r /opt/opensim/etc/opensim.d/SIM.ini && echo readable
```

Remove, once the import is applied and checked:

```bash
sudo setfacl -R -x u:opensim /opt/opensim/etc /opt/opensim/var/cache /opt/opensim/var/data
getfacl -R /opt/opensim/etc | grep -c 'user:opensim'   # 0
```

- Needs the `acl` package (installed on residences). If absent, `sudo apt install acl`, or the fallback below.
- Fallback without ACL: `sudo usermod -aG magic opensim` (the files are group `magic`, 640 gives the group read; directories need `x` for
  the group, **verify** they are 750 or more). Remove with `sudo gpasswd -d opensim magic`. A group stays in effect for new logins of
  `opensim` only: the engine API running as `opensim` must be restarted.
- Nothing is made world-readable; the DB passwords in the ini files stay unreadable to others.

## 2. Stopping an old simulator (one at a time) and keeping it stopped

How it runs on residences: 8 `screen` sessions of user `magic`, named as the simulator (`residences`, `reaction`, `reality`, `rebelle`, `recital`,
`refraction`, `regain`, `rehab`), each `mono OpenSim.exe -inifile=/opt/opensim/etc/opensim.d/<sim>.ini`; no systemd unit, no crontab;
`/etc/cron.hourly/opensim` (a symlink to `/opt/opensim/lib/cron.hourly/opensim`) runs `sudo -u magic /opt/opensim/bin/opensim start >> var/logs/cron.log`.
`opensim start` (no argument) starts every `etc/opensim.d/*.ini` and `etc/simulators-enabled/*.ini` (that last folder does not exist) whose
`screen` session is not already running. So a simulator is kept from restarting by taking its `opensim.d/<sim>.ini` out of the `*.ini` glob.
`opensim stop SIM` (the old script) warns the users, sends `shutdown` to the console and then runs `screen -x`, which attaches interactively:
do not use it from a script; send `shutdown` through the screen instead.

Per simulator `SIM`, as `magic`:

1. Keep it from restarting first (the cron may fire during the stop): `mv /opt/opensim/etc/opensim.d/SIM.ini /opt/opensim/etc/opensim.d/SIM.ini.migrated`
   (a symlink to `../grids/Speculoos/sims/SIM.ini`; the target stays untouched; `.migrated` is not matched by `*.ini`).
2. Warn, then shut down through the console, and wait for the end of the process:
   `screen -S SIM -X stuff "alert The simulator restarts in 5 minutes"$'\r'`, later `screen -S SIM -X stuff "shutdown"$'\r'`; wait until
   `screen -ls | grep -w SIM` and `pgrep -f "opensim.d/SIM.ini"` are empty. (A `screen -X stuff` line is cut near 100 characters: short commands only.)
3. Check that the ports are free: `ss -ltnup | grep -E ':(HTTPPORT|REGIONPORT)\b'` (empty). Ports: residences 9044/9079, reaction 9033/9075,
   rebelle 9034/9076, refraction 9035/9158, reality 9041/9087, regain 9037/9082, rehab 9042/9083, recital 9040/9077.
4. Enable and start the new one: `opensim enable GRID.SIM`, `opensim start GRID.SIM`; check `opensim status`, the log, a login on the region.

Rollback (new one not good): `opensim stop GRID.SIM`, `opensim disable GRID.SIM`, `mv SIM.ini.migrated SIM.ini`; the next hourly cron starts the old one, or
`/opt/opensim/bin/opensim start SIM` as `magic`. The database is the same: nothing to restore unless the new one wrote bad data (then the dump of step 0).

## 3. After

- The console of each simulator given to the engine of the grid, when the grid runs on another server: done by the import when it ran with
  `--grid-api http://GRID_HOST:PORT/api` and a key; else, or again, `OPENSIM_GRID_API_KEY=… opensim simulator console-handover SIM… --grid-api http://GRID_HOST:PORT/api`.
  Each simulator keeps its own console user and password; the grid keeps them under the address its regions give the simulator (`IP:port`) and
  reaches the console there: its console port must be open to the grid server. Check on the grid server: `sudo -u opensim opensim api GET /simulators`
  shows `consoleUser` and `consolePort` for it.
- Remove the ACL if one was granted (step 1).
- Old install kept untouched for a while (rollback); the cron stays disabled for the migrated simulators.
- Delete the scratch copies of the config (they hold DB passwords).

## Order and limits

- A simulator at a time, the smallest first (recital, rehab), then the others of the same server; `residences` last (the one that carries most).
- One server per day; no change on the grid (Robust) and its welcome simulator until the helpers move.
- A simulator restored alone keeps the grid's databases (engine), with a check of the estates: read the plan's notice.

## Estates (read 2026-11-17)

- The grid's Robust (grid.speculoos.world, 2.x era, core 0.9.3.0) provides the estate service: `EstateDataService = ...EstateDataRobustConnector` on the
  private port 8003 (log: "Loading EstateDataRobustConnector on port 8003", stored in `osrobust`, EstateStore migrations at revision 36); `ufw` already opens 8003 to the simulator hosts.
- The simulators do not use it: `[EstateDataStore] LocalServiceModule = ...EstateDataRemoteConnector` is commented out in `GridCommon.ini`, so each uses the local
  `EstateDataService` with `EstateConnectionString = ...Database=osestate` on `estate.speculoos.world` (resolves to the grid host, 95.217.6.1): one shared database `osestate`, in the
  MariaDB of the grid, outside Robust.
- Wanted (owner): three estates (mainland, residences, one private for redoutable, owned by Susannah Avonside), served by Robust for the whole grid.
- Counted 2026-11-17 (SELECT only, as `magic` on the grid host): `osestate` (the live one, what the simulators use) has 9 estates, 99 region links, 8 managers, 1 user, 114 bans:
  100 Speculoos (78 links), 101 Diverse City (1), 102 Michellie (1), 106 Gudule Privates (3), 107 Speculoos Residences (8), 112 My Estate (0), 117 Speculoos Estate (7),
  118 (no name, 0), 119 Susannah Estate (1, owner 09b77a1c-..., Redoutable). `osrobust` holds an older copy of the same tables: 7 estates (no 118, no 119), 98 links;
  Residences has 9 links there (8 in osestate), Speculoos Estate 6 (7), and Redoutable is in estate 107 there, 119 in `osestate`.
  The grid has 25 regions in its region table, so most of the 99 links are regions that no longer exist.
- Done 2026-11-17 (owner's go): Robust's `[DatabaseService]` got `EstateConnectionString` (the `osestate` one, as the simulators have it), backup `Robust.HG.ini.bak-<stamp>`;
  fresh dumps of `osestate` and `osrobust` made first (`/var/backups/grid/magic/opensim-charm/speculoos/grid-osestate-20261117-171726.sql.gz`, `grid-osrobust-...`); Robust restarted
  (console `shutdown`, `opensim start speculoos`): `EstateDataRobustConnector` now serves `osestate` on 8003. In the simulators the effective setting is
  decided by `config-include/GridHypergrid.ini` (not by `GridCommon.ini`, whose line is commented): its `[EstateDataStore] LocalServiceModule` is now
  `OpenSim.Services.Connectors.dll:EstateDataRemoteConnector` on residences, redoutable, grid and grandplace (`.bak-<stamp>` beside each). It takes effect when each simulator restarts.
- Cleaned 2026-11-17 (owner's go): the 77 links of `osestate.estate_map` to regions absent from Robust's region table deleted (dump before: `grid-osestate-20261117-204850-before-cleanup.sql.gz`);
  22 links remain: 100 Speculoos 7, 106 Gudule Privates 3, 107 Residences 8, 117 (dev, still named "Speculoos Estate") 3, 119 Susannah 1. Long Loris, Petite Place and Something Something
  are test regions of v3 servers, in no estate on purpose. Empty estates still there: 101 Diverse City (1 manager), 102 Michellie (3 managers), 112 My Estate, 118 (no name).
- Then (owner's go): estate 117 renamed "Speculoos Beta" (its regions Alicia, Beta, Dev), the four empty estates 101, 102, 112, 118 deleted with their managers, users, groups and bans.
  `osestate` now holds 5 estates: 100 Speculoos (7 links), 106 Gudule Privates (3), 107 Speculoos Residences (8), 117 Speculoos Beta (3), 119 Susannah Estate (1); 4 managers, 65 bans.
- Left: the three estates wanted (clean `osestate`: the empty estates 112 and 118, the links to regions that no longer exist), and the region that moved estate (Redoutable is 119 in `osestate`).
- A migrated (imported) simulator keeps whatever the grid's includes say: the migration must check `EstateDataStore` in the effective config of the plan.

## Lessons from grandplace (2026-11-19)

- A simulator moved to the packages must get the plugin build made for its core version (`opensim-0.9.3.0-opensimsearch`): the old DLL fails to load on 0.9.3.0
  (Mono.Addins version) and every search ends in "Unable to search".
- Settings of the old config to report in the new files: `[Search]` (Module, SearchURL), `[DataSnapshot]` (one `DATA_SRV_<name>` per register.php, the name is free),
  `[Economy]`/Gloebit (key and secret in a separate include with restricted rights, included once), `[Messaging]` (offline module and its URL).
- After a restart, the simulator registers itself with each `register.php` at startup and the helper then pulls its data: a search made within the first minutes finds nothing.
  Check the web server log for a 200 on `register.php`, then search again later.
- A leftover `DTLNSLMoneyModule` can remain in the interpreted `[Economy]` of an old install (residences): to clean up separately.
- Never test a development build (`beta.x+y`) on a live simulator; live ones take the apt `stable unstable` packages only.
