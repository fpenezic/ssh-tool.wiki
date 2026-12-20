# Sessions & file transfer

<a id="terminal-sessions"></a>
## Terminal sessions

### Connecting

- Double-click a connection in the tree, click **Connect**, or hit
  Enter while a connection is anchored.
- Multi-select + **Connect all** opens N tabs in parallel. Connections
  that share a jump host reuse ONE connection to that bastion (a channel
  per target through it), so a large batch behind a single bastion comes
  up fast without tripping its connection-rate limit. Connecting to more
  than five at once asks for confirmation first. If several targets have
  host keys you have not seen, the host-key prompt offers a single
  **Trust & remember all** for every unknown host in the batch.
- Each session lives in the **Terminal** view; the top nav grows a
  Terminal tab once at least one session exists.

### Quick connect

For a host you only need once. Open it from the tab bar's **+** menu
(**Quick connect...**), or type an address such as `root@203.0.113.10` or
`admin@host.example.com:2222` into Ctrl+K and pick **Quick connect to ...**.

- **Host** - `[user@]host[:port]`; an IPv6 address takes a port only in
  brackets (`ops@[2001:db8::1]:2200`).
- **Inherit from folder** (optional) - the connection behaves as if it sat
  in that folder: its jump host, credential, network profile and other
  inherited settings apply. Handy for a one-off box behind a customer's
  bastion.
- **Credential** (optional) - a vault credential. Without one, the agent
  and default keys are tried, then you are asked for a password.

Nothing is written to the profile and nothing syncs. The tab carries a
**quick** marker; reconnect and splitting work as usual, but quick tabs are
left out of reopen-last-session, workspaces and Ctrl+Shift+T. Right-click
the tab for **Save as connection...** to keep it: a saved connection with
the same host, port, user, folder and credential is created and opened in
the editor, and the live tab now belongs to it.

The last ten targets you typed are suggested in the Host field, on this
machine only (address, folder and credential choice - no passwords). The x
on a suggestion forgets it.

### Tabs

- Tab bar **wraps** to multiple rows when names spill past a single
  row; capped at 26vh tall with vertical scroll past that.
- Each tab has a max width of 220 px and uses text-overflow:
  ellipsis on long names.
- Active tab gets a 2 px blue underline so it's findable across
  rows.
- Right-click on a tab: **Duplicate tab**, **Detach to new window**,
  **Record session** (or **Stop recording**), **Add to broadcast**
  (or **Remove from broadcast** / **Add remaining panes to
  broadcast**), **Ungroup tabs** (when grouped), **Close tab**.
- With several tabs selected (Ctrl/Cmd+click, Shift+click), right-click
  one of them for actions on all of them, among them **Upload file to N
  tabs...**, **Download files from N tabs...** and **Reconnect N tabs**.
  Upload and download are the Fleet tools above, but over each tab's
  open session - no new login, so hosts behind a password prompt or 2FA
  work too. Reconnect follows the bulk-connect limits in Settings.

### Session recording

Record a session's terminal output to an **asciicast v2** `.cast`
file - the format asciinema and every web cast player understand.

- Start via tab right-click > **Record session**, or the quick
  palette command **Record / stop recording session** (acts on the
  active pane).
- A pulsing red dot appears on the tab while recording. In a split
  tab, recording is per pane - the dot's tooltip shows how many
  panes are recording.
- Stop via the same menu / palette entry, or just close the session
  - the file is finalised either way, never discarded.
- Files land in `<data dir>/recordings/` by default, named
  `<connection>-<timestamp>.cast`; change the folder under
  **Settings > Terminal: Session recording**. A toast shows the
  full path on every stop.
- Recording captures **output only**. Keystrokes are never written,
  so a password typed at a sudo prompt cannot end up in the file.
  Resizes are recorded so playback reflows like the live terminal.
- Works for SSH and local shell sessions alike; start/stop is noted
  in the audit log.

### Playing recordings

**Settings > Terminal: Session recording > Browse recordings...**, or
the palette command **Browse session recordings**, opens the
recordings browser: every `.cast` file in the recordings folder with
date, duration and size. **Play** opens the built-in player - a
read-only terminal that replays the recording with:

- play / pause and a seek scrubber,
- playback speed (0.5x / 1x / 2x / 4x),
- **Skip idle** (default on) - output gaps longer than 2 seconds
  are jumped over, so a half-hour session with long silences plays
  back in the time the output actually took,
- mid-recording resizes replayed exactly where they happened.

**Delete** removes the file from disk (refused while that recording
is still running). Files are plain asciicast v2, so
`asciinema play file.cast` or any web cast player works too.
- Connection's color tag paints a 2 px top border on the tab.

### Split panes

A tab is a binary tree of panes. Each pane shows one terminal **or**
the SFTP browser for the same session.

Pane toolbar (top of each pane):

- Pane title (host name) with a left-side color strip if a tag is set.
- Connection status dot.
- **Copy** menu: host, username, password (clears the clipboard after
  30 s) or the ssh command.
- **Snippets** and **SFTP** (the SFTP browser on the same session as a
  split-right pane, only on a terminal pane).
- **Tools** menu, each entry with its icon: Log tail, Packet capture,
  HTTP / SOAP request, TLS certificate, Port forwards. A green dot on
  Tools means a capture, tail or forward is running for that pane.
- **Broadcast toggle** - when active the icon is orange (see below).
- **Reconnect** - disconnect + open a fresh session.
- **Split right** / **Split down**.
- **Close pane** - splits collapse to the remaining child.

### Terminal output

- xterm.js, drawn by the canvas renderer by default; **GPU rendering (WebGL)** in Settings > Terminal switches new tabs to WebGL (off by default: it garbles text on some GPUs; canvas again if WebGL fails). On Android terminal tabs always use canvas; the setting still applies to recording playback there. The glyph cache is cleared on every resize so full-screen TUIs (htop, btop) that repaint the whole grid don't ghost old cells over new ones; **Ctrl+Shift+L** forces a redraw if it ever happens in-place.
- Scrollback persists across pane detach/redock and UI reloads - backend buffers PTY output, frontend replays on mount.
- Themes - built-in choices including One Dark Pro and several Catppuccin / Dracula / Solarized variants. Persisted as `terminal_theme`.
- Font size - Ctrl+wheel zooms, persists as `terminal_font_size`.
- Web links - URLs in output are click-to-open in the system browser.

### Copy / paste

The app has three copy/paste models, picked by your platform on
first launch and saved as `terminal_copy_paste_mode`:

- **Windows** - Ctrl+Shift+C copies, Ctrl+Shift+V pastes. Right-click
  is smart toggle: copy if there's a selection, otherwise paste.
  Ctrl+C always sends SIGINT.
- **Linux** - auto-copy on selection, middle-click pastes.
- **Mac** - Cmd+C / Cmd+V.

### Paste guard

Pasting **multi-line** clipboard content opens a confirmation modal
showing line count, byte count, and a warning if shell metacharacters
are present. Per-session opt-out checkbox on the modal. The guard
intercepts at the host div in the capture phase so it fires before
xterm's textarea consumes the paste.

### Progress and notifications from programs

A program that reports progress the way Windows Terminal and ConEmu read it (OSC 9;4: Claude Code while it works, winget, some build tools) shows it on its tab: a spinning ring while it is busy, a filling ring for a percentage, yellow when paused and red on an error. When the run ends in a tab you are not looking at, the tab keeps a blue dot (red after an error) until you open it.

Claude Code sends that progress only to a few terminals (ConEmu, Ghostty, iTerm2). Everywhere else it marks the terminal title instead: a turning `◐` / `◑` while it works, `✳` while it rests or waits for you. The tab reads that mark too, so Claude Code shows the same spinner and "finished" dot in a local shell, WSL or over SSH, without any setup.

A program that asks for a notification (OSC 9 text as in iTerm2, or OSC 777 `notify;title;body` as in urxvt and Ghostty) gets an OS notification while the app is in the background, when **Programs in the terminal** is on in Settings -> Notifications, at most one every few seconds per terminal. The other ConEmu OSC 9 commands are ignored.

Claude Code sends one when it has been waiting for your input for a minute ("Claude is waiting for your input"); turn it off with `/config` in Claude Code, or here with that switch.

### Search

Ctrl+F (or click the search icon) opens an in-pane search bar over
the terminal. Enter / Shift+Enter for next/previous match, Esc closes.
F3 jumps to next match.

### Host key verification

First connect to an unknown host shows a **host key modal** with
fingerprint, key type, and three actions:

- **Trust once** - accept this session only.
- **Trust and remember** - store the fingerprint in the
  `known_hosts` table (TOFU).
- **Reject** - abort connect.

Subsequent connects compare; a changed key shows a sterner modal
with the old and new fingerprints side by side.

Multiple host-key prompts queue (e.g. parallel "Connect all"); the
modal shows "N more queued" so you know what's coming. When several
queued hosts are unknown, a **Trust & remember all** button accepts
every queued unknown host at once. A changed key is never part of that -
it always requires an individual decision.

### Interactive username and password / 2FA prompts

ssh-tool does not force every connection to have a stored username and credential up front:

- **No username?** If a connection (its target host) has no username configured, ssh-tool asks for one when you connect instead of failing. Useful when one key logs into several accounts on a server - leave the username blank and pick it each time. When a reconnect behind the prompt is cancelled, or the prompt times out, it closes by itself rather than waiting for an answer.
- **Password or 2FA at the server's request.** If your stored key is rejected, or the server requires a typed password and/or a verification code (keyboard-interactive / PAM 2FA - e.g. a server offering `publickey,password,keyboard-interactive`), a prompt appears and your answers are passed straight through. Your configured auth (key, saved password, opkssh) is always tried first; the prompt only shows when that is not enough or the server insists.

A connection with no credential at all is fully promptable - you are asked for the username, then for whatever the server challenges you with. These prompts apply to the connection's **target host**; jump hosts in a chain still use their configured credentials. Like the host-key modal, the prompt flashes the taskbar and raises an OS notification when ssh-tool is in the background.

- **Save the password you typed.** When the target host asks for a password and has none stored (a saved connection without its own password, or an inventory host without a saved one), the prompt offers **Save password for <name>** (off by default). It is kept in the vault only after the login works, so a typo is never saved, and the next connect logs in without asking. A saved connection keeps it as its own password, as if set in the connection's settings, without creating a credential; an inventory host keeps it with what is remembered for it (its detail pane shows it, and **Forget** removes it), and loses it when the provider no longer lists the host. A verification code or anything other than a lone password question is never offered, and with the vault locked the option is greyed out.

### Auto-close on clean exit

If a remote shell exits cleanly (`Ctrl+D`, `exit`, `logout`), the tab closes after a 250 ms delay so the user sees the disconnect message briefly. A shell that ran for at least 10 seconds counts as clean whatever its exit status (`logout` hands back the status of the last command); a shorter one counts only with status 0 or a Ctrl+C / termination signal, so a forced command or a broken profile that fails at once leaves its error readable. A dropped connection always stays open with its reason. Toggle via Settings > Terminal: "Auto-close tab on clean exit".

### Auto-reconnect

Connections with auto-reconnect on retry with exponential backoff when the connection is lost or the shell is killed (a reboot, a kill). A shell you leave yourself (`exit`, `Ctrl+D`), a persistent session opened somewhere else, or a refused Become password is not retried. The pane shows "reconnecting..." with the attempt number. Cancel via the Reconnect button on the pane toolbar or by closing the tab. Cancel ends the attempt at once, also one stuck on a server that accepted the login but never opened the shell.

<a id="persistent-sessions"></a>
### Sessions and launchers under a connection

A connection can have rows of its own under it in the tree, each with a name you choose. A row is one of two things:

- a **persistent session**: a shell that keeps running on the server when the connection drops, the laptop sleeps or the app closes, and that you open again later where you left it (a build, a log tail, a long-running tool). It runs inside tmux on the server, so tmux must be installed there.
- a **launcher** (the box unticked): an ordinary shell opened with the row's own user, directory and command. Every double-click opens a new tab. For example `nginx logs` starting in `/var/log/nginx` next to `app logs` starting in the application's directory, or two rows on one host that switch to two different users to keep two accounts of a tool apart.

**New session...** in the connection's right-click menu adds a row (a launcher named `session`) and selects it. Clicking a row shows its own editor on the right, like a connection's, with **Save**, **Open** and **...** (End session, Remove from tree) in its header; the connection's name above the fields goes back to the connection's settings. Double-click or Enter opens the row. The editor has:

- **Name** - for a persistent session letters, digits, `-` and `_` (up to 40); for a launcher any label up to 60 characters.
- **Keep running on the server (tmux)** - off by default.
- **Icon** - a built-in icon and colour for the row, or an uploaded image, as connections have. The row then shows it in front of the name, with a small mark after the name for its type (a terminal for a persistent session, a play sign for a launcher). Blank keeps the type icon in front.
- **Switch user** - **Become user**, **Method** and **Become password** for this row. Blank means the connection's setting; Method **Off** stays your login user even when the connection switches. See [Become user](#become-user).
- **Start directory** - where the shell starts; blank is the home directory, `~` is the home of the user the row runs as. A directory that does not exist is reported at the top of the tab (after the notice that tmux is missing, on a host without it) and the shell starts in the home directory.
- **Command** - run when the row opens, in place of the connection's initial command; blank keeps the connection's. One command per line.

On a persistent session the start directory and command apply when the session starts, not when you attach to one that is already running. A launcher has no status dot and no **End session**: closing its tab ends its shell. The tab of any row is titled `<connection> - <row>`. Rows travel with profile sync and are never published to a catalog.

Persistent sessions in detail:

- **Open** with a double-click or Enter. If this window already shows it, its tab comes to the front. After the row's tmux box or its Become user was changed, a new tab opens with the new settings and the older one keeps running as it was (a change of only the method or password reaches the same session, so its tab still comes to the front). The tab is titled `<connection> - <session>`.
- **The dot** on the row says where it stands: green, open in this app; hollow yellow, open somewhere else (opening it here takes it over, the other place shows "detached"); grey, running on the server with nobody attached (the tooltip says when it was last active); hollow grey, not running (opening it starts it again). No dot: nothing is connected to that host, so the app does not know.
- **Closing the tab** only detaches: the session keeps running (on a host without tmux the row opens a plain shell, and closing that tab ends it). **End session** in the row's menu stops it and everything in it. **Remove from tree** drops the row and leaves the session alone. **Rename** renames it on the server too (if the server refuses, for example because a session there already has the new name, the row keeps its name).
- **Sessions on the server without a row** (started from another machine, or a row removed earlier) show dimmed as *on server* under a connection that lists sessions; right-click to **Add to tree** or **End session**.
- **Synced.** The rows travel with profile sync, so every machine reaches the same sessions. They are never published to a catalog: a session belongs to one login on the server.
- **Reconnect, workspaces and restarts** go back into the same session. The initial command runs only when a session starts, never when you attach to one that is already running.
- **It feels like a normal terminal.** The sessions use a tmux of their own (`tmux -L ssh-tool`, so your own tmux and its settings are untouched) with no status line, no mouse capture and no alternate screen: the wheel, selection and the terminal's scrollback work as usual. One difference: when a program prints a large burst at once, tmux draws only the final screen, so those lines are in the session's own history (`tmux -L ssh-tool attach`, then copy mode) but not in the tab's scrollback.
- On a host without tmux the row opens a plain shell and says so in the first line. That shell is not persistent: it ends with the connection, and a reconnect opens a new one.
- With [Become user](#become-user) set, the session runs as that user. Changing the Become user later keeps the rows, but they now reach that user's sessions: a row whose session ran under the previous user shows as not running and opening it starts a new one, while the old session keeps running under the previous user. With Method **su** the state always shows as unknown (the app lists another user's sessions only through `sudo -n`). A tab already open stays attached to the old session until you close it, or until it reconnects after a drop: the reconnect uses the new settings and attaches as the new user.

**On dynamic inventory hosts.** A host from a dynamic folder (Proxmox, Hetzner, Ansible, ...) takes rows the same way: **New session...** in its right-click menu, the same editor, the same dot, **Open** and **End session**. They connect the way the host itself does (the folder's credential, jump host or bastion and network, and what is remembered for the host). The rows are kept per host by the provider's own id, so a refresh keeps them and every machine sharing the profile sees them; a host the provider no longer lists loses them, as it loses its remembered settings. A host that is only hidden (a filter, a stopped VM with **Hide stopped**) keeps them. **Pin as connection** copies the rows to the new connection; a session already running on the server stays under the host, since the tmux name is built from its owner.

<a id="become-user"></a>
### Become user

Set **Become user** in a connection's or folder's **Terminal** tab to work as another user right after login, for example a service account you reach with `sudo -iu app`. The app starts `sudo -iu <user>` (or `su - <user>` with Method **su**) instead of your login shell and answers the password prompt from the vault:

- **sudo** asks for your own password: by default the connection's password is used, or pick a credential under **Become password**.
- **su** asks for the target user's password: pick a credential holding it, or leave **Ask me** and type it in the terminal.
- With no password known, the prompt is yours to answer; whether a wrong one is asked again is up to sudo or su. A saved password that sudo or su refuses is not tried again: the switch is cancelled and the tab says why.
- **End session** and **Rename** of a persistent session run the same switch out of sight: when sudo or su asks for a password and none is known, they stop at once and say that one must be chosen under **Become password** (a switch that asks for none just works).
- The initial command runs only after the switch, as the new user.
- `exit` in the target user's shell closes the tab (there is no shell of your own behind it).
- Works with or without [persistent sessions](#persistent-sessions), and a [row under a connection](#persistent-sessions) can set its own. Published to a catalog under **Become user** in the publish dialog. A shared item (Vaultwarden / Bitwarden) goes as a placeholder each colleague fills; a password from your own vault is never sent, so colleagues set their own **Become password** under My settings.
- **Password** offers **(inherit)**, the connection's own password (**Ask me** for su), or a credential. Choosing the connection's own password on a connection stops a credential a folder names.

### Counter

The top-nav Terminal tab carries a count of **live** sessions
(connected / connecting / reconnecting). Disconnected tabs that
remain open don't increment the count.

<a id="sftp-file-browser"></a>
## SFTP file browser

Open the SFTP browser via the pane toolbar's folder icon - it splits
the pane to the right and reuses the same SSH session (no extra
auth).

### Listing

- Sortable columns: Name, Size, Modified time. Owner and Mode are
  shown too.
- Owner reads as `user:group`. SFTP itself only carries numeric ids,
  so the names are resolved from the host's `/etc/passwd` and
  `/etc/group` (read once per session). Accounts that live only in
  LDAP/SSSD are not in those files and stay numeric.
- Click a file / folder to select it; Ctrl/Cmd-click toggles into a
  multi-selection.
- Double-click a directory enters it.
- Breadcrumbs at the top - click any segment to jump.
- ↑ button = go to parent directory.
- Refresh button (↻) re-lists the current directory.

### Path bar

The breadcrumbs double as an editable field. Click the pencil (or the
empty strip beside the crumbs), paste a path, press Enter. Escape puts
the breadcrumbs back.

Absolute paths, paths relative to your login directory, `~` and `~/sub`
all work.

### Quick view and editing

Press Enter, double-click a file, or use the **View** button to open a
preview with syntax highlighting (YAML, INI/conf, JSON, shell, Python,
Dockerfile, and log output). Binary files are detected and refused
rather than rendered as garbage; files over 256 KB open truncated,
with a banner saying so.

The preview **docks inside the SFTP pane**, under the listing, rather
than covering the window. Since the browser opens as a split beside
the terminal, this is what lets you read a README or a config while
you type in the shell next to it. Drag the divider between the listing
and the preview to resize; double-click it to reset to half. Escape
does not close a docked preview - it only leaves edit mode - so the
file stays put while you work beside it.

- **Expand** moves the file to a full-window view for when the split
  is too short. **Dock** in that window puts it back.

- **{ } Format** appears for a JSON document and pretty-prints it. It
  is a view toggle - it never rewrites the file.
- **Wrap** toggles line wrapping, **Copy** copies what is on screen.
- A **CRLF** badge marks a file with Windows line endings. **MIXED**
  (yellow) means the file has both, and the offending lines are marked
  in the gutter - that is usually a defect worth fixing.
- **Edit** switches to an editable buffer. Ctrl+S saves, Escape leaves
  edit mode, and closing with unsaved changes asks first.

Saving preserves the file's permission bits and its original line
endings. If the file changed on the server since you opened it, the
save is refused rather than overwriting someone else's work - reopen
it and redo the change. Truncated files cannot be edited at all, since
saving would drop everything past the first 256 KB.

The write is not atomic: an interrupted save leaves a truncated file,
the same as any editor writing in place over SFTP. For anything
critical, keep a copy.

### Follow the shell

The **⇄** button makes the browser follow the directory your shell is
in. It is off by default and set per pane.

This relies on the shell announcing its directory with OSC 7. Many
distributions ship it only for their own terminal, so it usually needs
enabling. Add to `~/.bashrc` on the server:

```bash
PROMPT_COMMAND='printf "\033]7;file://%s%s\033\\" "$HOSTNAME" "$PWD"'
```

zsh:

```zsh
precmd() { printf "\033]7;file://%s%s\033\\" "$HOST" "$PWD"; }
```

Until the shell reports something, the button stays disabled.

The other direction is deliberately manual: **cd here** types
`cd '<current directory>'` into the terminal and moves focus there,
but does not press Enter - you confirm it. It clears the input line
first, so clicking it twice does not concatenate two commands.

### Toolbar actions

- **Upload file** - native file dialog -> file uploads under current
  cwd with the original filename.
- **Upload folder** - native directory dialog -> recursive upload
  with progress tracking per file + aggregate.
- **Download** - single-file download via native save dialog;
  directories use a directory picker and mirror the tree under
  `<chosen>/<folder name>/`.
- **mkdir** - prompt for name, creates under cwd.
- **Rename** - inline rename.
- **Delete** - confirm dialog before unlink.

### Native drag-and-drop upload

Drop files and folders from your OS file manager directly onto the
SFTP pane. A dashed overlay with "Drop to upload to /current/path"
confirms the target while dragging. Each item becomes its own
transfer in the queue. Folders upload recursively.

Multi-pane SFTP works - each pane filters drops by its own session
id so the right pane gets the upload.

### Transfer queue

Bottom panel shows active and recent transfers with direction (↑/↓),
filename, progress bar, and bytes/files-done counters. Cancel button
on each row.

On Windows the taskbar button fills behind the app icon while
transfers run, the way a browser shows a download - so you can watch a
big upload finish without keeping the window in front. It shows all
running transfers combined, turns red for a few seconds if one fails,
and clears when the last one is done. Downloads an LLM starts (see
Share with an LLM below) fill the same bar.

<a id="vnc-console"></a>
## VNC console

Open a remote desktop or VM console as a tab, rendered in-app by noVNC.
No external client, no X server, nothing to install. A VNC tab lives in
the same tab bar as terminals but is locked to one full pane - it never
splits or swaps to SFTP, because a desktop wants the whole tab.

Toolbar: **Fit / 1:1** scaling, **Ctrl+Alt+Del**, **Paste** (sends your
local clipboard to the remote), and **Reconnect**.

### Proxmox VM / LXC console

On a Proxmox dynamic-inventory entry (a VM or container), the detail pane shows **Open console**. It reuses the dynamic folder's API token - the app calls Proxmox's `vncproxy` + `vncwebsocket` for you and honours the folder's `insecure_skip_verify` for self-signed clusters. Works for QEMU VMs and LXC containers.

The console takes the same route as the folder's inventory refresh: the network profile set for the provider API, else the folder's own **Network** setting; **Direct** goes out directly. Opening a console may start that tunnel, and the tunnel stays up while the console is open.

### Generic VNC (your own hosts)

Any saved connection can open a VNC console. In the connection editor,
the **VNC** tab has the on/off switch and:

- **RFB port** - default 5900 (inheritable from the folder).
- **Reach the port** - *Direct* dials `host:port`; *Through SSH* dials
  `127.0.0.1:port` on the remote's loopback through the connection's
  SSH session (for a localhost-bound x11vnc / TigerVNC / macOS Screen
  Sharing). Tunnelling reuses the connection's SSH credentials and jump
  chain.
- **VNC password** - optional, stored in the vault. If empty and the
  server demands auth, noVNC prompts in the panel. Tunnelled
  localhost-bound servers often have no password.

Open it from the editor's **VNC** button or the connection's
right-click menu. To open it on a double-click instead of a terminal
(a host you only reach over VNC), set **Double-click opens** to **VNC
console** in the General tab.

### How it works

Pixels flow over a loopback websocket bridge inside the app: noVNC
connects to `127.0.0.1` with a single-use token (no secrets in the
URL), and the app relays RFB to Proxmox or the tunnelled/direct VNC
port. The webview never needs custom headers or TLS-skip. Detaching a
console tab to its own window and redocking works like any other tab.

<a id="kafka"></a>
## Kafka

Browse and work with a Kafka cluster from the connection that reaches it.
Kafka is a service on a connection, like the VNC console: you switch it on
in the connection (or once on a folder of a cluster's hosts) and the
connection opens a **Kafka tab** next to its terminals. No separate tool, no
local port per broker, no `/etc/hosts` entries and no sshuttle.

### Turning it on

In the connection editor (or a folder's), the **Services** tab, below the
database:

- **Bootstrap servers** - the seed brokers, comma separated; a missing port
  means 9092. Write them as they are seen from where the brokers are
  dialed: from the SSH host when Kafka runs on it or behind it (often
  `127.0.0.1:9092` on a broker host).
- **Reach the brokers** - *Through SSH* (the default): one SSH session to
  this host carries every broker connection, and the broker names the
  cluster advertises are resolved on that host, so a cluster that only
  exists on the far side works as is. *Direct / from the jump host*: the
  brokers are dialed from the connection's last jump host, or from this
  machine over its network profile - the host itself is not SSHed.
- **Writes** - *Read-only* refuses every write (produce, topic and group
  changes) in the app's backend, not only in the UI. Meant for production.
- **TLS** (end to end, inside the tunnel), with an optional *skip
  certificate check* for test clusters, and **SASL** (PLAIN, SCRAM-SHA-256,
  SCRAM-SHA-512) with a **SASL credential** - a password credential whose
  default username and password are the login, so vault, KeePass,
  Bitwarden and Infisical credentials all work. **+ New login...** in the
  list creates one on the spot (saved in the vault).

To have double-click / Enter open the Kafka tab instead of a terminal (a
connection that exists for its cluster), set **Double-click opens** to
**Kafka** on the General tab.

Every setting inherits through folders like the SSH ones; **Resolved & inherited** on the Advanced tab shows what applies.

### Opening it

**Open** next to Connect in the connection header (Kafka when the host has
no database, else under its arrow), **Open Kafka** in the
connection's right-click menu, on a terminal tab's right-click menu (for a
host with Kafka on), or the default action as above. A second open of the
same connection brings its tab forward. The SSH session opens with the
first request, with the usual host-key and password prompts; the tab says
where it is waiting. If the session drops, the next request reconnects it.

The Kafka tab is a normal tab: it detaches to its own window and back,
splits (a split opens a terminal on the same host - watch a topic, tail the
broker log), comes back with *Reopen last session* and with workspaces, and
can be shared with an LLM.

### Topics

The left column lists the topics with their partitions and retained message
count, flags under-replicated and offline partitions, and filters as you
type (internal topics on request). **+** creates a topic (partitions,
replication factor, config overrides).

Clicking a topic opens it in a tab above the view, or switches to its tab if
it is open already; **Groups** and **Brokers** are pinned at the start of the
row. A topic tab stays alive while another is in front - its consumer keeps
reading and its filters, selected record and subtab are where you left
them - until you close it (the x, or middle-click), which ends the consumer
and frees its buffer. To read one topic twice - say a key filter for one
value in one tab and for another in the next - middle-click the topic in
the list or use **+ Tab** in the topic's header: the second tab is named
`topic (2)` and has its own consumer, filters and buffer share.
Splitting or moving the Kafka tab, detaching it to
another window or reloading the window keeps the topic tabs and their
consumers too. A green dot with a count marks a topic that is being
listened to, in the list, on its tab and, as a number, on the connection's
tab at the top (the tooltip lists the topics); it turns red when a consumer
fails. Reopen last session and workspaces bring the topic tabs back open,
without starting their consumers. A topic opens on its own subtabs:

- **Messages** - the consumer, below.
- **Produce** - key, value and headers as text or base64, null key / value
  (a tombstone), a partition or the key-hash default, JSON formatting.
- **Partitions** - leader, replicas, ISR and offsets per partition.
- **Config** - the overrides set on the topic (or every value with the
  broker defaults), edited as `key=value` lines.
- **Metrics** - messages, rate, throughput, average stored size and size on
  disk (leaders and all replicas), sampled every 15 s while open.
- **Actions** - add partitions, change the replication factor (partitions
  reassigned round robin, the brokers copy in the background), truncate
  (delete every record, keep the topic) and delete. Delete and truncate ask
  first; on a connection marked *sensitive* you type the topic name.

### Consuming

Pick where to start - the last N records of every partition, the last N records of the topic, the beginning, new records only, an offset, or a time - a partition or all, an optional record limit, and whether to **stop at end** (the end offsets as they were when you started). The consumer never joins a consumer group and never commits an offset: reading a topic here cannot move anyone's real consumers.

**Last N in topic** is the newest N records across all partitions by record time (or of the one partition picked), listed oldest first: it reads the last N offsets of every partition read, picks the newest N records among them and shows them once every partition is read, or once 5 seconds pass with nothing more from the partitions still being read (the consumer's status line says "picking the newest of ... read" until then; a partition that slow is left out of the pick, and with stop at end the read ends there; without it, the records that partition sends later come after the pick in arrival order, older ones too, like new records). The pick is held within the buffer's bounds (with large records, fewer than N fit). Records produced while it is made are not held: each partition pauses at the end it had at start, and the read goes on from there once the pick shows, so they come after it, in order, followed by new records as they come; with stop at end the read ends with the pick. A record limit keeps the newest of the pick and, as in every mode, stops the read once reached, stop at end or not. A Keep only filter picks among the matches in what was read. Two limits come with reading only that window. On a compacted topic, or one written in transactions, the last N offsets of a partition hold fewer than N records (removed records and commit markers take offsets too), so the pick can be shorter than N, as with Last N per partition. When producers set their own record timestamps and those run out of order within a partition, a newer record at an older offset outside the window is not seen: the pick is the newest by timestamp among the last N offsets of each partition.

Records arrive in a list (partition, offset, time, key, value); a record
opens below with its value pretty-printed when it is JSON, a hex dump when
it is binary, its key and headers. The filter matches key, value and
headers as you type; **export** saves the shown records as NDJSON. The app
keeps the newest records of a consumer and says how many older ones it
dropped: up to 10,000, within a memory budget of 256 MiB per Kafka tab that
its consumers share equally - running ones and finished ones that still
hold records (Clear or closing the topic tab gives the share back), so
listening to more topics keeps fewer records of each.

**Keep only** (key contains / value contains / header name / value contains) is a match
done before storing: a record is kept only if it contains every filled text,
ignoring case, anywhere in the full key, value or a header name or value.
The rest are counted but not stored, so the status line reads "3 matched of
48k read", and a limit counts matches (a limit of 1 stops at the first
hit; in Last N in topic it keeps the newest match of the pick). It applies when Consume starts; the filter above the list still
searches what is already buffered. Texts are plain substrings, no regex. A
binary payload matches on the text inside it (strings in Protobuf or Avro)
and on the base64 the list shows for it.

### Consumer groups and brokers

**Groups** lists the consumer groups with state, members and total lag. A
group shows its members and the committed offset, end offset and lag per
partition; with the group stopped you can **reset its offsets** on a topic
(to the beginning, the end, back N records, an offset or a time) or delete
it. **Brokers** shows the cluster id, the controller and every broker's
advertised address.

### LLM access (MCP)

Share a Kafka tab from its robot button like any session, or let the LLM
open one with `open_kafka` (you approve). It can then list and describe
topics and groups and read records - capped in count and bytes, never
committing - and, with read-run, produce records you approve one by one.
Topic and group administration is not available to it. See
[Share a session with an LLM](Networking-and-Tunnels#llm-mcp) for the bridge itself.

<a id="databases"></a>
## Databases

Browse and query a PostgreSQL, MySQL / MariaDB, Oracle, SQL Server, IBM Db2
or ClickHouse database, an OpenSearch / Elasticsearch cluster or a Redis
server from the connection
that reaches it. Like Kafka, the database is a service on a
connection: switch it on in the connection (or once on a folder of
database hosts) and the connection opens a **Database tab** next to its
terminals. Through SSH (the default), every database connection rides the
connection's SSH session, so a server that only listens on the host's
`127.0.0.1` works with no port forward.

### Turning it on

In the connection editor (or a folder's), the **Services** tab, which holds
the database and Kafka:

- **Engine** - PostgreSQL, MySQL / MariaDB, Oracle (see [Oracle](#oracle)),
  SQL Server (see [SQL Server](#mssql)), IBM Db2 (see [Db2](#db2)),
  ClickHouse (over its HTTP
  interface, see [ClickHouse](#clickhouse) below), OpenSearch /
  Elasticsearch (see [OpenSearch / Elasticsearch](#opensearch)) or Redis /
  Valkey (see [Redis](#redis)).
- **Address** - host and port as seen from where the database is dialed:
  from the SSH host when it runs there or behind it. Empty means
  `127.0.0.1` and the engine's port (5432 / 3306 / 1521 / 1433 / 50000 /
  8123 / 9200 / 6379; ClickHouse with TLS on takes 8443).
- **Database** - the one the tab opens first; empty takes the server's
  default for the login. On Oracle the field is **Service**: the service
  name to log in to. On Db2 it is the database to connect to, and it is
  required.
- **Login** - a password credential whose default username and password are
  the database login, so vault, KeePass, Bitwarden and Infisical
  credentials all work. A credential without a password works for trust
  authentication. **+ New login...** in the list asks for a username and
  password and saves them as a vault credential on the spot. With no login
  set (*None (ask)*), opening the database asks for one: saved as a
  credential, or used for that tab only. **Credentials -> Used by** lists it
  as *Database login*.
- **Reach the database** - *Through SSH* (the default): one SSH session to
  this host carries every connection, and the address resolves there.
  *Direct / from the jump host*: dialed from the connection's last jump
  host, or from this machine over its network profile.
- **Writes** - *Read-only*: every statement runs in a READ ONLY transaction
  that is rolled back, and only `SELECT`, `WITH`, `SHOW`, `EXPLAIN`,
  `VALUES`, `TABLE` and `DESCRIBE` are sent at all (on MySQL a DDL statement
  would otherwise commit on its own and escape the transaction;
  `SELECT ... INTO OUTFILE` is refused too). It is a strong guard, but the
  real guarantee is a login with read-only grants - use one for production.
  `EXPLAIN ANALYZE` (also spelled `ANALYSE`, or with the option quoted) runs the statement, so it counts as a write.
  Oracle, SQL Server and Db2 differ, see their sections.
- **TLS** - *Require* (encrypted, certificate not checked) or *Verify
  certificate* (it must match the address's host name), end to end inside
  the tunnel.

To have double-click / Enter open the Database tab instead of a terminal,
set **Double-click opens** to **Database** on the General tab (with
databases listed, the first of them opens). Every setting above inherits
through folders: N servers with the same DBA login set it once on their
folder.

### In the tree

Each database shows as a row under its connection - the connection's own
and any listed below - so the database browser is at hand next to the
terminal: double-click (or Enter) on the connection still opens the
terminal, on the database row it opens the Database tab. **Name** in the
Database settings names the row and the tab (default: the database name),
and **Show in tree** takes a row out. The badge with the database icon on
the connection row folds the rows away and back, like pinned bookmarks. With more than one, one is the
**default** - the connection's own unless you pick another (right-click ->
**Set as default**, or **Default** in the settings): it is listed first and
is what **Double-click opens -> Database** opens.

### Several databases on one host

One Database tab already shows every database of its server, and each query tab picks the one it runs on. When a host needs more than one login or server - *prod* and *stage* with different users, read-only for one of them, or PostgreSQL and MySQL side by side - list them under **Databases on this host** in the connection's Services tab: a name, and only what differs (database, login, writes, engine, address); empty fields take the values above. Each is a row under the connection in the tree (unless its **Show in tree** is off), opens its own tab (`host / stage`) on double-click or Enter, and is in the right-click menu as **Open database stage**.

A folder can hold the list too (**Databases on every host in this folder** in the folder's Database settings, shown with the folder's own Database switch off as well): a replicated cluster lists *prod* and *stage* once, and every connection under the folder that has the Database on shows them, before the ones it lists itself. Empty fields take each connection's own values, so one entry works on every node. On a connection, an inherited database is shown with the folder it comes from; it is edited in that folder, but the connection can give it its own login, hide it (**Show in tree** off, or **Remove** on its tree row, which hides it on that connection only) or make it the default.

### Opening it

**Open** next to Connect in the connection header (the default database; its arrow lists every database and Kafka), **Open database** in the connection's right-click menu, on a terminal tab's right-click menu, or the default action as above. A second open of the same connection brings its tab forward. The SSH session opens with the first request, with the usual host-key and password prompts.

While the tab is open the app checks the server every 20 seconds: a trivial `SELECT 1` (`FROM DUAL` on Oracle, `FROM SYSIBM.SYSDUMMY1` on Db2) on the SQL engines, on ClickHouse, OpenSearch and Redis the same version and current-user request the tab starts with (`SELECT version(), currentUser()...`, `GET /` with the security plugin's authenticate call, `INFO server` and `ACL WHOAMI`). The tab's dot and the database's row in the tree are green only while the server answers, red once it does not (a stopped server, a failover, a dropped VPN behind a live SSH session; the tab's tooltip says why), and plain while it connects or after the tab is closed. When the server answers again they turn green by themselves, and a list that failed to load in the meantime is read again once; if that fails too, **Try again** or the reload button at the top of the list reads it. The check keeps the SSH session in use while the tab is open; it runs on the tab's tree and table connection, not in a query tab's own session, so a server's idle timeout can still end a query tab's session (its settings and temporary tables go with it). Whether the next run recovers on its own depends on the engine; if a run fails after a long pause, close the query tab and open a new one.

The Database tab is a normal tab: it detaches to its own window and back,
splits (a split opens a terminal on the same host), comes back with *Reopen
last session* and with workspaces - with its query tabs and their SQL;
nothing is run again - and can be shared with an LLM.

### The tree

The left column lists the databases (system ones behind the **system**
box) with their size. Expanding one lists its tables and views - grouped by
schema on PostgreSQL - with an estimated row count; the filter box narrows
them. A click on a table opens it in a tab; the icon next to a database
opens a new query tab on it.

### Queries

A query tab has an SQL editor with highlighting for the engine and
completion of the table names listed so far.

- **Ctrl+Enter** (or **Run**) runs the statement under the cursor - or the selection - and **Ctrl+Shift+Enter** (**Run all**) the whole script, statement by statement, stopping at the first error. Semicolons inside strings, comments and PostgreSQL `$$` bodies do not split.
- **Limit** caps the rows a statement brings back (500 by default, up to 100 000); a read cut at the limit is stopped on the server, so a `SELECT` without `LIMIT` on a huge table is not read to the end. Two exceptions: inside a PostgreSQL transaction you opened (stopping the statement would abort the transaction), and a statement that changes data while returning rows (`DELETE ... RETURNING`) - those are read to the end and only the limit is shown.
- **Stop** cancels the running statement on the server.
- Each query tab has its own server session: `SET`, temporary tables and an open transaction carry from one run to the next. On PostgreSQL the tab shows **in transaction** with **Commit** and **Roll back** while one is open, and closing the tab asks first (closing rolls it back).
- With several statements, each result is a chip above the grid. Result sets show in a grid that stays fast with many rows. Click a cell; **Shift**+click, **Shift**+arrows or a drag select a block of cells, a click on `#` selects the row (**Shift** for several) and **Ctrl+A** everything. **Ctrl+C** copies one cell's value, or a block as a table: pasted into Excel it fills the cells, into Teams or Outlook it is a table (no header row; **Copy with headers** in the right-click menu adds it). Double-click (or Enter, or **Open value** in the menu) opens the full value below - JSON pretty-printed. The right-click menu also has **Copy as Markdown** and, on SQL engines, **Copy as WHERE** (the condition that picks the selected values: `col = v`, `col IN (...)` for one column, each row's cells ANDed for more). A click on a column header sorts the rows (again for descending, a third time back to the server's order): numbers as numbers, `NULL` last; in a SQL table's Data view the header sorts the whole table on the server instead (see Tables). **Ctrl+F** (or the magnifier under the grid) keeps only the rows with the text in any column and marks the cells; **Esc** closes it. It works on the rows already fetched - on a table's Data view that is the page shown - and `#` keeps each row's number from the server. **CSV** and **JSON** save the rows as shown, including edited cell values. In JSON a result with two columns of one name (a join's two `id`s) keeps both: the repeat is named `id (2)`, or the next free number when a column already has that name.
- On a connection marked *sensitive*, statements that change data are listed for confirmation before they run.

Values are shown the way `psql`, the `mysql` client and `clickhouse-client`
print them: numbers keep their precision, `NULL` is marked, binary columns
show as hex.

<a id="clickhouse"></a>
### ClickHouse

ClickHouse is reached over its HTTP interface (port 8123, 8443 with TLS),
through the SSH session like the others. What differs:

- **No transactions.** Commit and Roll back never show. Read-only rests on
  the statement check (`SELECT`, `WITH`, `SHOW`, `EXPLAIN`, `DESCRIBE`,
  `EXISTS`) and on the server: every statement of a read-only tab runs with
  `readonly = 2`, which ClickHouse itself enforces - a query cannot lift it
  with its own `SETTINGS`. A login whose profile is already read-only is
  left as it is.
- **Sessions.** Each query tab is a ClickHouse session: `SET` and `USE`
  carry from one run to the next. The server ends a session idle for an
  hour (its `max_session_timeout`); the next run starts a fresh one with
  the defaults.
- **Stop** closes the request and sends `KILL QUERY`. A login without the
  right to kill queries only gets the close: a query that has not started
  returning rows (a long aggregation) then runs on until it finishes, and
  the tab waits for it.
- **Results.** Arrays, maps and tuples show as ClickHouse prints them
  (`['a','b']`, `{'k':'v'}`). A statement with its own `FORMAT` clause
  (`FORMAT JSONEachRow`) comes back as one **output** column, a row per
  line. `INSERT` reports the rows written.
- **The tree** lists databases with their size on disk (from
  `system.parts`, when the login may read it), tables with their engine's
  row count, views and materialized views. **Data** reads in the table's
  `ORDER BY` key, **Structure** shows the primary key, the sorting key and
  the data-skipping indexes, and **DDL** is the server's own
  `CREATE TABLE`.

<a id="oracle"></a>
### Oracle

Oracle Database 12c and newer, with a pure-Go driver: no Oracle client or
Instant Client to install. What differs:

- **Service, then schemas.** The **Service** field is the service name to
  log in to (`ORCLPDB1`, `FREEPDB1`), or `sid:NAME` for an old-style SID.
  The tree lists the schemas that own tables or views, and the login's own;
  Oracle's own schemas (`SYS`, `SYSTEM`, ...) show with **system**. The tab
  starts on the login's schema, and a query tab on another one runs with
  `ALTER SESSION SET CURRENT_SCHEMA`.
- **Statements commit on their own.** Oracle has no `BEGIN` statement: put
  what has to commit together in a PL/SQL block.
- **PL/SQL blocks** (`BEGIN`, `DECLARE`, `CREATE PROCEDURE / FUNCTION /
  PACKAGE / TRIGGER / TYPE`) keep their semicolons and end at a line holding
  only `/`, as in SQL*Plus and SQL Developer; a `/` line also ends a plain
  statement. What a block prints with `DBMS_OUTPUT.PUT_LINE` shows under its
  result.
- **Read-only** sends only `SELECT` and `WITH`, each in a `SET TRANSACTION
  READ ONLY` that is rolled back; PL/SQL, `WITH FUNCTION` and a sequence's `NEXTVAL` (also written `seq."NEXTVAL"`) are refused. A
  function that runs as an autonomous transaction can still write - a
  login with read-only grants is the real guarantee.
- **Stop** sends a break in band (no TCP urgent data through a tunnel): a
  running query stops, a `DBMS_SESSION.SLEEP` runs to its end.
- **The tree and tables.** Row counts are the optimizer's statistics.
  **DDL** comes from `DBMS_METADATA`; for another schema's table that needs
  `SELECT_CATALOG_ROLE`, and without it the DDL is rebuilt from the columns.
  Dates show as `2006-01-02 15:04:05`, whatever the session's NLS settings.

<a id="mssql"></a>
### SQL Server

Microsoft SQL Server (MSSQL) and Azure SQL. What differs:

- **The address names the port.** Named instances are not looked up (the SQL Browser service is UDP, which no tunnel carries): give the instance's port.
- **Azure SQL Database** reaches only the database you log in to (no `USE` of another), so that is the one the tree lists: put it in **Database**.
- **GO ends a batch.** A line holding only `GO` separates statements like `;` does; `GO 5` runs the batch five times, as sqlcmd does (up to 100000 statements in all). A `DECLARE` (its variables last the batch), a `BEGIN ... END` block, an `IF` / `WHILE` and a `CREATE PROCEDURE / FUNCTION / TRIGGER` run to the next `GO` as one batch. A batch with several result sets shows the first and counts the rest; `PRINT` output shows under the result.
- **Transactions** work as on PostgreSQL: `BEGIN TRAN` holds one across runs, the tab shows it, and closing the tab rolls it back.
- **Read-only.** SQL Server has no read-only transaction, and T-SQL needs no semicolon between two statements (`SELECT 1 DELETE FROM t` is two), so a read-only tab sends a plain `SELECT` or `WITH` only: no `EXEC`, `INTO`, `OPENQUERY` / `OPENROWSET` or a second statement's keyword (including `SETUSER`, `RAISERROR`, `WAITFOR` and `CHECKPOINT`, which the rollback does not undo), inside a transaction that is rolled back. A login with only `db_datareader` is the real guarantee.
- **TLS** *Off* still encrypts the login (the password), as SSMS does, without checking the certificate.
- **The tree** groups tables by schema; row counts and sizes come from the partition statistics. SQL Server has no `SHOW CREATE TABLE`: **DDL** is rebuilt from the catalog (views show their own definition).

<a id="db2"></a>
### Db2

IBM Db2 for Linux, UNIX and Windows (LUW), over its own DRDA protocol with
a pure-Go driver: no IBM client to install. What differs:

- **Database** is required: the database to connect to (`SAMPLE`, ...).
  The tree lists the schemas in it, with `SYS*`, `NULLID` and `SQLJ` as
  **system**, and the tab starts on the login's own schema. Port 50000.
- **SQL PL blocks** - a compound statement (`BEGIN ... END`) or a
  `CREATE [OR REPLACE] PROCEDURE / FUNCTION / TRIGGER / MODULE` keeps its
  own semicolons and runs to a line holding only `@` (the `db2 -td@`
  convention) or `/`. `CALL` shows the first result set a procedure
  returns.
- **Rows** - the driver reads a whole result before it shows any of it, so
  a query gets `FETCH FIRST n ROWS ONLY` (the tab's row limit, plus one to
  show the cut) added before it is sent. A query that already ends in its
  own `FETCH FIRST` / `LIMIT`, `FOR READ ONLY` or an isolation clause
  (`WITH UR`) runs as written: bound it yourself.
- **Read-only.** The driver has no read-only transaction: a read-only tab
  sends only `SELECT`, `WITH` and `VALUES` - no `CALL`, SQL PL block, query
  over `INSERT` / `UPDATE` / `DELETE` / `MERGE` (`FINAL TABLE`,
  `OLD TABLE`), `NEXT VALUE FOR` or `seq.NEXTVAL` - with autocommit off, and rolls each
  run back (Db2 rolls back DDL too). A login with read-only grants is the
  real guarantee.
- **Transactions** - statements autocommit, as on Oracle; `COMMIT` and
  `ROLLBACK` are passed through.
- **DDL** of a table is rebuilt from the catalog (the server's own comes
  from `db2look`, which SQL cannot reach); views and materialized query
  tables show their own text. Row counts are `CARD` from the last
  `RUNSTATS`.
- Each connection goes through a short-lived listener on this machine's
  `127.0.0.1` (the driver takes no other route) that hands it to the
  route **Reach the database** picks: the SSH session with *Through SSH*,
  the jump host or network profile with *Direct*. With TLS on *Verify
  certificate*, the certificate is checked against the real server name,
  not `127.0.0.1`; *Require* encrypts without checking it.

<a id="opensearch"></a>
### OpenSearch / Elasticsearch

One engine covers both (and forks such as the Wazuh indexer); which one
answers is read from the server. Port 9200; a cluster with its security
plugin on usually wants TLS **Require** (its certificate is self-signed).
The login is a user and password; a password with no username is sent as
an Elasticsearch API key. **Database** is not used: the tree shows the
cluster as the one database.

- **The tree** lists indices with their document count and size, aliases
  (as views, with the indices behind them) and data streams. Indices
  starting with a dot show with **system**. **Data** reads 200 documents at
  a time (`_search` with `from` / `size`, up to the index's 10 000 window),
  one column per field with nested objects flattened (`meta.color`) and
  arrays as JSON. **Structure** is the mapping, multi-fields included, and
  **DDL** is `GET /index`: settings, mappings and aliases.
- **Query tabs** take Kibana console requests and SQL, mixed in one
  script. A request is a line with the method and path, its JSON body on
  the lines below; `#` and `//` lines are comments, and `"""` strings
  hold raw text (a SQL query, a script). `_bulk` and `_msearch` bodies may
  be pretty-printed: they are sent one document per line.

  ```
  GET /logs-*/_search
  {
    "query": { "match": { "message": "timeout" } },
    "size": 50
  }

  SELECT host, count(*) FROM logs GROUP BY host;
  ```

  **Ctrl+Enter** runs the request or statement under the cursor.
- **Results.** Search hits come back as a grid (`_index`, `_id`, `_score`, then the document's fields) with the total hit count below it; `_cat` requests as a grid too (sent with `format=json` unless you ask for another); SQL as a grid, paged through the cursor up to the row limit. Anything else, aggregations included, is the response's JSON, pretty-printed a line per row. An error shows the cluster's type and reason.
- **Read-only** sends only GET and HEAD requests, POST to the search endpoints (`_search`, `_count`, `_msearch`, `_mget`, `_field_caps`, `_validate`, `_explain`, `_analyze`, `_termvectors`, `_mtermvectors`, `_rank_eval`, `_search_shards`, `_render`) and SQL that reads. A POST whose path a proxy in front of the cluster could rewrite into another endpoint (`.` or `..` segments, `;`, `//`, encoded slashes outside a date-math name) is refused. The cluster has no read-only session, so this check is all the tab can do: a login with a read-only role is the real guard.
- **Stop** closes the request; the cluster cancels a search whose client went away. There are no sessions or transactions.

<a id="redis"></a>
### Redis

Redis and the servers that speak its protocol (Valkey, KeyDB), port 6379,
TLS as for the others. The login is an ACL user and password; a password
with no username is the `requirepass` password. **Database** is the
database number (`3` or `db3`; empty is 0).

- **The tree** lists the numbered databases (all of them when the login may read `CONFIG GET databases`, else the ones with keys) and, in each, the keys grouped by the part before their first `:` (`user:*`, `session:*`; keys without one under *(no prefix)*). Groups come from a `SCAN` of up to 10 000 keys; on a bigger keyspace the counts say they are from a sample.
- **Data** lists a group's keys, sorted, with type, TTL (`-1`: none), size (bytes of a string, elements of a collection) and the value: a string's start, a collection's first 20 elements as JSON. **DDL** shows the pattern and the types seen.
- **Query tabs** run one command per line, quoted as in `redis-cli` (`SET k "two words"`, `"\x00"` escapes); `#` and `//` lines are comments. `HGETALL`, `CONFIG GET` and `... WITHSCORES` come back as two columns, `INFO` as section / name / value, `SCAN` as its keys with the next cursor below the grid, other arrays a row per element; `OK` and integer replies show as the result's message. `SELECT` carries to the next run. `MONITOR`, `SUBSCRIBE`, `SYNC`, `HELLO`, `RESET`, `QUIT` and `CLIENT REPLY` are refused: they would take the connection over.
- **Stop** closes the tab's connection, which also breaks off a blocking command (`BLPOP`, `XREAD BLOCK`); the next run connects again on the same database.
- **Read-only** sends only read commands (an allowlist that checks subcommands: `CONFIG GET` reads, `CONFIG SET` does not; `EVAL_RO` and `FCALL_RO` read, `EVAL` does not). Commands whose reply carries a password are refused too: `CONFIG GET` with a pattern that matches `requirepass`, `masterauth` and the like (`CONFIG GET *`), `ACL LIST` and `ACL GETUSER`. Redis has no read-only session, so an ACL user limited to `+@read` is the real guard.

### Tables

A table tab has three views: **Data** (200 rows at a time in primary-key
order, **Prev** / **Next**), **Structure** (columns with type, nullability,
default and key; indexes; foreign keys) and **DDL** (MySQL's own `SHOW
CREATE`; on PostgreSQL rebuilt from the catalog, without partitioning,
storage options, ownership and grants). **Query** opens a query tab on the
table.

**Right-click in the tree.** A table or view: **Open data**, **Structure**, **DDL**, **New query** (a `SELECT` of the first 100 rows), **Count rows** (the exact `COUNT(*)`, run on a session of its own and shown in a note; on OpenSearch the `_count` request opens in a query tab), **Copy name** (quoted and qualified the engine's way), **Copy DDL**, **Export to CSV...**, **Export to JSON...** and **ER diagram**. A database: **New query**, **ER diagram**, **Copy name**, **Refresh tables**; a schema: **ER diagram** and **Copy name**.

**Export a whole table** (PostgreSQL, MySQL / MariaDB, Oracle, SQL Server, Db2, ClickHouse): the rows are read 10000 at a time, in primary-key order, then saved where you choose. A bar under the tree counts the rows read and has **Stop**; one export runs at a time. The file is as consistent as paging through the table is: rows written meanwhile can be missed or read twice, and a table without a primary key has no fixed order between pages, so the note at the end warns when such a table (or one whose key could not be read) took more than one page. A value longer than 256 KiB is cut, and the note at the end says how many were. OpenSearch (10000 documents at most by paging) and Redis (a sample of keys) have no export of the whole object; save the grid's rows with **CSV** / **JSON** instead.

**Following foreign keys.** On PostgreSQL, MySQL / MariaDB, Oracle, SQL Server and Db2, a cell in a foreign key column shows a small link icon (not on NULL). Click it and the tab moves to the row that value references: the referenced table, filtered to that key (all of its columns for a composite key). Keep following from there; a breadcrumb above the grid shows the path (`orders / customers (id = 42) / countries (code = HR)`), **Back** returns one step and a click on a crumb jumps back to it. Structure and DDL show the table you are on. The key values are sent as parameters, so reading them is as read-only as browsing. A column that belongs to several keys asks which one to follow.

**Referenced by** (under the grid, same engines) walks the other way: pick a row and it lists the tables whose foreign keys point at it, each with how many of their rows do (counted up to 50, shown as `50+` beyond). A click opens those rows, on the same breadcrumb.

**Filter and sort on the server.** **Filter** opens conditions on columns (`=`, `<>`, `<`, `>`, `<=`, `>=`, `LIKE`, `NOT LIKE`, `IS NULL`, `IS NOT NULL`; all must hold), applied to the whole table, not just the page; a header click sorts the table (ascending, descending, off), with the primary key after it so Prev / Next stay stable. Values go as parameters.

**Copy as SQL** (and the right-click menu of the grid) puts `INSERT` or `DELETE` statements for the selected rows, or the whole page, on the clipboard (`INSERT` with the changed cell values as shown, `DELETE` matching the rows as they are on the server), in the engine's own syntax (binary values as hex literals, Oracle dates as `TIMESTAMP '...'`).

**Editing cells.** Editing works in a table's **Data** view on a SQL engine that is not read-only; query results are not edited. Double-click a cell (or **F2** / **Enter**, or **Edit** in the right-click menu) and type in place (**Shift+Enter** opens the value pane instead): **Enter** keeps the value and moves down, **Tab** right (**Shift+Tab** left), **Esc** drops it, a click elsewhere keeps it. A long or multi-line value opens in the value pane below instead, with **Set** and **Set NULL**. **Set NULL** (**Set NULL (all selected)**) and **Revert the change** (**Revert N changes**) are in the right-click menu too, for every selected cell. A changed cell is yellow with a mark in its corner, and its row number turns yellow, so changes stay visible while a cell is picked or scrolled away; hovering one shows the old value. Nothing is sent: **Script** opens the changes as `UPDATE` statements in a query tab, keyed by the primary key, to read and run there (on a sensitive connection Run asks first, as for any write); **Discard** drops them. Moving to another page or table asks before it drops unsent edits. A table without a primary key gets statements that name every column and say so. Not offered on a read-only connection.

**Query timeout.** In the connection's (or folder's) Database settings, **Query timeout (s)** stops a query tab's statement that runs longer, on the server, the way **Stop** does; the result says so. Empty inherits, 0 means no limit (the default). It applies to Database tabs opened after the change.

Statements that change data are recorded in the audit log (the statement, cut to 300 characters, and the rows affected or the error).

### Query tabs: plans and completion

- **Explain** (PostgreSQL, MySQL / MariaDB) shows the server's plan for the statement under the cursor as a tree: each step, the table and index it uses, its estimated cost and rows, and its conditions. The statement itself does not run.
- Completion offers a table's **columns** once the script names the table (after `table.` or its alias, `o.`), fetched in the background for the tables you use.

### ER diagram

The diagram button next to a schema (PostgreSQL, SQL Server) or a database (MySQL / MariaDB, Oracle, Db2) in the database list opens its **ER diagram**: every table as a box with its columns (primary key columns marked `PK`, foreign key columns `FK`, a `?` after a type that takes NULL) and a line for each foreign key, from the key's column to the column it references. Tables that others point at sit left of the ones pointing at them; tables with no key to or from another one go in a grid under the rest.

Drag a box by its header to move it, drag the background to pan, Ctrl + wheel (or `-` / `+`) to zoom, **Fit** to see it all. Hovering a box lights up its keys and the tables they join; **Find tables** lights up the matching tables and their neighbours. A double-click on a header opens the table. **keys only** folds every box to its key columns (on by itself above 120 tables). Moved boxes stay where you put them, with the tab; **Arrange** lays them out again. A key to a table in another schema has no line; hovering its column says where it goes.

### Sessions

The activity button at the top of the database list opens **Sessions**: the server's other sessions with user, database, client, state, how long the statement has run, what it waits on and which session blocks it (PostgreSQL, MySQL / MariaDB, SQL Server, Oracle, Db2). Pick one and **Stop statement** (PostgreSQL, MySQL, Oracle) or **End session**; both ask first, are recorded in the audit log and are refused on a read-only connection. **auto** refreshes every 3 seconds. Seeing other users' sessions takes a monitoring grant on most servers (`pg_monitor`, `PROCESS`, `VIEW SERVER STATE`, `SELECT_CATALOG_ROLE`, Db2 monitor authority); without one the server's error shows, or only your own sessions.

### LLM access

A Database tab can be shared with an LLM over MCP like a terminal, or the
LLM can open one with `open_db` (you approve). It can list databases and
tables, describe a table and run read queries - always read-only, whatever
the connection allows, capped in rows and bytes. With read-run it can also
run statements that change data - each call approved by you unless the
share is auto-run - never on a read-only connection and without `BEGIN` / `COMMIT`. It works on its own
session, never on your query tabs. See
[Share a session with an LLM](Networking-and-Tunnels#llm-mcp) for the bridge itself.

<a id="broadcast-input"></a>
## Broadcast input (multi-session)

Broadcast lets keystrokes typed in one session fan out to several
others simultaneously. Useful for the "run this command on 4 boxes
at once" workflow.

### Groups

Broadcast is organised into **named groups**. There's an always-
present **default** group plus any user-created named groups. A
session can sit in zero, one, or several groups at once; a
keystroke from that session fans out to the *union* of every
group it belongs to (deduplicated).

Typical pattern: keep production cluster panes in `prod` and a
local sandbox in `default`; switch focus to a sandbox pane and
your test commands stay local, switch to a prod pane and the
same keystroke hits the cluster.

### How to enable

Three entry points:

1. **Pane toolbar** - broadcast icon (radio waves) toggles the
   active session into the **default** group, or out of every group
   it is in. Orange when any group contains this session. The hover tooltip lists
   every group the session belongs to.
2. **Right-click a tab** - "Add to broadcast" / "Remove from
   broadcast" (or "Add remaining panes to broadcast" when a tab
   has multiple panes and only some are in). Operates on the
   default group.
3. **Broadcast manager** - button on the right end of the tab bar
   opens a modal:
   - **Group** dropdown - pick the group you want to edit
     (or stay on default).
   - **+ New group** - prompts for a name, switches the picker
     to the new group so subsequent ticks land in it.
   - **Delete group** - only available for non-default groups.
     Members keep running, they're just no longer in this group.
   - Per-session checkboxes - toggle membership in the active
     group. Sessions already in another group show small chips
     listing those other groups.
   - **Show sessions in other groups** - off by default; the
     picker hides sessions that already sit in a different
     group so the active group's candidate list stays focused.
     Members of the active group always show so you can untick
     them.
   - Select all / Select none / Invert - operate on what's
     visible, not on hidden cross-group members.

### How it works

- Groups live on the backend as `map[string]map[string]bool` -
  group ID -> member set. The empty key (`""`) is the default
  group. Every window observes the same state via the
  `broadcast_groups_changed` event so detached windows stay in
  sync. The legacy `broadcast_changed` event still fires with
  the default group's flat membership so older code paths keep
  working.
- Fan-out is server-side: a keystroke in any member session is
  written to every other member through one IPC call. The
  backend walks every group containing the origin and unions
  the targets, so a session in two groups broadcasts to the
  combined membership (deduplicated, origin excluded).
- All keys fan out - Ctrl+C, arrow keys, function keys included.
- Output stays per-session - each pane renders its own stream.

### Visual cues

- Every pane in any group gets a peach 2 px inset border and a
  "⊕ BROADCAST" badge in the top-right corner. When the session
  is in more than one group the badge adds an inline pill
  listing the group names (e.g. `⊕ BROADCAST [ops, default]`);
  hover for the full list.
- Tab labels show a small radio glyph next to the title; when
  the tab's sessions span 2+ groups the icon picks up a short
  peach pill with the names (`ops,dr`).
- The manager button on the tab bar and the status-bar pill
  both show the **total unique members across every group**,
  so a session in two groups counts once.

### When a session closes

The session is automatically removed from every broadcast group
through the OnClose hook that also handles forward cleanup.
Applies to both SSH and local-PTY sessions; manager reflects
this on the next open.

### Persistence

Groups live in memory on the backend; they do NOT survive an app
restart. Closing the last window or quitting the app clears
everything. Persistence is tracked in `docs/TODO.md`.

<a id="multi-window"></a>
## Multi-window: detach + redock

### Detach a tab to a new window

Drag a tab out of the tab bar - the app opens a new top-level window carrying just that tab. Right-click > **Detach to new window** does the same explicitly.

Dropped on a window that is already detached (on another screen, say), the tab joins that window instead of opening a new one.

The session pool is shared across windows. A detached window
recovers its session(s) from the backend pool and renders them with
xterm - same scrollback, same status events. **Split panes,
title, and group metadata survive the move** - the detach IPC
ships the full pane tree as an opaque blob, not just session IDs.

### Redock

Click the **Redock** button in the detached window's topbar, or
drag the tab back into the main window (anywhere: tab bar, terminal,
any view). The pane tree
travels back with the same serialisation, so a redocked split-pane
tab arrives in the main window intact.

### Close behaviour

- Closing a detached window (X button) **disconnects every session
  that lived in it**. The connection-tree green dot goes away, the
  Terminal counter decrements.
- Redock clears the slot before close so the session keeps running
  in the main window.

### Broadcast across windows

Broadcast works across windows (see above). The set is shared via
backend events.

<a id="workspaces"></a>
## Workspaces

A workspace is a named bundle of "these tabs in this layout". Useful
when you regularly bounce between several jobs - production for
client A, staging for client B, your own homelab - each with its
own 5-15 terminals open.

Manage them under **Settings > Workspaces** or via the
**Workspaces** segment in the status bar (bottom-left).

- **New workspace from N tabs** - select tabs (Ctrl/Shift+click), then
  right-click one of them: only the selected tabs are saved and framed,
  the rest stay as they are. A single tab's menu has the same as **New
  workspace from this tab**.
- **Save current as workspace** - snapshots every open tab: pane tree
  (splits, directions, ratios), connection, title and group metadata.
  Those tabs become the workspace's frame.
- **Open** - connects every pane in the workspace and rebuilds its tabs
  next to the ones already open; nothing you are working on is closed.
  Opening a workspace that is already open just focuses it.
- **The frame** - a workspace's tabs sit together in the tab bar inside a
  coloured border, with the workspace name in front. Click the name for
  **Save changes** (writes exactly the tabs in the frame) and **Close
  workspace** (disconnects only those tabs). Several workspaces can be
  open at once, each in its own frame.
- **Save changes** in the status bar menu targets the workspace of the
  focused tab. The save icon on a workspace that is not open overwrites
  it with all open tabs, which then become its frame.
- **Delete** - remove the workspace; its tabs stay open, unframed.

Frame membership:

- Drag a tab onto a tab inside a frame (or onto the frame's name) to add
  it; drag it onto a tab outside the frame, or the empty end of the bar,
  to take it out. Dropped on the left edge of the frame's name, a tab
  goes in front of the frame, outside it - the way to put a tab first
  when a workspace starts the bar. Right-click a tab for **Add to workspace "..."** and
  **Remove from workspace "..."**, which also act on a multi-selection.
- A dot on the frame's name means its tabs changed since the last save.
  Nothing is saved on its own - **Save changes** writes the frame.
- A tab opened later lands outside the frame until you add it.
- Drag the frame's name (the icon, or the full name) to move the whole
  workspace: its tabs move as one block, in order. Dropped on another
  workspace it lands before or after that workspace, never inside it.
- **Compact labels** in the name's menu shows only the icon, for a
  narrower bar. It applies to all frames on this machine.

### Tab groups

Tabs can be tagged with a **group name** (right-click a tab >
*Set group name...*). The name shows as a small coloured chip in the
tab bar; the colour is deterministic from the name, so all tabs
sharing a group land in the same colour. Group metadata is part of
the workspace snapshot, so a "client-a · prod" group survives
Open/Save cycles.

Clear a group via right-click > *Clear group*, or set the name to
empty.

<a id="snippets"></a>
## Snippets (Ctrl+Shift+P)

Reusable command snippets you fire into the active terminal - `sudo
apt update`, `tail -f /var/log/syslog`, `kubectl get pods -A`, etc.

- **Ctrl+Shift+P** (or Cmd+Shift+P) opens the snippet palette from
  any view (Connections / Credentials / Settings / Terminal).
- Type to fuzzy-search; ↑↓ navigates, **Enter** sends the snippet
  body into the active session and closes the palette.
- The body is written verbatim plus a trailing newline so single-line
  snippets execute immediately. Multi-line bodies are sent as-is -
  no extra paste guard, snippets are your own content.
- **Variables.** A body may contain `${var}` or `${var:default}`
  placeholders. Firing a snippet that has them opens a small inline
  form in the palette - one field per variable, defaults pre-filled -
  and **Enter** substitutes the values and sends. Example:
  `journalctl -u ${svc} --since ${since:-1h}` prompts for `svc` and
  `since` (the latter defaulting to `-1h`). Values are ad-hoc, typed
  each time, never stored; snippets with no placeholders fire
  immediately as before.
- **Broadcast aware.** If the origin session is part of an active
  broadcast group, the snippet body is fanned out to every member
  (SSH or local PTY) instead of just the foreground tab.
- The Batch exec modal has its own inline **Load snippet...** picker
  (since the global palette would fight focus with the modal) -
  picks a snippet and loads its body into the command field for
  editing before Run.

Manage the library under **Settings > Snippets**:

- **Name** - short label shown in the palette.
- **Body** - command text. Supports multi-line.
- **Tags** - comma-separated; used as additional fuzzy haystacks.
- Per-connection scoping exists in the data model (`connection_id`)
  but the editor doesn't expose a picker yet - every snippet is
  global by default.

Use count + last-used time are tracked so the palette can order by
recency on an empty query.

**Default snippets.** A fresh install seeds a small starter set (below).
An existing install is never touched - click **Load defaults** in
Settings > Snippets to add the ones you don't already have (it skips
duplicates). The set:

| Name | Body |
|------|------|
| Listening ports | `ss -tlnp` |
| Service status | `systemctl status ${svc}` |
| Service logs | `journalctl -u ${svc} --since ${since:-1h} --no-pager` |
| Tail a log | `tail -f ${path:-/var/log/syslog}` |
| Kernel messages | `dmesg -T \| tail -40` |
| Top by memory | `ps aux --sort=-%mem \| head -12` |
| Compose up | `docker compose up -d` |
| Compose pull + up | `docker compose pull && docker compose up -d` |
| Compose logs | `docker compose logs -f --tail=100 ${service}` |
| Docker containers | `docker ps -a` |
| Docker disk usage | `docker system df` |

<a id="connect-feedback"></a>
## Connect feedback

Two improvements over plain "connecting..." spinners:

- **Live stage label** - the Connect button updates with the current
  step: *Connecting to bastion1*, *TCP dial bastion1*, *SSH handshake
  bastion1*, *Tunnel dial target*, *SSH handshake target*, *Opening
  shell*. If a connect hangs, you see which hop is stuck on what.
- **Human-friendly error messages** - when a connect fails, the
  error banner shows a plain-English summary + hint, with the raw
  Go/SSH error hidden behind a *Show raw error* toggle. Recognised
  patterns include: host unreachable, connection refused, i/o
  timeout, DNS lookup failed, authentication failed, ssh handshake
  failed, host key mismatch, administratively prohibited, permission
  denied, context cancelled. If the failure happened at a specific
  hop, the summary reads "Failed at jump host (bastion1)" or
  "Failed at target host (api.example.com)".

The error banner clears when you select another connection.
