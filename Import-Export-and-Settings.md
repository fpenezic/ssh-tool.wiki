# Import / export & settings

![Settings](images/settings.png)

<a id="import-export"></a>
## Import / Export

All import/export flows live in **Settings > Import** and **Settings > Export connections**.
The **Import** section is one page with a source picker at the top:
Devolutions RDM, OpenSSH config, MobaXterm, PuTTY / KiTTY, SuperPuTTY,
and ssh-tool archive. Every import is additive - existing rows are
never modified, re-running is safe.

### Devolutions RDM JSON import

Paste or upload an RDM JSON export. Builds the folder hierarchy
from backslash-separated `Group` paths, stores inline base64 PNG
icons (deduped by MD5), and resolves VPN jump references
(`VPN.VPNGroupName` and `Terminal.SSHGateways[]`).

Optional **target folder** dropdown places all imported top-level
folders under an existing folder.

Summary shows folders / connections / images created, jump
resolution count, and a "needs attention" list for entries that
referenced external credentials or private-key files (which we
never auto-import for security).

### ssh_config import

Paste an OpenSSH client config (`~/.ssh/config`). Each non-wildcard
`Host` alias becomes a connection. `HostName` / `User` / `Port`
land in overrides; `ProxyJump` becomes a jump chain (resolved
against other hosts in the same paste, otherwise carried as a raw
hostname). `IdentityFile` paths are recorded in the connection
notes - **we do not auto-import private keys off disk**.

Summary shows connections created, jumps resolved/unresolved,
IdentityFile paths noted.

### MobaXterm import

In MobaXterm: right-click **User sessions > Export** to produce a
`.mxtsessions` file, then load it in **Settings > Import >
MobaXterm**. SSH sessions become connections; the bookmark folder
tree (`SubRep` paths) is rebuilt, reusing existing folders on
re-import. Host, port and username are read; RDP / telnet / VNC
sessions are counted and skipped. MobaXterm's export contains no
passwords - attach credentials afterwards.

### PuTTY / KiTTY import

PuTTY has no export UI - sessions live in the registry. Export them
first:

```
reg export "HKCU\Software\SimonTatham\PuTTY\Sessions" putty-sessions.reg
```

then load the `.reg` file in **Settings > Import > PuTTY / KiTTY**.
Only `Protocol=ssh` sessions import (serial / telnet are skipped);
`user@host` in the HostName box is split into username + hostname.
KiTTY registry exports parse identically. UTF-16 `.reg` files (the
`reg.exe` default) are handled. PuTTY never stores passwords, so
nothing is lost in the move.

### SuperPuTTY import

SuperPuTTY keeps its sessions in a `Sessions.xml` file (usually
`%APPDATA%\SuperPuTTY\Sessions.xml`). Load it in **Settings > Import >
SuperPuTTY**. SSH sessions become connections and the SessionId folder
tree is rebuilt; RDP / telnet / other protocols are counted and skipped.
SuperPuTTY stores no passwords, so attach credentials afterwards.

### kafka-tool import

The kafka-tool Kafka GUI keeps its cluster profiles in
`~/.config/kafka-tool/profiles.json`. Load it in **Settings > Import >
kafka-tool**. Every profile becomes a connection with [Kafka](Sessions-and-Transfer#kafka)
enabled, in a `kafka-tool` folder: the SSH host (with its proxy jump) and
the bootstrap as that host sees it when the profile used a tunnel, else the
brokers directly with the Kafka tab as the default action. SSH passwords go
to the vault (unlock it first); key files are not read, so attach a key
credential afterwards - the import lists which connections need one.

### Export connections / archive

- Generate a TOML or JSON archive containing:
  - Selected folder subtrees (whole subtree included)
  - Plus any extra connections selected outside those folders
  - Optionally credentials referenced by the included connections,
    with secrets wrapped under a user-provided passphrase
    (argon2id + XChaCha20-Poly1305 - same crypto as the vault)
- **Copy** to clipboard or **Save as...** native dialog.
- Empty selection = export everything.

Single-connection export shortcut: **Right-click connection >
Export...** opens the same modal pre-loaded with just that connection
(no credentials included).

**Folder export shortcut**: **Right-click folder > Export folder...**
bundles every connection under that folder, recursively. The
archive's internal folder structure is preserved.

**What goes in the export**: ticked means included.

- **Notes** - per-connection free text (often internal docs, ticket numbers or owner contacts).
- **Tags** - connection and credential labels; untick so the recipient does not inherit your local taxonomy.
- **Color tags** - folder and connection colour overrides.
- **Custom icons** - the embedded icon images (deduplicated by content on import); without them recipients get default icons.
- **Local-shell connections** - off by default: telnet, serial, claude and other local shells are tied to this machine.
- **A connection's own credential link** - off by default when credentials are not included: the connection's `auth_ref` override is dropped, so on import it uses its folder's credential, which the recipient sets themselves.

### Import archive

Three ways to load an archive:

- **Paste** - drop TOML or JSON straight into the textarea (format
  is auto-detected).
- **Fetch** - pull from a URL (e.g. a sibling catalog's
  `/api/bundle?ids=...`).
- **Load file...** - native open dialog. Refuses files larger than
  32 MiB to keep stray binary picks from freezing the renderer.
  The chosen path is shown under the textarea so you can verify
  before applying.

Options:

- **Import into** - pick a target folder. Root folders and root-level connections from the archive land under the chosen folder; nested structure inside the archive is preserved relative to that root. Clear to import at root (default). If the chosen folder (or one above it) sets a credential, imported connections without their own use it for the hosts the archive names; the dry run warns about that.
- **On conflict**: Skip (default, keep existing rows by id), Rename (append " (imported)" to the new row), or Overwrite (replace by id). The dry run lists every connection an overwrite would point at a different host or port, since such a row keeps its saved password unless the archive restores one.
- **Link to existing credentials** - off by default. With it off, the archive's own references cannot reach what is already in your store (apart from what the **Import into** folder passes down, see above): a reference to one of your credentials (login, jump host, TOTP, Kafka or database) is dropped and the item inherits instead (the dry run lists those credentials); a jump hop through one of your hosts is cleared, since that host would log in with its saved credentials; an archive folder matching one of yours that passes a credential down is imported as a new folder instead of merged; and Overwrite leaves alone every connection or folder of yours that holds or passes down credentials (a credential reference, a saved SSH or VNC password, or a connection like that below the folder), importing the archive's version as a new row. Turn it on to re-import your own export; leave it off for an archive from someone else, which could otherwise point a host it adds at one of your saved passwords or API tokens.
- **Passphrase** - required only if the archive carries an
  encrypted credentials block.
- **Dry-run** - see what would happen before applying.
- **Apply** - writes the changes; the connection / credential
  trees reload after.

Internal: the importer maintains OLD->NEW id maps for folders,
credentials, and `auth_ref` references. Folders are topologically
sorted so parents land before children. Missing parents fall back
to root with a warning.

<a id="settings"></a>
## Settings

The side-nav groups the panels as the app does: **General**, **Terminal**, **Connections**, **Security**, **Data**, **Integrations** and **Diagnostics**; the headings below are `Group > Section`. Settings opens on the last-opened section (persisted as `settings_active_section`), the first time on **Appearance**, and every section can be found by name in the command palette (`>`). A switch, tick box or choice takes effect on the click. Text fields (addresses, ports, paths, server settings) wait for **Save**, which is greyed out until something changed, with **Discard** and an "Unsaved changes" marker next to it. A network profile with unsaved changes asks Save / Discard / Stay before another profile opens.

### General > Appearance

- **UI theme** - Mocha / Latte / High contrast. Applies to the app itself; terminal colours are set under Terminal.
  - *Mocha (default dark)* - Catppuccin Mocha.
  - *Latte (light)* - Catppuccin Latte. Light background, dark text, for bright rooms and projector demos.
  - *High contrast (dark)* - Mocha with the muted text and borders lifted, for reading in direct sunlight.
- **Density** - Compact / Comfortable / Cozy. Drives the row padding on the connection and credential trees. Compact is the default; Cozy works well on a 4K monitor.
- **UI font size (px)** - the size of the main text: tree rows, menus, descriptions, fields. Field labels, badges and secondary columns (a host next to its name) are a step smaller, titles a step larger, and no text goes under 10px; fields and buttons grow with it. 11-18, default 13. The terminal has its own font size.
- **Compact title bar (experimental)** - desktop, off by default, applies after a restart. Drops the system title bar: the tab bar (and a detached window's top bar) takes its place, so terminals get the extra row. Drag the empty part of the bar to move the window, double-click it to maximise. Windows and Linux get minimise / maximise / close buttons at the right end; macOS keeps its traffic lights. The log tail window keeps the system frame.
- **Show session uptime in tab bar** - opt-in. A small "5m" / "2h" timer next to each connected tab's name.
- **Show server status for the focused session** - load, memory, disk and users of the focused session's host in the status bar, every 10 s, from a read-only probe on the host.
- **Warn about failed systemd units** - a red "N failed" next to the server status. Single units can be ignored per host in System status > Services.

### General > Connection tree

- **Jump host marks** - Off / Bastions only (default) / Bastions and routed connections. See *Jump host marks* in section 3.
- **Color tag as row background** - opt-in. In addition to the 3px left strip, tints the whole row with the connection or folder's colour tag.
- **Emphasise active session row** - opt-in. The tree row of the focused terminal tab gets a brighter highlight, so it stands out from other live connections.

### General > Window & startup

- **Minimise to tray** - the minimise button hides the window into the system tray instead of dropping it to the taskbar. Saved as `minimize_to_tray`.
- **Close to tray** - the close button hides the window into the tray instead of quitting; use **Quit** from the tray menu to exit. Saved as `close_to_tray`. SSH sessions and port forwards keep running while hidden. Without it, closing the window with a session alive asks first. Tray options do not apply on macOS (minimising goes to the Dock, and the menu-bar icon offers Show window / Quit). On Linux the tray icon needs StatusNotifier support; stock GNOME needs the AppIndicator extension, and without a visible tray icon close-to-tray makes the window hard to get back.
- **Tray icon** - a click shows or hides the window. The right-click menu has **Show window**; **VPN profiles** and **Tunnels**, each ticked while it runs, where a click starts or stops it without opening the window (a failure comes back as a notification); **Favorites** and **Recent** (the last 10 connected, favorites left out - the same lists as Quick access above the tree), where a click opens the window and connects like a double-click in the tree; **Lock vault**; and **Quit**, which asks first when sessions are open. Empty submenus are left out.
- **Startup: Reopen last session** - **Ask** (default) offers to reconnect the tabs that were open at the last quit once the vault unlocks, **Always** does it without asking, **Never** starts empty (the last session is still remembered). SSH connections, inventory hosts and local shells come back with their titles, tab groups and split panes; quick connects and VNC consoles do not. A pane that cannot reconnect is dropped and its split closed.

### General > Notifications

- **Desktop notifications** - the master switch for OS notifications (saved as `notifications_enabled`, on by default). Off silences every kind below.
- One switch per kind, each on by default (saved as `notify_<kind>`): **Connection prompts** (a host key to confirm, a username, a password or code, a VPN login that did not finish), **LLM (MCP) approvals** (a command to approve, connections or a facts run the LLM prepared), **Session sharing** (a guest waiting to join), **Programs in the terminal** (OSC 9 / 777 from a program, such as Claude Code waiting for your input) and **Updates** (a new version, once per version).
- Except for updates, a notification shows only while the app is in the background. The taskbar flash for a prompt does not depend on these switches. A failed start or stop from the tray menu answers only to the master switch.

### General > Updates

- **Check for updates** - on by default. The app asks GitHub Releases 5 s after launch and then every 6 hours, falling back to sshtool.app when GitHub is unreachable; a new release shows as a green pill in the status bar. Off means the pill never appears and no request leaves the app. No telemetry: the request is a plain GET.
- **Channel** - **Stable** (releases only, the default) or **Release candidates** (also the `vX.Y.Z-rcN` test builds of the next release; leaving the channel keeps a candidate until the next release overtakes it).
- **Install update** - **Check now**; when a newer build exists, the release notes open with a download and **Restart and install**. The status-bar pill opens the same dialog.

### Terminal > Terminal

- **Font size** - the current size and a reset to 13; Ctrl+wheel (a two-finger pinch on touch screens) zooms inside any terminal.
- **Font family** - a CSS font-family stack. Defaults to `ui-monospace, 'JetBrains Mono', Menlo, monospace`. Clear to reset.
- **Color scheme** - pick from the built-in list, with a live preview.
- **GPU rendering (WebGL)** - draws the terminal on the graphics card. Off by default: on some GPUs it garbles text. Applies to newly opened tabs. On Android terminal tabs always use canvas; the setting still applies to recording playback there.
- **Copy / paste** - Windows / Linux / macOS model, picked from your OS on first launch. *Windows*: Ctrl+Shift+C / Ctrl+Shift+V, right-click copies a selection or pastes, Ctrl+C copies and clears a selection (with none it is SIGINT). *Linux*: copy on select, Ctrl+Shift+C/V or middle-click, right-click pastes, Ctrl+C is always SIGINT. *macOS*: Cmd+C / Cmd+V, right-click pastes.
- **Scrollback (lines)** - lines kept per tab. Default 5000, range 500..100000. New sessions get the limit at once; open terminals adopt it but do not grow their buffer retroactively. After a detach, redock or reload only the last ~8000 lines come back.
- **Release background scrollback (s)** - frees a hidden tab's scrollback after this many seconds to save memory; it comes back when you return to the tab. 0 = at once, -1 = never.
- **Auto-close tab on clean exit** - a tab whose shell exits cleanly (`exit 0`, Ctrl+D) closes. Errors and dropped connections stay open so you can read the reason.
- **Show when each command was run** - the time at the right edge of each command line. Always recorded, so it also shows commands run before you turned it on.
- **Copy button on command output** - point at the right side of a command's output and a Copy button copies the command and everything it printed. Ctrl+Shift+click selects a command and its output with this option off too.

### Terminal > Shells

- **In-app local shell** - which shell the top-bar **Local shell** button (labelled `Local: <shell>`) opens on a plain click. **Auto** lets the app pick: on Windows WSL when present, then PowerShell, then cmd; elsewhere `$SHELL`. The chevron next to the button opens any of the others one-off and has a "Default for plain click" selector that mirrors this setting. Saved as `local_shell_kind`.
- **Start in directory** - where a local shell opens. Empty means your home directory. A saved local-shell connection can override it in the connection editor. For **WSL** this takes a Linux path (`/srv/app`); a Windows path works too and is mapped to `/mnt/...`. Saved as `local_shell_dir`.
- **External terminal** - four cards on Windows: **Windows Terminal** (falls back to PowerShell when `wt` is not installed), **PowerShell**, **Command Prompt** and **WSL (default distro)** (runs `ssh` inside WSL, with its OpenSSH client, `~/.ssh/config` and `known_hosts`). It drives **External OS terminal** in the local shell menu (a fresh shell, nothing attached) and **Open in external terminal** on a connection's right-click (runs `ssh user@host` with the resolved port and jump chain). macOS always uses Terminal.app; Linux uses `$TERMINAL` when set, else the first of `x-terminal-emulator`, gnome-terminal, konsole, xfce4-terminal, alacritty, kitty, foot, xterm. Saved as `external_terminal_kind`.

### Terminal > Snippets

Add, edit and delete command snippets (see [Snippets](Sessions-and-Transfer#snippets)). List on the left, editor on the right; tags are comma-separated.

### Terminal > Workspaces

Save the current tab set as a new workspace, overwrite one, open or delete (see [Workspaces](Sessions-and-Transfer#workspaces)). The status bar's Workspaces popover does the same.

### Terminal > Session recording

Right-click a tab (or use the command palette) to record a session's terminal output to an asciicast v2 `.cast` file, replayable with asciinema or any web player. Only output is written, never keystrokes, so typed passwords do not land in the file; what the session prints does, in plaintext, and the file is not encrypted.

- **Recordings folder** - **Browse recordings...** lists and plays them; **Change folder...**, **Reset to default** and **Open folder**.
- **Ask before starting a recording** - a confirmation, so a misclick does not quietly start writing the session to disk.

### Connections > Connection

- **Connect timeout** - seconds, default 20. Applies to the TCP dial and SSH handshake on every hop, and to opening a channel through a bastion. Raise for slow links, lower to fail fast. Saved as `connect_timeout_seconds`.
- **Auto-reconnect** - for sessions with auto-reconnect on: **Attempts** (default 5) and **Longest wait between attempts** (default 16 s); the wait doubles from 1 s.
- **Connect all** - opening a folder or a multi-selection: **Handshakes at once** (default 4, at most 10), **Pause between starts** (default 150 ms, at least 50) and **Ask before connecting more than** (default 5 hosts). Every handshake in progress counts against a bastion's sshd `MaxStartups` (default 10); past it new ones are dropped as "handshake failed: EOF".
- **Shared bastion** - **Keep open after last session**: how long the shared connection to a jump host stays open after the last session through it closes (default 10 s, 0 closes it at once).

### Connections > Network profiles

VPN profiles: WireGuard built in, NetBird, Tailscale, OpenConnect, OpenVPN and Check Point through plugins, and each profile's app proxy. See [Network profiles](Networking-and-Tunnels#network-profiles).

### Connections > Liveness probe

Reachability dots on connection rows in open folders; see *Liveness probe* in section 3. **Enable liveness probe**, **Keep the WireGuard tunnel warm while probing** (off: the probe rides an open tunnel but does not hold it up), **Also probe dynamic inventory hosts** (running entries only) and **Re-probe every** N seconds (at least 10).

### Connections > Browser launcher

- **Browser path** - used by a SOCKS5 forward's **Open URL...** action. Detected engines: Chromium and Firefox families.
- The launcher always uses a temporary profile; your main browser's cookies and history stay untouched.

### Security > Vault

- **Auto-lock after idle (minutes)** - 0 = never (default). Mouse movement, key presses and scrolling reset the timer. On timeout the vault locks while open SSH sessions and port forwards keep running. After a lock the next unlock asks for the master passphrase even when the auto-unlock sidecar is there, until you unlock explicitly - otherwise the lock would be invisible.
- **Unlock vault** / **Lock now** - Lock now forgets the in-memory key and the auto-unlock sidecar, so the next launch asks for the passphrase too.
- **Change master passphrase** - current, new and confirm. Re-encrypts every secret with a key from the new passphrase and refreshes the auto-unlock sidecar. Existing backups still need the old passphrase: make a fresh backup right after.
- Where the platform keeps the auto-unlock sidecar in the older format (its key can fall back to the hostname), a warning says so; Lock now removes the sidecar.

### Security > External secrets

KeePass databases, Bitwarden / Vaultwarden and Infisical, one tab each: where credentials can read their secrets from instead of the vault. See [Credentials](Connections-and-Credentials#credentials).

### Security > Audit log

A local, append-only record of sensitive operations: vault unlock / lock / passphrase change, backup create / restore, SSH connect / disconnect, database writes, LLM (MCP) actions when their logging is on. It lives in `audit.db` next to the rest of your data and normally stays on this machine: backups and sync leave it out. Only if `audit.db` cannot be opened do events go to `store.db`, which backups and sync include. Audit rows a restored older backup brings back in `store.db` move into `audit.db` on the next start.

- **Insights** - for 7 / 30 / 90 days or all: events, SSH connects, time connected, average and longest session, activity by hour, top hosts, top actions, LLM actions, and failures and denials. Clicking an item filters the list below.
- The event list: **Filter**, **Limit**, sort by time or action, expand a row's details, **Export CSV**.
- **Retention** - **Keep events** for a fixed time (30 days up to 5 years) or **Forever** (the default). With a time set, older events are deleted right away (after a confirm) and then at every start and once a day; the change itself is logged. It applies to this machine only: the setting is kept outside the profile, so neither sync nor a backup restore carries it, and it never deletes another machine's history. **Delete events older than (days)** and **Purge** clear old events once, by hand.

### Data > Backup & restore

The vault, the SQLite store, and all settings are bundled into a single encrypted file sealed with your vault master passphrase (Argon2id 64 MiB / XChaCha20-Poly1305). Backups land in `<DataDir>/backups/`. The SQLite snapshot is taken via `VACUUM INTO`, so it's consistent even mid-write.

- **Automatic daily backup** - when on, a background scheduler takes a backup at app start and then once every 24h. It needs the auto-unlock sidecar to recover the passphrase without prompting; if the vault is locked and no sidecar is set up, the run is silently skipped.
- **Keep last N** - auto-backups (`ssh-tool-auto-*`) and pre-restore safety snapshots (`pre-restore-*` directories, written before every restore) are pruned to the same N (default 7). Manual backups (`ssh-tool-backup-*`) are never auto-deleted.
- **Create backup now** - manual snapshot button.
- **Restore** - decrypts the chosen backup, verifies its embedded SHA-256 checksums, snapshots the current store + vault to `backups/pre-restore-<ts>/` as a safety undo, then **stages** the new files in `<DataDir>/pending-restore/`. The actual swap runs at the next app start, before SQLite reopens the store - in-process Windows file handles otherwise reject the overwrite. Quit and reopen the app to complete the restore. The auto-unlock sidecar is invalidated by the swap.
- **Delete** - removes a backup file from the list.

The backups directory is intentionally next to the live data so crash-recovery doesn't depend on external storage. For off-site safety, copy the `.sshtool-backup` files elsewhere - they are fully self-contained and verified by the passphrase + checksums on restore.

### Data > Sync

Personal multi-machine sync. The whole profile travels: connections, folders, credentials, the vault, custom icons, settings, snippets, workspaces. Pick a **Transport** at the top of the section, set the **sync passphrase** once (it applies to every backend), then use **Status**, **Manual sync**, and **Automatic** below.

**Transports.** Five backends, all interchangeable - the snapshot and the push/pull logic are identical, only where it lands differs:

- **WebDAV** - any server you control (Nextcloud, Apache mod_dav, `rclone serve webdav`, ...). URL, username, password. HTTPS required (plain http only for localhost).
- **SSH / SFTP** - a directory on any SSH server; auth reuses a vault credential or a key/password you type in.
- **Dropbox**, **OneDrive**, **Google Drive** - your own cloud account. See [Cloud sync](#cloud-sync) below.

**Encrypted before upload.** The snapshot is the same sealed envelope backups use (argon2id + XChaCha20-Poly1305), locked with a **sync passphrase** independent of the vault passphrase. The remote only ever stores ciphertext plus a tiny meta file with a version counter - a compromised host learns nothing.

**Sync passphrase - one place.** The passphrase seals the snapshot on whichever backend is active, so it is a single field at the top of the section, not per-backend. It lives in this machine's vault (sync needs an unlocked vault). Use the same one on every machine. Changing an existing passphrase asks for confirmation: it invalidates pulls of any snapshot sealed with the old value until you push a fresh one over it.

**Manual sync.** **Push** sends this machine's profile to the server. **Pull** replaces this machine's profile with the server's - applied **live, with no restart**: the connections appear immediately and open SSH sessions stay up. (If the machines use different *vault* passphrases, the connections still apply live and only the secrets ask for one restart - never a passphrase prompt.) A version counter keeps it safe: Push is refused when the server has changes this machine hasn't pulled; **Force push** overwrites it deliberately.

**Automatic** (opt-in):

- **Auto sync** pushes your changes ~90 seconds after you stop editing (and on quit), and checks the server for newer versions every N minutes (default 5). When another machine pushed a newer version, a status-bar pill and a toast offer a one-tap pull. Auto-push is skipped while the server is ahead - conflicts are yours to resolve.
- **Apply incoming changes automatically** pulls newer versions in the background instead of just notifying - but only when this machine has no unsaved changes *and* you aren't mid-edit (no text field focused, no dialog open). Otherwise it waits for an idle moment or leaves the notification, so a pull never rearranges the tree out from under you.

**New machine setup**: fill in the transport, hit Pull (applies live), and if prompted, unlock once with the vault passphrase from the source machine. Push and pull are recorded in the audit log.

<a id="cloud-sync"></a>

#### Cloud sync (Dropbox, OneDrive, Google Drive)

Sync to your own consumer cloud account instead of a server. Sign-in is OAuth with PKCE and a loopback redirect: you click **Connect**, a browser tab opens, you authorize, and a refresh token is stored in this machine's vault. As with every backend the provider only ever holds the sealed snapshot - it never sees your connections or secrets.

You supply your **own app credentials** (a one-time setup per provider), so the sync runs entirely through your own cloud account - there is no shared ssh-tool app and no shared rate limit. Each panel shows the exact **redirect URI** to register, with a Copy button.

- **Dropbox.** In the [Dropbox App Console](https://www.dropbox.com/developers/apps), create an app with **Scoped access** and **App folder** access. Under Permissions enable `files.content.read` and `files.content.write` (then Submit). Under Settings - OAuth 2, keep **Allow public clients (PKCE)** on and add the redirect URI the panel shows. Paste the **App key**. The sync folder inside the app folder is configurable.
- **OneDrive.** In the Azure Portal (Entra ID) register an app, add a **Mobile and desktop applications** platform with the redirect URI the panel shows, and grant the `Files.ReadWrite.AppFolder` + `offline_access` delegated permissions. Paste the **Application (client) ID**. Pick an **account type** - personal (`/consumers`), work / school (`/organizations`), or either (`/common`) - to match your account and the app's "Supported account types". A business-only OneDrive works with the work / school option.
  > OneDrive is not yet verified against a live account. It shares the tested Dropbox / Google sign-in and transport plumbing, but treat it as beta.
- **Google Drive.** In the Google Cloud Console create an OAuth client of type **Desktop app**, and add the `drive.appdata` scope on the OAuth consent screen. Paste the **client ID** and **client secret**. Google requires a secret even for a Desktop app - it is not truly confidential for an installed app, but is kept in this machine's vault. Google accepts any loopback port, so no redirect URI needs registering.

Each backend tracks its own version counter, so switching backends never triggers a false "this machine is ahead". To connect a fresh machine to the same cloud account, register the same app credentials there and Connect; the first Pull brings the profile down.

### Data > Import, Data > Export connections

See [Import / Export](#import-export).

### Integrations > LLM (MCP) access, Integrations > Session sharing

See [Share a session with an LLM (MCP)](Networking-and-Tunnels#llm-mcp) and *Share a session to a web browser* in section 7.

### Integrations > Desktop integration

Per-user, no administrator rights.

- **Install to ...** - when ssh-tool runs from somewhere it is not installed (a download folder) - offered at startup once the tree has a connection or a catalog (not while it is empty, as on the first start right after the vault is created) - copies it to the per-user install location and creates the Start menu / applications menu entry; it stays updatable from inside the app. **Replace the installed copy** when another copy is installed; **Don't offer this at startup**; **Remove desktop integration** deletes the entry, icon and copy (connections, credentials and settings are not touched).
- **Unattended install (Intune and other deployment tools)**: `ssh-tool.exe --install` does the same per-user install without a window and exits with 0 (done) or 1 (failed, with the reason on the console); `--quiet`, `/quiet` and `/S`, which deployment tools often add, are accepted and change nothing (it never asks anything); add `--no-url-handler` to leave the `ssh-tool://` link handler alone (neither registered nor re-pointed). On Windows it also registers that handler (catalog "Open in ssh-tool" links) and an entry in Installed apps (HKCU, version in `DisplayVersion`, kept current by in-app updates). Running it with a newer exe upgrades in place. `ssh-tool.exe --uninstall` removes the copy, the Start menu entry, the Installed apps entry and the link handler; connections, the vault and settings stay. For Intune: a Win32 app with install command `ssh-tool.exe --install`, uninstall command `ssh-tool.exe --uninstall`, install behaviour **User**, and as detection rule the file `%LOCALAPPDATA%\Programs\ssh-tool\ssh-tool.exe` or the registry value `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\ssh-tool` `DisplayVersion`. On Linux the same two options install into `~/.local/bin` with the applications menu entry.
- **File manager** - adds **Open in ssh-tool** to the right-click menu on directories: Windows Explorer (folder and folder background), KDE Dolphin and the GNOME Nautilus Scripts submenu. It opens the default local shell as a tab already in that directory. Not on macOS yet. It runs `ssh-tool --open-dir <path>`, which also works from scripts.
- **Links** - binds `ssh-tool://` links to this app, so "Open in ssh-tool" buttons on a web page or in another tool launch it.
- A registration that points at a different copy of ssh-tool than the one running is flagged, with a button to re-register it here.

### Diagnostics > Logs, Diagnostics > About

**Logs** is a live tail of backend log lines (the last 2000); the persistent `app.log` rotates at 5 MiB and keeps the last 3. See [Logs](#logs). **About** shows the version, commit, schema, platform, installed plugins, data and log locations and the bundled components. Its links open the GitHub repository, the issue tracker, the user guide, this version's release notes, the website, the VPN plugin releases and **Report a security issue** (a private report to the maintainer, not a public issue).

<a id="logs"></a>
## Logs

The backend's `log.Printf` output is teed three ways: a ring buffer
(cap 2000 lines) feeding the live in-app tail, stderr (visible in
dev / when launched from a terminal), and a rolling file on disk.

The file lives under `%APPDATA%\ssh-tool\logs\app.log` on Windows
(equivalent XDG dir on Linux) and is rotated at 5 MiB with three
historical files retained (`.1`, `.2`, `.3`). The current file path
is shown above the live tail in the Logs panel.

The Logs panel offers:

- **Filter** - substring filter against the lines.
- **Enabled** - toggle the ring + event emit. When off,
  `log.Printf` still writes to stdout but the in-app tail goes
  quiet. Persisted as `app_log_tail_enabled`.
- **Auto-scroll** - sticks to the bottom on new lines.
- **Clear** - empties the ring.
- **↻** - re-fetch snapshot from backend.

Useful for diagnosing failed SSH connects, slow RDM imports,
opkssh OIDC flow problems.

## Storage locations

Everything lives in the app's data folder: `%APPDATA%\ssh-tool`
(Windows) or `$XDG_DATA_HOME/ssh-tool`, by default
`~/.local/share/ssh-tool` (Linux).

- **SQLite database** (`store.db`) - connections, folders,
  credential metadata, network profiles, port forwards, known hosts,
  icons, settings, snippets, workspaces. The schema migrates itself on
  start; Settings > About shows its version.
- **File vault** (`vault.enc`) - encrypted credential secrets,
  per-connection passwords, client certificates.
- **Auto-unlock sidecar** (`vault.enc.local.key`) - optional, machine-
  bound (DPAPI on Windows, machine id on Linux); no OS keychain is used.
- **Rolling log file** - `%APPDATA%\ssh-tool\logs\app.log` (Windows)
  or the equivalent XDG dir on Linux. 5 MiB cap, three historical
  files kept (`.1`, `.2`, `.3`). Path shown in Settings > Logs.
