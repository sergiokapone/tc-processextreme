# ProcessExtreme — a task manager as a file system in Total Commander

**ProcessExtreme** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that replaces the old *procView* / Task Manager plugin. Processes, services and network connections are files and folders, so you sort, filter, copy and act on them with the keys you already know. Windows' own calls only: no driver, no installer, no administrator rights needed to look.

- **Processes** as rows `name [pid]` with the real icon of the program (yellow badge = suspended, red = not responding). Columns: *Status, PID, CPU %, Memory, Threads, User, Description, Parent* by default; more in the column picker (PPID, working set, commit, peak, handles, I/O per second, started, run time, company, command line, path, priority, architecture, integrity, services, window, session, CPU time, version, connections). Numbers sort as numbers. For svchost the description lists the services it hosts.
- **Enter** on a process opens its folder: *Overview, Environment, Modules* (DLLs, F5 copies the file), *Threads, Connections*.
- **F3** is a full report: file, command line, parent, user, integrity, memory, I/O, handles, GDI / USER objects, digital signature, SHA-256, children, connections. The same on services, connections, modules, threads, the system overview and the process tree.
- **F8** ends the process, stops the service, resets an IPv4 TCP connection. Critical Windows processes (csrss, lsass …) and Total Commander itself are refused. On "access denied" the plugin offers the same action elevated (one UAC prompt).
- **Alt+Enter** on a process is a grouped menu: end process / tree / all with this name, close windows gently, suspend / resume, priority, trim memory, mini or full dump, show the file in TC, search the web, **Check on VirusTotal**, copy PID / path / command line. The same actions work from the command line: `quote kill | killtree | killname | suspend | resume | priority … | trim | close | dump | dumpfull | location | web | vt | copypid | copypath | copycmd`.
- **Services**: state, start type (automatic / delayed / manual / disabled, by trigger), account, path. Alt+Enter opens a properties window like the one in Windows (General, Advanced, Dependencies; Start / Pause / Stop / Restart; changes need admin rights and ask for them through UAC).
- **Connections**: TCP / UDP, IPv4 / IPv6, with the owning process.
- **Check on VirusTotal** for the file of a process, a service or a module. Only the **SHA-256** is looked up, the file is never uploaded. Without a key the VirusTotal page of the file opens in the browser; with a free API key (`VirusTotalKey` in the ini or the settings window) the verdict is shown at once.
- **Fast**: one native call reads every process, a background thread samples once a second while the plugin is in use, so CPU % is ready at once and a folder opens in a few milliseconds. The panel refreshes itself every 2 seconds, but only when a process came or went (no flicker).
- **Settings**: the *Settings* row in the root, or right click → *Properties* on the plugin's folder.
- Windows and messages in **English, Ukrainian and Russian** (follow Total Commander), light and dark theme, 32-bit and 64-bit, only system DLLs.

Freeware. Version **1.0.1**. [Download](https://github.com/sergiokapone/tc-processextreme/releases/latest)

## Installation

Open `ProcessExtreme-1.0.1.zip` in Total Commander and confirm. Then: Network Neighborhood (`\\\` in the command line) → *Task Manager*, or type `cd \\\Task Manager\`.

## Settings

`ProcessExtreme.ini` next to the plugin (see `ProcessExtreme.ini.example`): `RefreshMs`, `AutoRefresh`, `CpuMode`, `ReadCommandLines`, `ReadVersionInfo`, `ShowIdleProcess`, `EnterAction`, `DumpFolder`, `SearchUrl`, `DefaultColumns`, `SettingsEntry`, `VirusTotalKey`, `Theme`, `Language`, `Debug`.

## Notes

- In the root the process rows live in the *Processes* folder and are plain **files**: Total Commander deletes the content of a folder before it passes F8 to a plugin, so processes cannot be folders.
- Everything.exe and some other programs restart themselves after they are ended; that is the program, not the plugin.
- `Debug=1` writes every call Total Commander makes to `ProcessExtreme.log` next to the plugin.

## License

Freeware, see [LICENSE](LICENSE). Bugs and questions: open an issue in this repository.
