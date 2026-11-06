# Import / export & settings

![Settings](images/settings.png)

<a id="import-export"></a>
## Import / Export

All import/export flows live in **Settings → Import / Export**.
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

In MobaXterm: right-click **User sessions → Export** to produce a
`.mxtsessions` file, then load it in **Settings → Import →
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

then load the `.reg` file in **Settings → Import → PuTTY / KiTTY**.
Only `Protocol=ssh` sessions import (serial / telnet are skipped);
`user@host` in the HostName box is split into username + hostname.
KiTTY registry exports parse identically. UTF-16 `.reg` files (the
`reg.exe` default) are handled. PuTTY never stores passwords, so
nothing is lost in the move.

### SuperPuTTY import

SuperPuTTY keeps its sessions in a `Sessions.xml` file (usually
`%APPDATA%\SuperPuTTY\Sessions.xml`). Load it in **Settings → Import →
SuperPuTTY**. SSH sessions become connections and the SessionId folder
tree is rebuilt; RDP / telnet / other protocols are counted and skipped.
SuperPuTTY stores no passwords, so attach credentials afterwards.

### kafka-tool import

The kafka-tool Kafka GUI keeps its cluster profiles in
`~/.config/kafka-tool/profiles.json`. Load it in **Settings → Import →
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
- **Copy** to clipboard or **Save as…** native dialog.
- Empty selection = export everything.

Single-connection export shortcut: **Right-click connection →
Export…** opens the same modal pre-loaded with just that connection
(no credentials included).

**Folder export shortcut**: **Right-click folder → Export folder…**
bundles every connection under that folder, recursively. The
archive's internal folder structure is preserved.

**Strip toggles** in the export modal control what gets included:

- **Notes** - drop per-connection free text (commonly holds
  internal docs / ticket numbers / owner contacts).
- **Tags** - clear connection + credential labels so the recipient
  doesn't inherit your local taxonomy.
- **Color tag** - clear folder + connection color overrides.
- **Custom icons** - drop the embedded icon images (they otherwise
  travel in the archive and are deduplicated by content on import);
  recipients get default icons.
- **Convert credential override to inherit** (on by default when
  credentials aren't included) - rewrites each connection's
  `auth_ref` override to `nil` so on import the connection falls
  back to its folder's credential. Keeps imports usable when the
  recipient supplies their own folder-level credentials.

### Import archive

Three ways to load an archive:

- **Paste** - drop TOML or JSON straight into the textarea (format
  is auto-detected).
- **Fetch** - pull from a URL (e.g. a sibling catalog's
  `/api/bundle?ids=…`).
- **Load file…** - native open dialog. Refuses files larger than
  32 MiB to keep stray binary picks from freezing the renderer.
  The chosen path is shown under the textarea so you can verify
  before applying.

Options:

- **Import into** - pick a target folder. Root folders and
  root-level connections from the archive land under the chosen
  folder; nested structure inside the archive is preserved
  relative to that root. Clear to import at root (default).
- **On conflict**: Skip (default, keep existing rows by id),
  Rename (append " (imported)" to the new row), or Overwrite
  (replace by id).
- **Passphrase** - required only if the archive carries an
  encrypted credentials block.
- **Dry-run** - see what would happen before applying.
- **Apply** - writes the changes; the connection / credential
  trees reload after.

Internal: the importer maintains OLD→NEW id maps for folders,
credentials, and `auth_ref` references. Folders are topologically
sorted so parents land before children. Missing parents fall back
to root with a warning.

<a id="settings"></a>
## Settings

Side-nav with grouped panels (last-opened section persists as
`settings_active_section`). A switch, tick box or choice takes effect
on the click. Text fields (addresses, ports, paths, server settings)
wait for **Save**, which is greyed out until something changed, with
**Discard** and an "Unsaved changes" marker next to it. A network
profile with unsaved changes asks Save / Discard / Stay before another
profile opens.

### Appearance → Appearance

- **UI theme** - Mocha / Latte / High contrast.
  - *Mocha (default dark)* - Catppuccin Mocha. Same theme as
    earlier releases, now routed through CSS variables so the
    palette swap below is a one-class flip on `<html>`.
  - *Latte (light)* - Catppuccin Latte. Light background, dark
    text. Useful in bright rooms / projector demos. Repaints
    every panel, not just the readability-sensitive bits - the
    refactor that landed in this release reaches every Svelte
    component.
  - *High contrast (dark)* - Mocha with the muted text steps
    and borders pushed up for direct-sun readability on a laptop
    outdoors. Doesn't repaint the whole palette; just lifts the
    too-dim bits.
- **Density** - Compact / Comfortable / Cozy. Drives the row padding
  on the connection / credential trees. Compact is the default;
  Cozy works well on a 4K monitor.
- **UI font size (px)** - scales the whole app's rem-based sizes
  (tree, panels, modals). 11-18, default 13. Terminal has its own
  font size knob.
- **Compact title bar (experimental)** - desktop, off by default,
  applies after a restart. Drops the system title bar: the tab bar
  (and a detached window's top bar) takes its place, so terminals get
  the extra row. Drag the empty part of the bar to move the window,
  double-click it to maximise. Windows and Linux get minimise /
  maximise / close buttons at the right end; macOS keeps its traffic
  lights. The log tail window keeps the system frame.
- **Show session uptime in tab bar** - opt-in. Small "5m" / "2h" /
  "1d3h" indicator next to each connected tab's label showing how
  long the session has been up. Refreshes every 30 s.

### Appearance → Connection tree

- **Jump host marks** - Off / Bastions only (default) / Bastions and
  routed connections. See *Jump host marks* in section 3.
- **Color tag as row background** - opt-in. In addition to the
  3px left strip, tints the whole row with the connection /
  folder's colour tag (~14 % opacity, brighter on hover /
  selection).
- **Emphasise active session row** - opt-in. The tree row matching
  the currently focused terminal pane gets a bright cyan inset on
  the right edge so it stands out from other live (but not focused)
  connections.

### Appearance → Connection

- **Connect timeout (seconds)** - applies to both TCP dial and SSH
  handshake on every hop, and to opening a channel through a bastion.
  Default 20s; raise for slow / unreliable links, lower to fail fast.
  Saved as `connect_timeout_seconds`.
- **Auto-reconnect** - number of attempts (default 5) and the longest
  wait between them (default 16 s); the wait doubles from 1 s.
- **Connect all** - handshakes at once (default 4, at most 10), pause
  between starts (default 150 ms, at least 50) and the host count above
  which it asks first (default 5). The limits exist because every
  handshake in progress counts against a bastion's sshd `MaxStartups`
  (default 10); past it new ones are dropped as "handshake failed:
  EOF".
- **Shared bastion** - how long the shared connection to a jump host
  stays open after the last session through it closes (default 10 s,
  0 closes it at once).
- **In-app local shell** - which shell the top-bar **Local
  shell** button opens on plain click. Auto + per-platform list
  (Windows: WSL / PowerShell / cmd; macOS: zsh / bash; Linux:
  bash / zsh / sh). The dropdown chevron next to the button
  still lets you launch any of the others one-off, and contains
  a "Default for plain click" selector that mirrors this
  setting. The button label updates to show the current default
  (e.g. `Local: WSL`). Saved as `local_shell_kind`.
- **Start in directory** - where a local shell opens. Empty means your
  home directory, which is what every other terminal on the system
  does. A saved local-shell connection can override it with its own
  directory, in the connection editor. For **WSL** this takes a Linux
  path (`/srv/app`); a Windows path works too and is mapped to
  `/mnt/...` the way WSL always does. Saved as `local_shell_dir`.
- **File manager integration** - adds **Open in ssh-tool** to the
  right-click menu on directories: Windows Explorer (folder and
  folder background), KDE Dolphin, and the GNOME Nautilus Scripts
  submenu. Picking it opens the default local shell (setting above)
  as a tab already cd'd into that directory - like "Open in
  Terminal", but inside the window that holds your SSH sessions.
  Per-user registration, no admin rights; the same card removes it.
  Not available on macOS yet. Under the hood it launches
  `ssh-tool --open-dir <path>`, which also works from scripts.
- **External terminal** - three radio cards (Windows Terminal /
  PowerShell / Command Prompt). Drives both the **Native
  terminal** top-bar button and the **Open in external terminal**
  connection right-click action. Only matters on Windows;
  macOS opens Terminal.app; Linux picks `$TERMINAL` first then a
  fallback list. Saved as `external_terminal_kind`.
- **Window → Minimise to tray** - when on, clicking the minimise
  button hides the window into the system tray instead of
  dropping it to the taskbar. Saved as `minimize_to_tray`.
- **Window → Close to tray** - when on, clicking the close (×)
  button hides the window into the tray instead of quitting.
  Saved as `close_to_tray`. With this on you have to use **Quit**
  from the tray menu (right-click) to actually exit. SSH sessions
  and port forwards keep running while hidden. If a session is
  alive and you click × *without* close-to-tray on, you'll get a
  warn-before-quit confirm prompting you to disconnect.
- **Tray icon** - a click shows or hides the window. The right-click
  menu has **Show window**; **VPN profiles** and **Tunnels**, each
  ticked while it runs, where a click starts or stops it without
  opening the window (a failure comes back as a notification);
  **Favorites** and **Recent** (the last 10 connected, favorites left
  out - the same lists as Quick access above the tree), where a click
  opens the window and connects like a double-click in the tree;
  **Lock vault**; and **Quit**, which asks
  first when sessions are open, the same as closing the window. Empty
  submenus are left out.
- **Startup → Reopen last session** - **Ask** (default) offers to
  reconnect the tabs that were open at the last quit once the vault
  unlocks, **Always** does it without asking, **Never** starts empty
  (the last session is still remembered). SSH connections, inventory
  hosts and local shells come back with their titles, tab groups and
  split panes; quick connects and VNC consoles do not. A pane that
  cannot reconnect is dropped and its split closed.

### Appearance → Terminal

- **Copy / paste mode** - Windows / Linux / Mac model.
- **Font size** - current size + Ctrl+wheel zoom hint.
- **Font family** - CSS font-family stack. Defaults to
  `ui-monospace, 'JetBrains Mono', Menlo, monospace`. Clear to reset.
- **Scrollback (lines)** - how many lines xterm keeps per session.
  Default 5000, range 500..100000. New sessions get the limit
  immediately; existing terminals adopt the option but don't grow
  their buffer retroactively.
- **Theme** - pick from the built-in list. Live preview.
- **Auto-close tab on clean exit** - toggle. When enabled, a tab
  whose shell exits cleanly (Ctrl+D or `exit 0`) auto-closes and
  removes the session. Non-zero exits and network drops still leave
  the tab around so you can read the reason.

### Appearance → Browser launcher

- **Browser path** - used by SOCKS5 forwards' "Open URL…" action.
  Detected engines: Chromium / Firefox families.
- The launcher always uses a temporary profile; your main browser's
  cookies / history stay untouched.

### Appearance → Snippets

CRUD for the command snippet library (see [Snippets](Sessions-and-Transfer#snippets)).
Two-column layout - list on the left, editor on the right. Tags
input is comma-separated.

### Appearance → Workspaces

CRUD for workspace bundles (see [Workspaces](Sessions-and-Transfer#workspaces)). Save
the current tab set as a new workspace, overwrite an existing one,
or open / delete. The same actions are available in the status
bar's Workspaces popover for quicker access.

### Security → Vault

- **Auto-lock after idle (minutes)** - 0 = off (default). Mouse
  movement / key press / scroll resets the idle timer; on timeout
  the credential tree gets re-protected (vault re-locked) while
  open SSH sessions + port forwards keep running. After a lock the
  next VaultGate prompt asks for the master passphrase even when
  the auto-unlock sidecar is present - sidecar bypass is suppressed
  until you unlock explicitly, otherwise the lock would be
  invisible.

### Security → Backup & restore

The vault, the SQLite store, and all settings are bundled into a
single encrypted file sealed with your vault master passphrase
(Argon2id 64 MiB / XChaCha20-Poly1305). Backups land in
`<DataDir>/backups/`. The SQLite snapshot is taken via
`VACUUM INTO`, so it's consistent even mid-write.

- **Automatic daily backup** - when on, a background scheduler
  takes a backup at app start and then once every 24h. It needs
  the auto-unlock sidecar to recover the passphrase without
  prompting; if the vault is locked and no sidecar is set up, the
  run is silently skipped.
- **Keep last N** - auto-backups (`ssh-tool-auto-*`) and
  pre-restore safety snapshots (`pre-restore-*` directories,
  written before every restore) are pruned to the same N (default
  7). Manual backups (`ssh-tool-backup-*`) are never auto-deleted.
- **Create backup now** - manual snapshot button.
- **Restore** - decrypts the chosen backup, verifies its embedded
  SHA-256 checksums, snapshots the current store + vault to
  `backups/pre-restore-<ts>/` as a safety undo, then **stages**
  the new files in `<DataDir>/pending-restore/`. The actual swap
  runs at the next app start, before SQLite reopens the store -
  in-process Windows file handles otherwise reject the overwrite.
  Quit and reopen the app to complete the restore. The auto-unlock
  sidecar is invalidated by the swap.
- **Delete** - removes a backup file from the list.

The backups directory is intentionally next to the live data so
crash-recovery doesn't depend on external storage. For off-site
safety, copy the `.sshtool-backup` files elsewhere - they are fully
self-contained and verified by the passphrase + checksums on
restore.

### Security → Sync

Personal multi-machine sync. The whole profile travels: connections,
folders, credentials, the vault, custom icons, settings, snippets,
workspaces. Pick a **Transport** at the top of the section, set the
**sync passphrase** once (it applies to every backend), then use
**Status**, **Manual sync**, and **Automatic** below.

**Transports.** Five backends, all interchangeable - the snapshot and
the push/pull logic are identical, only where it lands differs:

- **WebDAV** - any server you control (Nextcloud, Apache mod_dav,
  `rclone serve webdav`, ...). URL, username, password. HTTPS required
  (plain http only for localhost).
- **SSH / SFTP** - a directory on any SSH server; auth reuses a vault
  credential or a key/password you type in.
- **Dropbox**, **OneDrive**, **Google Drive** - your own cloud
  account. See [Cloud sync](#cloud-sync) below.

**Encrypted before upload.** The snapshot is the same sealed envelope
backups use (argon2id + XChaCha20-Poly1305), locked with a **sync
passphrase** independent of the vault passphrase. The remote only ever
stores ciphertext plus a tiny meta file with a version counter - a
compromised host learns nothing.

**Sync passphrase - one place.** The passphrase seals the snapshot on
whichever backend is active, so it is a single field at the top of the
section, not per-backend. It lives in this machine's vault (sync needs
an unlocked vault). Use the same one on every machine. Changing an
existing passphrase asks for confirmation: it invalidates pulls of any
snapshot sealed with the old value until you push a fresh one over it.

**Manual sync.** **Push** sends this machine's profile to the server.
**Pull** replaces this machine's profile with the server's - applied
**live, with no restart**: the connections appear immediately and
open SSH sessions stay up. (If the machines use different *vault*
passphrases, the connections still apply live and only the secrets
ask for one restart - never a passphrase prompt.) A version counter
keeps it safe: Push is refused when the server has changes this
machine hasn't pulled; **Force push** overwrites it deliberately.

**Automatic** (opt-in):

- **Auto sync** pushes your changes ~90 seconds after you stop
  editing (and on quit), and checks the server for newer versions
  every N minutes (default 5). When another machine pushed a newer
  version, a status-bar pill and a toast offer a one-tap pull.
  Auto-push is skipped while the server is ahead - conflicts are
  yours to resolve.
- **Apply incoming changes automatically** pulls newer versions in
  the background instead of just notifying - but only when this
  machine has no unsaved changes *and* you aren't mid-edit (no text
  field focused, no dialog open). Otherwise it waits for an idle
  moment or leaves the notification, so a pull never rearranges the
  tree out from under you.

**New machine setup**: fill in the transport, hit Pull (applies live),
and if prompted, unlock once with the vault passphrase from the source
machine. Push and pull are recorded in the audit log.

<a id="cloud-sync"></a>

#### Cloud sync (Dropbox, OneDrive, Google Drive)

Sync to your own consumer cloud account instead of a server. Sign-in
is OAuth with PKCE and a loopback redirect: you click **Connect**, a
browser tab opens, you authorize, and a refresh token is stored in
this machine's vault. As with every backend the provider only ever
holds the sealed snapshot - it never sees your connections or secrets.

You supply your **own app credentials** (a one-time setup per
provider), so the sync runs entirely through your own cloud account -
there is no shared ssh-tool app and no shared rate limit. Each panel
shows the exact **redirect URI** to register, with a Copy button.

- **Dropbox.** In the [Dropbox App Console](https://www.dropbox.com/developers/apps),
  create an app with **Scoped access** and **App folder** access.
  Under Permissions enable `files.content.read` and
  `files.content.write` (then Submit). Under Settings - OAuth 2, keep
  **Allow public clients (PKCE)** on and add the redirect URI the
  panel shows. Paste the **App key**. The sync folder inside the app
  folder is configurable.
- **OneDrive.** In the Azure Portal (Entra ID) register an app,
  add a **Mobile and desktop applications** platform with the redirect
  URI the panel shows, and grant the `Files.ReadWrite.AppFolder` +
  `offline_access` delegated permissions. Paste the **Application
  (client) ID**. Pick an **account type** - personal (`/consumers`),
  work / school (`/organizations`), or either (`/common`) - to match
  your account and the app's "Supported account types". A business-only
  OneDrive works with the work / school option.
  > OneDrive is not yet verified against a live account. It shares the
  > tested Dropbox / Google sign-in and transport plumbing, but treat
  > it as beta.
- **Google Drive.** In the Google Cloud Console create an OAuth client
  of type **Desktop app**, and add the `drive.appdata` scope on the
  OAuth consent screen. Paste the **client ID** and **client secret**.
  Google requires a secret even for a Desktop app - it is not truly
  confidential for an installed app, but is kept in this machine's
  vault. Google accepts any loopback port, so no redirect URI needs
  registering.

Each backend tracks its own version counter, so switching backends
never triggers a false "this machine is ahead". To connect a fresh
machine to the same cloud account, register the same app credentials
there and Connect; the first Pull brings the profile down.

### Import / Export → ssh_config

See [Import / Export](#import-export).

### Import / Export → Devolutions RDM

See above.

### Import / Export → Import archive

See above.

### Import / Export → Export connections

See above.

### Diagnostics → Logs

In-app live tail of backend log output. Buffer keeps the last 2000
lines. See [Logs](#logs).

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
  start; Settings -> About shows its version.
- **File vault** (`vault.enc`) - encrypted credential secrets,
  per-connection passwords, client certificates.
- **Auto-unlock sidecar** (`vault.enc.local.key`) - optional, machine-
  bound (DPAPI on Windows, machine id on Linux); no OS keychain is used.
- **Rolling log file** - `%APPDATA%\ssh-tool\logs\app.log` (Windows)
  or the equivalent XDG dir on Linux. 5 MiB cap, three historical
  files kept (`.1`, `.2`, `.3`). Path shown in Settings → Logs.
