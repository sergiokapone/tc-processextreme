ProcessExtreme 1.0.1 - a task manager as a file system in Total Commander (replaces the old procView).
Freeware, see LICENSE.txt.

Install: open the zip in Total Commander and press Enter. Then: Network Neighborhood > Task Manager.
Everything is read with documented Windows calls, nothing is installed, no driver, no administrator rights needed to look.

PROCESSES every process is a row: "name [pid]" with the real icon of the program (a yellow badge = suspended, a red one = not responding).
          Root: folders Processes, Services, Connections; rows System overview, Process tree, Settings.
COLUMNS   Status, PID, CPU, Memory (private working set, as in Task Manager), Threads, User, Description (Description is the
          services of svchost when the program has none). More columns in the column picker: PPID, Working set, Commit, Peak WS,
          Handles, I/O read / write per second, Started, Run time, Company, Command line, Path, Priority, Architecture, Integrity,
          Services, Window, Session, CPU time, Parent, Version, Connections. Numbers sort as numbers.
ENTER     on a process opens its folder: Overview, Environment, Modules (DLLs, F5 copies the file), Threads, Connections.
F3        a full report: file, command line, parent, user, integrity, memory, I/O, handles, GDI/USER objects, digital signature,
          SHA-256, children, network connections. Also on services, connections, modules, threads, the system and the process tree.
F8        ends the process / stops the service / resets an IPv4 TCP connection. Windows' critical processes (csrss, lsass ...)
          and Total Commander itself are refused. If Windows says "access denied" the plugin offers the same action elevated (one UAC prompt).
ALT+ENTER a menu: end process / process tree / all with this name, close windows (gently), suspend / resume, priority,
          trim memory, mini or full dump, show the file in TC, search the web, copy PID / path / command line.
          The same actions from the command line: quote kill | killtree | killname | suspend | resume | priority idle|below|normal|above|high|realtime
          | trim | close | dump | dumpfull | location | web | copypid | copypath | copycmd | refresh | settings.
SERVICES  state, start type (automatic / delayed / manual / disabled, by trigger), account, path, display name. Alt+Enter = the properties window like in Windows (General: names, description, file, start type, Start / Pause / Stop / Restart; Advanced: account, error control; Dependencies); >> shows the file in TC. Other commands: quote menu, svcstart | svcstop | svcrestart | svcpause | svccontinue | svcauto | svcmanual | svcdisabled | svcprops.
SPEED     one native call reads all processes; a background thread samples once a second while the plugin is in use (and stops 20 s
          after the last use), so CPU % is ready at once and a folder opens in a few milliseconds.
          The panel refreshes itself every 2 seconds while you are in it (AutoRefresh=N in the ini, 0 = off).

Settings: the "Settings" row, or ProcessExtreme.ini (see ProcessExtreme.ini.example).


VIRUSTOTAL Alt+Enter on a process, service or module > Check on VirusTotal (quote vt). Only the SHA-256 of the file is looked up, the file is never uploaded. Without VirusTotalKey in the ini the VirusTotal page of the file opens in the browser; with a free API key the verdict (engines that flag it) is shown at once.

