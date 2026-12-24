# Connections & credentials

![Connections tree](images/connections-tree.png)

_The connection tree with folders, favorites (Quick Access), and tag filters._

<a id="connections-tree"></a>
## Connections tree

### Structure

- Folders form a tree. Each folder has **inheritable settings**:
  default username, default port, default credential, jump host
  chain, color tag, auto-reconnect, verbose connect log, initial
  command, sensitive.
- Connections live under a folder (or at root). They override any
  inherited setting per-connection.

### Quick access

A pinned **Quick access** panel above the tree lists:

- **Favourites** (any connection flagged with the star)
- **Recent** - last 10 connections you connected to on this machine.
  Excludes anything already in favourites.

Collapsible; collapsed state persists.

### Home pane

With nothing selected in the tree, the right side shows an overview
(back to it: the **Home** button in the Connections header, **Esc** in
the tree once any filter is cleared, or a click on empty tree space),
built from what the app already keeps. Nothing is fetched from a server
and no host is contacted for it, except the liveness probe below.

- **State line** - vault locked or unlocked, sync (with the time of the
  last push or pull, `(auto)` when auto sync is on), backup (the newest
  backup; amber when auto backup is on but the newest is older than 3
  days, "Auto backup off" otherwise) and an available update. Each
  opens its place in Settings.
- **Issues** - the same list as the status bar's issue counter, each
  with its fix button.
- **Quick connect** - type `user@host:port` and press Enter; the quick
  connect dialog opens with it filled in.
- **Recent** - the last connections you opened on this machine, with
  their folder path and how long ago. Click selects, double-click or
  Connect connects. With the liveness probe on, a dot on the icon
  shows reachable (green), unreachable (red) or connected (blue);
  these rows are probed like the rows of an open folder.
- **Workspaces** - one click opens a saved workspace.
- **Network profiles** - each profile's kind, mode and state, with
  Connect / Disconnect; the name opens it in Settings.
- **Fleet** - one line per folder that has a facts run: how many hosts
  need attention and how many did not answer, the first finding, the
  age of the run and a Report button. The same rules as the health
  report (thresholds, grace days, expected units). TLS certificates
  checked with the TLS tool and about to expire are listed under it.
  **Hide** takes a folder off the list until its next facts run (on every machine of a synced profile); the report stays, and **Show hidden folders** at the bottom of the card brings it back.

An empty card says how to fill it.

### Name filter

A live search bar above the tree filters by connection name, hostname or tag (case-insensitive substring). The tree follows a short pause in typing (about a tenth of a second), so a typed word filters it once; **Enter** or **Down** applies what is typed at once and moves to the first visible row (the folder that holds the first match, when it is in one). While the filter is active every folder containing a match auto-expands so you don't have to chase them. Clear with the **×** at the right or by emptying the input; clearing applies at once. This is separate from the Ctrl+K palette (see section 11) - the palette is one-shot fuzzy-and-connect; the filter narrows the tree itself so you can still browse, select, right-click, and edit.

### Tag filter

Above the tree, a **tag filter** row exposes every distinct tag
across your connections. Click a tag to filter the tree to entries
that wear it. The row starts folded (its header shows how many filters
are active); once you open it, it stays open across restarts until you
fold it again.

Below the tags are pills derived from the connections themselves:
**Role** (`bastion` - other chains jump through it; `behind-bastion` -
it connects through a jump chain, its own or its folder's), **Auth**,
**User**, **Via** (first jump hop) and **Port**. Different groups
narrow each other; values within one group add up. Inventory hosts
only take part in `role:bastion`, and only while Role is the sole
active filter - they have no tags or saved auth to match on.

### Jump host marks

A host other connections jump through gets a small mark with how many
use it; hover for the list. The connection's detail ends with **Jump
host for**, each entry revealing that folder or connection in the
tree. A folder that sets its own jump chain, or an inventory folder
with a bastion route, carries a route mark. Settings > Connection
tree picks *Off*, *Bastions only* (default) or *Bastions and routed
connections*; the last also marks connections with a jump chain of
their own, but not ones that only inherit their folder's.

### Drag and drop

- Drag a folder or connection between folders (drop intents:
  before / after / inside).
- Drop on the empty area below the tree to move to root.
- Cycle prevention: you can't drop a folder inside its own subtree.
- A shared catalog's root folder can be placed like a folder of your own: anywhere at the top, or inside one of your folders. See [Shared catalogs](Shared-Catalogs#shared-catalogs).

### Multi-select

- **Ctrl/Cmd+click** toggles individual rows into the selection.
- **Shift+click** selects a range - works **cross-folder** as long
  as both endpoints are visible in the current expand state.
- A **batch panel** appears at the bottom when more than one
  connection is selected. Tri-state per field:
  - **Leave** - touch nothing (default)
  - **Inherit** - strip the override so it inherits from parent
  - **Set** - write this value to all selected
- Batch panel also exposes:
  - **Connect all** - opens a terminal tab per selected connection.
  - **▶ Run command...** - fan out a single one-off command to every
    selected connection in parallel. No PTY, no terminal tab; each
    host opens its own quiet SSH chain, runs the command, returns
    stdout/stderr/exit. Useful for "uptime" / "df -h" / "systemctl
    status nginx" across a flotilla. Capped at 8 concurrent
    connections; per-stream output capped at 1 MiB; default
    per-host timeout 60 s. Save the command as a snippet straight
    from the modal so the next run is one click.

### Fleet tools

Selecting a folder (everything under it, subfolders and loaded cloud
inventory entries included) or several connections shows a **Fleet**
row in the right pane. The same entries are in the right-click menu.

- **Gather facts...** - tick the facts to collect or pick a preset
  (*Sizing*, *Patch day*, *Health check*, *Everything*). *Save as
  preset...* keeps the ticked facts, the custom column and the timeout
  under a name; a folder opens on the choice its last run used. All commands are read-only and
  run 8 hosts at a time. Update counts come from each host's cached
  package lists (`apt-get -s`, `dnf -C`), so they are as fresh as the
  host's last `apt update` / `dnf makecache`. The report groups hosts by
  size (cores / RAM rounded to the size you would order), by OS or by
  kernel; *Find similar* keeps the hosts built like the chosen one:
  same cores and RAM, and the same mount points with each size within
  5% (two "80 GB" disks never report the same byte count). Each mount
  point seen in the report gets its own column, empty where a host does
  not have it, plus *Disk total*; with more than six different mount
  points they fold into one list column. In exports sizes are whole
  numbers with the unit in the header (disks in GiB, memory in MiB), so
  a spreadsheet sorts and sums them whatever its decimal separator.
  For recurring reports to a customer the *Health check* preset adds
  what such a report usually asks for: use per filesystem (each mount
  cell reads "40 GiB · 72%", with inode use added when it is 80% or
  more; yellow from 80%, red from 90%; exports split it into size, use
  and inode columns per mount), *Last update* (the last package transaction that upgraded
  something, from `/var/log/apt/history.log*` or `dnf history`, both
  readable without root; without either, when the package database last
  changed), *Newer kernel* (a newer kernel image in `/boot`
  than the one running; unknown in containers and where image names
  carry no version) and *Boots 30d* (boots recorded in wtmp over the
  last 30 days, "-" where the host keeps no wtmp) and *Containers*
  (docker, else podman: name, state, health, exit code, restarts by the
  engine, image and compose project). Containers are read as the login
  user like every other fact - no sudo - so the user must be in the
  `docker` group; rootless podman lists only that user's own containers.
  Without access the column reads "no access" and the report says so,
  never "no containers". In the report a container that is unhealthy,
  restarting, dead or exited with an error is red; one the engine
  restarted (crash, out of memory) within the last 7 days is yellow - a
  redeploy recreates the container and does not count; one that exited
  with code 0 is listed for information. *Report settings...* takes
  containers stopped on purpose (by name), like expected failed units. Chips on top count
  hosts with a filesystem over 80%, not on the newest kernel, or not
  updated in 30 days or more, measured at collection time. Failed units
  are listed by name. Network shares (CIFS, NFS, sshfs) are marked
  "(net)" and do not count toward *Disk total* or *Find similar*.
  *Report* (next to *Table*) turns a run into a health report: a status
  per host (green, yellow, red), findings that need someone (failed
  services, filesystems over 80% with their trend and the date they
  would fill at that pace, pending reboots, security updates, hosts not
  updated in 30 days, hosts that did not answer), optionally the changes
  since an earlier run (new or missing hosts, kernel and OS changes, reboots,
  services that failed or recovered, new or closed ports, disk use that
  moved 5 points or more) and disk trends with a small chart, then the
  full table as an appendix. A host is red when it did not answer, has a
  failed unit or a filesystem at the critical level; yellow for a
  filesystem at the warning level, a reboot waiting longer than its grace
  period (14 days by default, counted from when the newest kernel was
  installed, else from the last upgrade), no update for the
  set number of days, or security updates while its last update is older
  than the grace period (7 days by default - updates released since the
  last patch day are listed, not flagged). *Report settings...* sets those
  thresholds and the *expected failed units* (a unit that fails by
  design, such as irqbalance on a small VM): they are listed apart and
  do not colour a host; *expected* next to a unit in the report adds it.
  Units ignored in Server status (for the host or a folder above it)
  count as expected too.
  Settings are kept per folder, except *Prepared by*, which signs every
  report (top and bottom, with the time the file was generated), and the
  *Logo* shown top right (PNG, JPEG, WebP or SVG; embedded in the saved
  file).
  *Save report...* writes it as one HTML file;
  open it in a browser to print or save as PDF. Runs on a folder are
  kept (the last 24) for those comparisons and trends; runs on a hand-
  picked set of hosts are not. *Changes since* appears only when you pick
  a run to compare with (*Compare with* above the report, not part of
  the saved file); *delete this run* there drops a test run from the
  history.
  *Copy table* puts the visible rows on the clipboard as an HTML table
  (Teams and Outlook paste a table, Excel splits it into cells) with
  tab-separated text as the plain fallback. *Export CSV* (UTF-8 with a
  BOM, so Excel reads accents right) and *Copy as Markdown* take the
  same rows. An optional
  custom column runs one command of your own and shows its first line;
  it has to pass the same read-only check as MCP commands. For a folder
  the last run is kept and shown as cards above the folder settings.
- **Check TLS certificates...** - reaches each host on the given ports
  the way a connect does (through its jump chain or network profile)
  and reads the certificate: expiry, subject, issuer, and whether it is trusted.
  Hosts you connect to by IP address are skipped. Under 14 days left, a
  **cert Nd** badge shows next to the host in the tree. One host at a
  time: *Tools > TLS certificate* in the pane header.
- **Compare file...** (two or more hosts) - reads one path on every host
  as the login user, counts how many different versions exist, and
  diffs any two side by side. Read-only; up to 1 MiB per file.
- **Copy SSH key...** - pick a credential that holds an SSH key, *Check
  hosts* to see where it is already present, then add it where it is
  missing. The line gets a comment (prefilled with the key's own comment
  or the credential's name) so whoever reads the file later knows whose
  key it is. Presence is judged by the key itself, so a host that has it
  under another comment counts as already present. It only appends to
  `~/.ssh/authorized_keys` and never removes or rewrites a line. Connections that log in as root are
  skipped unless you tick the option.
- **Download files...** - a remote file, a folder (with everything in it)
  or a pattern such as `/var/log/nginx/*.log` from every host, into one
  local folder with a subfolder per host named after the connection -
  collecting logs is the typical use. Patterns are matched over SFTP,
  not by a shell: `*`, `?` and `[..]` work, `**` and `{a,b}` do not.
  *Skip compressed files* leaves out rotated `.gz` / `.xz` / `.zst`
  archives. Download first lists what each host has (nothing is fetched
  yet) and starts right away when the total is under 500 MB; above that
  it shows the sizes per host and asks once more. *Check sizes* shows
  them without downloading, *Skip size check* starts at once. A file
  that fails (rotated away, unreadable) does not stop the rest of that
  host. Files already in the local folder are replaced.
- **Upload file...** - one local file or folder to every host, into a
  remote directory (`~/` by default; created when missing). When a file
  is already there: *Skip it* (default), *Replace if changed* (size
  differs or yours is newer; uploaded files keep your file's time, so a
  second run skips what the first sent) or *Always replace*. Optional
  permissions (`0755`).

Upload and download run as each host's login user, 8 hosts at a time,
with progress per host, *Cancel* and *Retry N failed*. There is no sudo
step: a path the login user cannot read or write fails for that host,
and anything after the copy is done by hand. The minimise button (or a
click outside) puts a running transfer in the status bar - progress
while it runs, *done* or *N failed* once it ends; click it to bring the
dialog back. The x button stops the transfer (after asking) and closes.

### Right-click on a connection

- **Connect** (or *Connect all (N)* in multi-select)
- **Open in external terminal** (single only) - spawns the OS
  terminal preferred in Settings (Windows Terminal / PowerShell /
  cmd on Windows; default app on macOS / Linux) running
  `ssh user@host` with the resolved port and jump chain. SSH
  client must be on PATH (Windows 10+ ships OpenSSH).
- **New session...** (single only) - adds a row under this connection and opens its editor: a session that keeps running on the server, or a shell with its own user, directory and command. See [Sessions and launchers](Sessions-and-Transfer#persistent-sessions).
- **Open VNC console** (single only) - opens a noVNC remote-desktop
  tab. See [VNC console](Sessions-and-Transfer#vnc-console).
- **Mark / Remove favourite**
- **Clone connection** (single only)
- **Export...** - opens an export modal carrying just this set of
  connections in TOML or JSON. See [Import / Export](Import-Export-and-Settings#import-export).
- **Move to folder...**
- **Delete connection** (with confirm dialog listing each victim)

### Right-click on a folder

- **New subfolder...**
- **New connection here...**
- **New local shell here...** - a local-shell connection (see below)
- **Rename...**
- **Move to folder...**
- **Export folder...** - bundles the whole subtree (every nested
  folder + connection) into one TOML / JSON archive.
- **Delete folder** (cascade, with confirm)

### Live indicators

- A green ● next to a connection name means an active session for
  that connection is open.
- Folders carry a green pill with the count of connected subtree
  entries.
- Connecting state shows a small spinning loader; failed connects
  show an ✕ icon on the row (with tooltip carrying the reason).

### Liveness probe

Optional reachability dots on connection rows, so opening a folder
shows you at a glance which hosts are up.

- Enable it under **Settings > Liveness probe** (off by
  default). The re-probe interval (default 60s, minimum 10s) is
  configurable there.
- With it on, a hollow ○ appears on connection rows inside folders you
  have **expanded**: **green** = a TCP connect to the SSH port
  succeeded, **red** = it was refused or timed out. Rows that aren't
  probed show nothing. (A filled green ● still means an open session,
  which takes precedence over the probe dot.)
- Only connections in currently-expanded folders are probed, and they
  are re-checked every ~30 seconds while the folder stays open. Collapse
  the folder and probing stops. This keeps it cheap even on a tree of
  hundreds of connections.
- The probe uses the same path a real connect would: it routes through a
  connection's WireGuard profile or an already-open bastion when there is
  one. It never brings a tunnel or bastion **up** just to probe - a host
  behind a sleeping VPN, or behind a bastion you have no live session to,
  simply shows no dot (unknown) rather than a false red.
- A folder can opt out entirely: set **Liveness probe > Off** in the
  folder's settings (tri-state, inherited by children) for hosts you
  never want probed (for example anything that alarms on port scans).
- **Dynamic inventory hosts** are covered by a separate toggle in the
  same Settings section ("Also probe dynamic inventory hosts"). With it
  on, dynamic entries (Proxmox, Hetzner, Ansible, ...) get the same dot,
  but only for entries the provider reports as **running** - a stopped
  VM keeps its provider status and isn't probed. Each entry probes with
  its folder's SSH port, network profile and jump host.

### Connection editor

The header shows the connection's name, `user@host:port` and folder
path, and what is running for it: "connected" (or how many sessions are
open), or for a tunnel connection its state ("tunnel up, 2/2
listening", yellow while a forward that should listen does not). Next
to it: the favourite toggle, **Save**, the main action (**Connect**, or
**Start tunnel** / **Stop tunnel** and **Terminal** for a tunnel
connection), **VNC** when the console is on, and **...** with **Use a
different credential...** and **Delete connection**. The settings sit
in tabs under the header; the editor reopens on the tab you used last.

**Unsaved changes.** Edits are kept until you click **Save** (or press
Ctrl+S). Save is greyed out while nothing differs from what is stored;
with changes it turns orange (**Save \***), a **Discard** button
appears next to it, and an "Unsaved changes" line with **Save now** /
**Discard** sits under the fields. Switching editor tabs keeps them.
Leaving the connection with changes - another row in the tree,
Ctrl/Shift+click, Home, Esc - asks first: **Save**, **Discard** or
**Stay**. The same goes for a half-filled forward form when you switch
tabs, and for the folder editor. A switch over an inherited setting
(VNC, Kafka, Database) that you turn on and off again goes back to
inheriting, so it is not a change. The forwards themselves (Forwards
tab) are saved by their own Create / Save, not by the connection's Save.

**General**

The fields come in this order: what the connection is (name, host), how you log in (user, credential, password), then the options.

- **Name**
- **Hostname / IP address** and **Port**, **Username**
- **Credential** - pick from your credential list, or leave blank to inherit from a folder. **None** (first in the list) stops the folder's credential from being inherited: the connection's own password below is used, or the username and password are asked when you connect.
- **One-time code from** - a Bitwarden or KeePass item whose TOTP answers the server's verification-code question.
- **Password** - per-connection override stored in the vault under `conn_pass:<connID>`. Set / Clear buttons; an inline hint shows when a password is stored. When the credential (own or inherited) is also a password, this one is tried first and the credential's only if it fails - the editor marks it as **Password overridden**.
- **Double-click opens** - Terminal / Tunnel / VNC console / Kafka / Inherit. What a double-click or Enter does; the other actions stay in the header and the right-click menu. **Tunnel** runs the connection without a shell, see [Tunnel connections](Networking-and-Tunnels#tunnel-connections). **VNC console** is offered once VNC is on for the connection, **Kafka** once [Kafka](Sessions-and-Transfer#kafka) is. *Inherit* names the value it gets and the folder it comes from.
- **Disabled** - Inherit / On / Off. Parks a host you do not use now but want to keep (its credential, folder and settings stay): the tree shows it greyed out, it cannot be opened - not by hand, as a tunnel, from a workspace or in a fleet run - and the LLM (MCP) does not see it at all, until you enable it again. The reachability probe leaves it alone too (it shows unknown), so a parked host gets no traffic at all. A session already open stays open. Set it on a folder and it covers everything there; **Off** on a connection opts it out. **Disable** / **Enable** in the right-click menu of a connection, a folder or an inventory host does the same in one click (an inventory host keeps it across refreshes). A disabled connection still works as a jump host for others. It is your own choice: a catalog publish never sends it. Next to **Inherit** the editor shows the value you get and the folder it comes from; the same goes for **Sensitive**.
- **Sensitive** - Inherit / On / Off. Marks production or otherwise critical hosts. The LLM (MCP) cannot list, open, change or route through them; a Database tab lists the statements that change data and asks before running them; Kafka asks for the topic or group name before a delete. Set it on a folder (customer, prod) and it covers every connection and subfolder there; **Off** on a connection opts it out.
- **Color tag** - picker; resolves through folder ancestors if unset on the connection.
- **Icon** - Upload PNG/SVG/JPG/WebP/GIF (<=256 KB). Clears to the default monitor icon.
- **Tags** - chip editor: Enter, a comma or leaving the field adds the tag, Backspace in an empty field removes the last one, and tags already in use are offered while you type (most used first). The credential editor uses the same field.
- **Notes** - markdown textarea with an **Edit / Preview** toggle. Supports headings (`#` through `######`), `**bold**`, `*italic*`, `` `inline code` ``, fenced code blocks, `-`/`*`/`+` unordered lists, `1.` ordered lists, `---` horizontal rules, and `[link](https://...)` links. HTTP/HTTPS links open in the system browser. Use it as a mini runbook per host: what it does, who owns it, restart command, gotchas.
- **Quick actions** - copy buttons for Host / User / Password / ssh command, plus **Launch in system terminal** which opens the OS terminal preloaded with the equivalent `ssh ...` invocation. Password copy auto-clears the clipboard after 30 seconds. The system-terminal launcher prefers Windows Terminal on Windows, Terminal.app on macOS, and falls through gnome-terminal / konsole / xfce4-terminal / xterm / alacritty on Linux.

**Connection**

- **Path** - the route as it will be dialled: this computer, the network profile the first hop goes through (a dashed card in the VPN colour, with its kind, up / down / paused and "auto" when it is used only if the host is not reachable directly), each jump hop with its connection's icon, then this host. The line under it says where the chain and the network come from: this connection, a folder, or - when the connection sets no network itself - the bastion that supplies the first hop, whose network profile the first hop then uses. Clicking the network card jumps to the **Network** setting. **Show steps** on that line opens a table under the Path, one row per step (the network, each jump hop, this host): the address it dials as `user@host:port`, what it signs in with, and where each value comes from (this connection, a folder, the bastion, the credential's default user). This host's row also shows the TOTP item and **Become user**. A placeholder you have not bound shows in orange and opens Settings -> Catalogs. The table follows unsaved edits, and stays open or closed as you left it. **Edit chain** opens the editor: one row per hop, in connect order. A hop is either **Manual** (hostname, port, user, credential) or a **Saved connection**: any saved connection or any host of an inventory folder. A saved-connection hop reads the bastion's address, user, credential and its own jump chain at connect time, so changing the bastion once changes every chain through it; an inventory host follows its address from the last refresh. A bastion inside the folder it is the jump host for connects directly. If the bastion is deleted, or drops out of its inventory, the connect says so. A hop with no host (added and left blank, or a bastion an import could not link) shows in red as **empty hop** in the Path and in the editor; saving from the editor refuses it, and connecting stops and names the hop instead of dialling this machine.
- **Network** - route the first SSH hop through a network profile
  (VPN), or Direct.
- **Auto-reconnect** - On / Off / Inherit. When on, sessions that
  drop without a manual Disconnect retry with exponential backoff.
- **Keepalive / anti-idle (s)** - seconds between SSH keepalive global
  requests. Empty = inherit, 0 = off. Useful for connections behind
  NAT that drop idle TCP sessions after 1-5 minutes.

**Terminal**

- **Switch user** (**Become user**, **Method**, **Become password**) - switch to another user right after login (`sudo -iu` or `su -`), with the password typed from the vault. Inherited like the other fields; Method **Off** stops a folder's. See [Become user](Sessions-and-Transfer#become-user).
- **Initial command** - a command run in the shell right after connect, e.g. `cd /var/www`, `tmux new -A -s main`, or `source venv/bin/activate`. Set it on a folder to give every connection under it the same landing spot; a connection can set its own (left empty, it inherits the folder's). It runs on the target host only (not jump hosts) and shows in your scrollback like anything you'd type. Multi-line values are sent one line at a time.
- **Delay between lines (ms)** - a pause between the lines of a multi-line initial command. Empty = inherit, 0 = no pause (what every connection did before this existed). Raise it when a line hands the terminal to a different shell - `sudo su - deploy` is the usual case: without a wait, the lines after it are read by the shell on its way out instead of the one that just started. A few hundred milliseconds is normally enough. With a delay set, the terminal is usable immediately and the remaining lines land as they are sent.
- **Open in the background** - the session connects but its tab stays
  out of the tab bar.

**Forwards** (**Forwards & tunnel** for a tunnel connection) - the
connection's [port forwards](Networking-and-Tunnels#port-forwards). For a tunnel connection
the tab starts with the tunnel itself: its state, **Start tunnel** /
**Stop tunnel**, and **Start with the app**. The tab is marked **!**
when the tunnel failed or a forward is not listening.

**VNC** - the [VNC console](#generic-vnc-your-own-hosts) settings.

**Services** - the [Database](Sessions-and-Transfer#databases) and [Kafka](Sessions-and-Transfer#kafka) settings. Local-shell connections have only General and Terminal; VNC is not on Android.

**Advanced**

- **Verbose connect log** - On / Off / Inherit. Emits TCP / handshake
  / auth diagnostics to the Connect diagnostics block below the
  header during connect.
- **Jump host for** - the connections and folders that use this one
  as a bastion.
- **Resolved & inherited** - the merged settings with where each value
  comes from (collapsed; for debugging).

A folder's editor has the same tabs (General, Connection, Terminal,
Tunnels, Services, Advanced) with the settings its connections inherit, each
in the same place as on a connection.

### Local-shell connections

A connection is normally an SSH host, but it can also be a saved
**local shell**: a terminal that opens on *this* machine and runs a
command, instead of dialling SSH. This turns any "a shell that runs
one thing" target into a first-class tree entry you can name, tag,
icon, favourite, and open with a double-click:

- **telnet** to a console server or old switch - command `telnet 10.0.0.5`
- **serial console** - `screen /dev/ttyUSB0`, `wsl -e picocom -b 115200 /dev/ttyUSB0`
- **Claude Code** on a keystroke - command `claude` (or
  `cd ~/project && claude -c`)
- a REPL, `docker exec -it db psql`, `kubectl exec`, mosh, anything

Create one from **New local shell...** in the tree toolbar (the `+`
terminal button), the right-click menu, or **New local shell here...**
under a folder. A local connection's editor is trimmed to what
applies:

- **Shell** - which shell to launch: *Auto* (a sensible per-OS
  default - WSL then PowerShell on Windows, `$SHELL` then bash/zsh
  elsewhere) or a specific one (bash / zsh / sh / PowerShell / cmd /
  WSL).
- **Command** - what the shell runs on open (the point of the
  connection). Blank just gives you an interactive shell. It is
  written to the shell and runs with a trailing newline, landing in
  your scrollback like anything you'd type.

Host, port, credential, jump host, VNC, port-forwards, keepalive and
the SSH quick-actions are hidden - none apply to a local shell.
Exiting the shell (`exit` / Ctrl-D, or the command finishing) closes
the tab, same as an SSH session.

Local connections sync like any other tree entry (they ride the
whole-profile snapshot). A machine where a given shell or command
doesn't exist simply fails to launch it - nothing special is done to
scope them per-device.

### One-shot credential / username / password override

**Use a different credential...** in the editor header's **...** menu
opens an override block with three independent fields:

- *Credential* - drop-down of every credential in the vault; pick
  one to use instead of the connection's saved `auth_ref`.
- *Username* - plain text; overrides whatever the inheritance
  chain would resolve.
- *Password* - plain text; sent as the SSH password for the next
  attempt only.

Any combination is accepted. **All three reset after the next
Connect press** - there is no way to leave an override active
without seeing it. Nothing is persisted; the connection's saved
credential / password / username are untouched. Jump-hosts keep
their inherited credentials so a temp override doesn't leak into
bastions in the chain.

Useful for: hitting a new host before you've made a saved
credential for it, testing a credential rotation, connecting as
root just this once to fix something, etc.

A matching block exists on dynamic-inventory entries (see section 10b).

### Empty state

When the tree has no folders and no connections, an empty card
points the user at the new-connection button + the import paths in
Settings.

### Loading skeleton

Cold load shows pulsing skeleton rows instead of a blank panel.

<a id="credentials"></a>
## Credentials

The Credentials view mirrors the Connections layout: folder tree on
the left, credential editor on the right.

Rows are one line, like connection rows: the kind (or the external
backend) sits on the right, the hint shows in the row's tooltip.

**Search.** The box above the tree filters by name, default username,
hint, tags, kind, backend and folder name. Every word you type must
match somewhere, so `root prod` finds root credentials under a prod
folder. Folders with hits open while you search. Enter selects the first
hit, Escape clears the box.

### Credential kinds

Each credential has a **kind** that determines auth behaviour:

- **password** - stored in the vault, sent to the remote during
  password auth.
- **key** - SSH private key. Stored in the vault (managed mode) or
  referenced by file path (file_ref mode).
- **agent** - delegates to an SSH agent socket (`SSH_AUTH_SOCK`
  by default; optional custom socket path).
- **opkssh** - OpenPubkey SSH certificate auth. Provider config
  YAML editable in the credential detail panel. Browser-based OIDC
  flow runs on first use; cert + key live in the vault. No
  `~/.ssh/` or `~/.opk/` files touched.
- **vault** - placeholder for other external secret managers
  (e.g. HashiCorp Vault). Schema in place; integration not yet
  implemented.
- **From KeePass** - the secret is read out of a registered KeePass
  `.kdbx` at connect time by entry reference; nothing is copied into
  ssh-tool's own store. Picked as "From KeePass database" in the
  credential editor. See the KeePass section below.
- **From Bitwarden** - the secret is read out of a registered
  Vaultwarden / Bitwarden server at connect time by item reference
  (organizations and collections included); nothing is copied into
  ssh-tool's own store. Picked as "From Bitwarden server" in the
  credential editor. See the Bitwarden section below.
- **client certificate** - a TLS client certificate and its private
  key, for VPN gateways that log in with a certificate (OpenConnect
  profiles). Imported from a `.pfx` / `.p12`, a PEM with certificate and
  key, or a certificate + key pair; stored in the vault, so it syncs and
  backs up with everything else. Not offered as SSH auth.

### Storage modes

- **managed** - full secret material lives in the app vault.
- **file_ref** - credential row holds a path; secret stays on disk.
- **external** - for delegated kinds (agent, opkssh, vault).

### Tree operations

- **Drag and drop** works like the connections tree. Every row is a
  drop target: the middle of a folder row drops into that folder, its
  top or bottom edge next to it, and a credential row into that
  credential's folder. Only the empty area below the rows moves to the
  top level. The folder that receives the drop is highlighted; a drop
  that would change nothing shows the no-drop cursor. A multi-selection
  (credentials, or folders) moves as one. There is no manual order:
  credentials and their folders sort by name.
- Click a folder row to select it (chevron toggles expand).
  **Ctrl/Cmd+click** toggles folders in/out of a multi-selection,
  **Shift+click** ranges across the visible list - same gestures as
  the connections tree (credentials support the same).
- Right-click on a folder: **New subfolder**, **New credential
  here**, **Rename**, **Delete**.
- Right-click on a credential: select / reveal via the detail panel
  (no per-row context menu).
- **Delete is cascading and staged**: deleting a folder shows the
  same confirm modal as the connections tree, listing the folder,
  every credential inside and all subfolders - and deletes exactly
  that (credentials go through the full vault-cleanup path, they no
  longer drop flat to the root). The Delete key works on the
  current selection, multi-selections included.
- **F2 renames in place.** The name turns into a field in the row
  itself: Enter saves, Escape abandons, and the text starts selected so
  typing replaces it. Press F2 on the next row to keep going. It acts on
  a single selection only - a rename is one name, so with several rows
  selected the key does nothing rather than guessing which one you
  meant.

### Credential detail panel

When a credential is selected:

- **Name**, **hint**, **tags**, **default username**, **expiry** -
  **Edit** opens them; Save is greyed out until something changed, and
  leaving the credential with changes asks Save / Discard / Stay.
  Clearing the hint and saving removes it. Edit mode also exposes an
  **Icon** picker (upload PNG/SVG/JPG/WebP/GIF or choose from the
  library), same as connections and folders.
- **Reveal secret** - shows the password / private key for 30
  seconds, then auto-hides. Password / passphrase / token-secret
  input fields throughout the credential editor carry an inline eye
  toggle to unmask what you're typing before saving.
- **Rotate** - generates a new key (with optional passphrase) or
  imports a pasted private key in PEM/OpenSSH format. For password
  credentials, rotate writes a new password into the vault.
- **PuTTY .ppk keys** - the key importer accepts a PuTTY `.ppk` (v2 or
  v3) as well as OpenSSH/PEM: paste it into the private-key box, or use
  **Browse .ppk** on the file-reference kind. It is converted to OpenSSH
  and stored in the vault (an encrypted `.ppk` asks for its passphrase);
  no manual `puttygen` step. A picked `.ppk` is absorbed into the vault
  rather than left as a file link, since the key is only usable once
  converted.
- **Used by** - every place that references this credential: folders
  and connections (login, one-time code, jump hosts), inventory folders
  (API token, VNC login), network profiles (password, client
  certificate, setup key, auth key), Infisical servers and the sync
  target, each with what it uses the credential for. Click a folder or
  connection to reveal it in the Connections view; a network profile
  opens on its Settings tab, the others open their Settings section.
- **Delete** - refused while anything in **Used by** still points at
  the credential, so nothing is left referencing a deleted one.
- **History** - list of past rotations (timestamp / note /
  rotated_by). Metadata-only audit trail.
- **Previous secrets** (passwords + API tokens) - collapsible
  panel listing up to the last 5 rotations, newest first. Every
  successful rotation seals the previous value into the vault
  automatically; click **Reveal** for a 30-second view, **Copy**
  to put it on the clipboard (auto-clears after 30s too), or
  **×** to forget a single snapshot. Deleting the credential
  purges every history entry alongside the live one. Retention
  is hard-coded at 5 today; a configurable slider is on the
  roadmap.

A click on empty space in the credential list, or **Esc** there, clears
the selection.

When a credential **folder** is selected, the header exposes:
**Rename**, **+ Folder** (subfolder), **+ Credential** (creates in
this folder), **Delete**.

### Creating a credential

Click `+` in the credentials header (or **+ Credential** in a folder
header). Modal walks through (every kind also takes **Tags**, the same
chip field as connections):

- **Password** - name + password. A 5-segment **strength meter**
  shows entropy + label (very weak / weak / fair / strong / very
  strong) plus quick feedback (use 12+ chars, mix cases, add
  symbols, avoid common words / keyboard sequences). The same
  meter shows up under the rotate-password flow in the credential
  detail panel and the per-connection password override editor.
- **Generate key** - choose ed25519 / rsa / ecdsa, optional bits +
  comment + passphrase. The new private key is stored in the vault;
  the public key is shown to copy to remote `authorized_keys`.
- **Import pasted key** - paste a PEM / OpenSSH private key. Used
  for migrating existing keys into the vault.
- **Reference key on disk** - file_ref mode; we record a path,
  never copy the file content.
- **Agent** - optional socket path + fingerprint hint.
- **opkssh** - provider config YAML + max cert age / refresh
  threshold parameters.
- **Client certificate (VPN)** - pick the certificate file (`.pfx`,
  `.p12`, `.pem`, `.crt`), a separate key file if the key is not inside
  it, and the file's password if it has one. Both AES-encrypted `.pfx`
  files (current OpenSSL and Windows exports) and older ones import.
  The password only opens the file and is not kept; the vault holds the
  certificate chain and the key. The certificate's own expiry date
  becomes the credential's expiry, so the list badge and the status bar
  warn before it lapses. The detail panel shows subject, issuer,
  SHA-256 fingerprint and chain, and **Replace certificate** imports a
  renewed one - every profile using the credential picks it up.

**Expiry.** Passwords, keys and API tokens take an optional expiry: pick
a date, type **in N days**, or click 30d / 90d / 365d; the field shows
how many days a picked date is away. Expired and soon-to-expire
credentials (14 days) get a badge in the list and a status bar warning.

### One-time codes (TOTP)

A Bitwarden / Vaultwarden item or a KeePass entry that carries a TOTP
(an `otpauth://` URI, a bare base32 secret, KeePassXC's `otp` field or
KeePass 2's TimeOtp fields) can answer verification-code questions:

- **Copy code** - the credential detail panel of such an item shows the
  current code and the seconds left.
- **SSH** - set **One-time code from** on a folder or connection (it
  inherits like the credential, and has its own **From Bitwarden** /
  **From KeePass** pickers). When the server asks for a password and a
  verification code (keyboard-interactive), the stored password answers
  the password question and the item's TOTP answers the code question;
  only what is left is asked. The credential and the code can come from
  different places - a key from the vault plus a code from Vaultwarden
  is one connection. Each answer is sent once per connect: if the server
  rejects it, you are asked next time instead of the app retrying into
  a lockout.
- **VPN** - an OpenConnect profile's second password can be the TOTP of
  an item (see Network profiles).

Picking an item for the code always uses its TOTP, whichever field you
click in the picker; an item with a password and a TOTP can be both the
credential and the code source. If the item has no TOTP or the server
cannot be reached, you are simply asked for the code.

Keeping the password and the TOTP in the same item puts both factors in
one place - convenient, but a leak of that vault gives both. ssh-tool
itself does not store TOTP secrets for that reason; hardware and app
tokens (MobilePASS and the like) are answered in the login prompt.

### Icon

Credentials accept the same custom-icon upload as connections.

### KeePass databases

ssh-tool can read secrets straight out of a KeePass `.kdbx` file
instead of storing them itself. KeePass stays the source of truth -
the file is opened **read-only** and never written to.

**Register a database** in Settings > External secrets > KeePass:

- **Source** - a local file (a **Browse** button opens a native file
  dialog so you don't type the path), or a remote file over **WebDAV**
  or **SFTP**.
- **Master password** and an optional **key file** - these are sealed
  in ssh-tool's own vault, so unlocking ssh-tool once opens KeePass
  too. There is no second prompt per connection.
- For remote sources, the transport credentials (WebDAV password, or
  SFTP password / host / user) are sealed in the vault as well.

**Reference an entry** two ways:

- Fastest: on a connection (or folder) in the detail panel, next to the
  **Credential** picker, click **From KeePass** (the button shows only
  once you have a database registered, and appears the moment you add
  one - no restart). A picker opens the database as a collapsible group
  tree with a search box (title / username / group), plus a **Refresh**
  button to pull an entry you just added in KeePass. Choose an entry and
  field, and ssh-tool creates a credential for it (named after the
  entry, filed under a "KeePass" credential folder) and assigns it right
  there. Picking the same entry again reuses the same credential.
  KeePass-backed credentials show a **database icon** and a "keepass"
  label so you can tell them apart from vault-stored passwords.
- Or from the credential editor: choose **From
  KeePass database**, pick the database, browse to the entry, and pick
  the field:

- the entry **password**, or
- a **custom field** holding a PEM private key, or
- an **attachment** (a private key file stored inside the entry).

The field type decides how it's used - an attachment or a key-looking
custom field authenticates as a private key; anything else as a
password. Entries are referenced by their **UUID**, so renaming or
moving them in KeePass does not break the link (only deleting the
entry does).

**Freshness for remote databases:**

- The file is fetched when you unlock the vault, and again on connect
  whenever the cached copy is more than a few minutes old - using a
  conditional request so an unchanged file isn't re-downloaded.
- If the remote is unreachable, the last cached copy is used and you
  are told it is **stale** rather than silently authenticating with
  old data.
- **Refresh** (in Settings > External secrets > KeePass, and in the entry picker itself)
  forces a pull - use it right after adding an entry in KeePass Desktop.
- The cached file is stored encrypted (it is the original KeePass
  blob, worthless without the vault-held master).

Decrypted databases live in memory only and are **wiped the moment the
vault locks**, exactly like the vault's own secrets.

**On several machines**: the databases you register stay on each machine (paths differ), while credentials travel with profile sync. A credential made on another machine uses the database registered here that holds its entry. A master password or key file that is not stored on this machine is reported as such, with a pointer to Settings > External secrets, not as a locked vault.

### Vaultwarden / Bitwarden servers

ssh-tool can also read secrets straight out of a self-hosted
**Vaultwarden** (or Bitwarden) server, **organizations and collections
included**. Like KeePass, the server stays the source of truth - it is
read **only** and never written to; the secret is decrypted at connect
time and never copied into ssh-tool's own store.

**Register a server** in Settings > External secrets > Bitwarden:

- **Server URL** - e.g. `https://vault.example.com`.
- **API key** - sign-in uses an API key, not your password. On the
  server, open **Settings > Security > Keys** and view the API key
  (a client id + client secret). In ssh-tool, pick an existing API-key
  credential or click **Create** to add one inline.
- **Master password** - sealed in ssh-tool's own vault and used only to
  decrypt the fetched vault. It is **write-only**: entered once, never
  shown again, and never sent to the server.
- **Network profile** (optional) - if the server is only reachable over
  a VPN, choose a **WireGuard** profile to dial the sync through.

**Shared catalogs**: a catalog placeholder that names a Bitwarden item is mapped to your own registered server as soon as you add or sync that server (with several servers, the one whose vault holds the item); there is nothing to bind by hand.

**Reference an item** the same two ways as KeePass:

- Fastest: on a connection or folder, click **From Bitwarden** next to
  the Credential picker (shown once a server is registered, live - no
  restart). The picker opens the vault as an **Organization > Collection
  > Item** tree with a search box and a **Sync** button. Choose an item
  and field, and ssh-tool creates and assigns a credential for it, filed
  under a "Bitwarden" credential folder. Bitwarden-backed credentials
  show a **shield icon** and a "bitwarden" label.
- Or from the credential editor: **From Bitwarden server**, pick the
  server, item, and field.

Resolvable fields: the item **password** or **username**, a **custom
field**, or a native **SSH-key** item's private key (which authenticates
as a key). Items are referenced by id, so renaming them on the server does not break the link. An item that sits in two collections is listed under both. Items in the server's trash are not offered; a credential that already points at one keeps working until the trash is emptied. Items saved by newer Bitwarden clients, which carry their own encryption key, work like any other.

**Freshness and offline** mirror KeePass: the vault syncs on unlock and
re-checks when a cached copy is older than a few minutes; a **Sync**
button forces a pull. If the server is unreachable, a cached copy is
used and marked **stale** rather than breaking a connect. The cache is
sealed with your vault, and decrypted vaults are wiped from memory the
moment the vault locks.

Sign-in is API-key only (no email/password or interactive 2FA login), and the server needs a certificate your OS trusts: with your own CA, add its certificate to the system's trusted ones.

Accounts with Bitwarden's newer encryption (V2), which Vaultwarden 1.38 and later gives to new accounts, are read like the older ones.

**On several machines**: server registrations stay on each machine, while credentials travel with profile sync. A credential made on another machine uses the server registered here that holds its item, even when that server was registered separately. A master password that is not stored on this machine is reported as such, not as a locked vault.

### Infisical servers

ssh-tool can also read secrets straight out of an **Infisical** server.
It is the simplest of the three external backends: Infisical decrypts
**server-side**, so there is **no master password** and **no vault sync**
- the value comes back over TLS and is read fresh on every connect,
never copied into ssh-tool's own store.

**Register a server** in Settings > External secrets > Infisical:

- **Server URL** - e.g. `https://infisical.example.com`.
- **API key** - sign-in uses a **machine identity** (Universal Auth). On
  the server, create a machine identity and a Universal Auth key (a
  client id + client secret), and add the identity as a **member of the
  project** whose secrets you want to read. In ssh-tool, pick an existing
  API-key credential or click **Create** to add one inline.
- **Network profile** (optional) - if the server is only reachable over a
  VPN, choose a **WireGuard** profile to dial through.
- **Test login** verifies the API key works.

**Reference a secret** the same two ways as the other backends:

- Fastest: on a connection or folder, click **From Infisical** next to
  the Credential picker (shown once a server is registered, live - no
  restart). The picker opens a **Project > Environment > secret** tree
  (nested folder paths shown as a prefix on the key) with a search box.
  Choose a secret, and ssh-tool creates and assigns a credential for it,
  filed under an "Infisical" credential folder. Infisical-backed
  credentials show a **lock icon** and an "infisical" label.
- Or from the credential editor: **From Infisical server**, pick the
  server and secret.

A secret whose value is a PEM private key is offered as an **SSH key**
(authenticates as a key); anything else is used as a password. Secrets
are referenced by project + environment + path + key.

**Freshness and offline**: every connect reads the secret fresh (a single
request). If the server is briefly unreachable, the **last value seen**
for that secret - sealed with your vault on disk - is used and marked
**stale** rather than breaking a connect. The access token lives only in
memory and is dropped the moment the vault locks.

Sign-in is Universal-Auth (API key) only, and the server needs a
certificate your OS trusts.

**On several machines**: server registrations stay on each machine, while credentials travel with profile sync. A credential made on another machine is read from the Infisical servers registered here; the first that returns the secret is used (and asked first next time). With no server reachable, the last value seen is used and marked stale, as above.

<a id="color-tags"></a>
## Color tags and visual cues

`color_tag` is a free-form colour string set on a folder or a
connection. Override semantics:

- Connection's `color_tag` wins if set.
- Otherwise resolved by walking up folder ancestors.

Picker accepts named palette colours (`red`, `orange`, `green`,
`blue`, `mauve`, etc. - full Catppuccin) or any hex value.

Visible in three places:

- **Sidebar tree** - 3 px inset left strip on the row.
- **Terminal tab strip** - 2 px top border in the active tab.
- **Terminal pane** - 3 px inset left shadow on the pane container.

Use this to make prod / staging / dev / per-customer at-a-glance
obvious without reading hostnames.

<a id="custom-icons"></a>
## Custom icons

Connections, folders, credentials and credential folders accept a
custom icon - PNG, SVG, JPG, WebP, or GIF, up to 256 KB - or a built-in
icon with a colour. Set via the **Icon** field in the editor:

- **Upload** - file picker, uploads + assigns in one step.
- **Clear** - reverts to the default icon (Lucide monitor / folder).

Image storage is content-addressed by MD5 in the `images` table; the
same icon used 600 times across an RDM import stores one row.

Default UI icons across the app use **Lucide** (server, folder, key,
key-round, lock, etc.) - emoji placeholders have been replaced. See
`iconMap.ts` in the frontend for the central mapping.
