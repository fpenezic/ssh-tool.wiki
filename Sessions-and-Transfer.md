# Sessions & file transfer

## 5. Terminal sessions

### Connecting

- Double-click a connection in the tree, click **Connect**, or hit
  Enter while a connection is anchored.
- Multi-select + **Connect all** opens N tabs in parallel.
- Each session lives in the **Terminal** view; the top nav grows a
  Terminal tab once at least one session exists.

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
  **Settings > Terminal > Session recording**. A toast shows the
  full path on every stop.
- Recording captures **output only**. Keystrokes are never written,
  so a password typed at a sudo prompt cannot end up in the file.
  Resizes are recorded so playback reflows like the live terminal.
- Works for SSH and local shell sessions alike; start/stop is noted
  in the audit log.

### Playing recordings

**Settings > Terminal > Session recording > Browse recordings…**, or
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
- Copy buttons: Host / User / Password / ssh command (colour-coded).
- Open **SFTP** browser on the same session as a split-right pane
  (only on a terminal pane).
- **Broadcast toggle** - when active the icon is orange (see below).
- **Reconnect** - disconnect + open a fresh session.
- **Split right** / **Split down**.
- **Close pane** - splits collapse to the remaining child.

### Terminal output

- xterm.js with the WebGL renderer (canvas fallback if WebGL fails).
  The glyph cache is cleared on every resize so full-screen TUIs
  (htop, btop) that repaint the whole grid don't ghost old cells over
  new ones; **Ctrl+Shift+L** forces a redraw if it ever happens
  in-place.
- Scrollback persists across pane detach/redock and UI reloads -
  backend buffers PTY output, frontend replays on mount.
- Themes - built-in choices including One Dark Pro and several
  Catppuccin / Dracula / Solarized variants. Persisted as
  `terminal_theme`.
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
modal shows "N more queued" so you know what's coming.

### Auto-close on clean exit

If a remote shell exits cleanly (`Ctrl+D`, `exit 0`), the tab closes
after a 250 ms delay so the user sees the disconnect message briefly.
Abnormal closes stay open so the reason is visible. Toggle via
Settings → Terminal → "Auto-close tab on clean exit".

### Auto-reconnect

Connections with auto-reconnect on retry with exponential backoff
after a non-user-initiated drop. UI shows "reconnecting…" hint with
attempt number. Cancel via the Reconnect button on the pane toolbar
or by closing the tab.

### Counter

The top-nav Terminal tab carries a count of **live** sessions
(connected / connecting / reconnecting). Disconnected tabs that
remain open don't increment the count.

---

<a id="sftp-file-browser"></a>


## 6. SFTP file browser

Open the SFTP browser via the pane toolbar's folder icon - it splits
the pane to the right and reuses the same SSH session (no extra
auth).

### Listing

- Sortable columns: Name, Size, Modified time.
- Click a file / folder to select it; Ctrl/Cmd-click toggles into a
  multi-selection.
- Double-click a directory enters it.
- Breadcrumbs at the top - click any segment to jump.
- ↑ button = go to parent directory.
- Refresh button (↻) re-lists the current directory.

### Toolbar actions

- **Upload file** - native file dialog → file uploads under current
  cwd with the original filename.
- **Upload folder** - native directory dialog → recursive upload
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

---

<a id="vnc-console"></a>


## 6b. VNC console

Open a remote desktop or VM console as a tab, rendered in-app by noVNC.
No external client, no X server, nothing to install. A VNC tab lives in
the same tab bar as terminals but is locked to one full pane - it never
splits or swaps to SFTP, because a desktop wants the whole tab.

Toolbar: **Fit / 1:1** scaling, **Ctrl+Alt+Del**, **Paste** (sends your
local clipboard to the remote), and **Reconnect**.

### Proxmox VM / LXC console

On a Proxmox dynamic-inventory entry (a VM or container), the detail
pane shows **Open console**. It reuses the dynamic folder's API token -
the app calls Proxmox's `vncproxy` + `vncwebsocket` for you and honours
the folder's `insecure_skip_verify` for self-signed clusters. Works for
QEMU VMs and LXC containers.

### Generic VNC (your own hosts)

Any saved connection can open a VNC console. In the connection editor,
the **VNC console** section has:

- **RFB port** - default 5900 (inheritable from the folder).
- **Reach the port** - *Direct* dials `host:port`; *Through SSH* dials
  `127.0.0.1:port` on the remote's loopback through the connection's
  SSH session (for a localhost-bound x11vnc / TigerVNC / macOS Screen
  Sharing). Tunnelling reuses the connection's SSH credentials and jump
  chain.
- **VNC password** - optional, stored in the vault. If empty and the
  server demands auth, noVNC prompts in the panel. Tunnelled
  localhost-bound servers often have no password.

Open it from the editor's "Open console" button or the connection's
right-click menu.

### How it works

Pixels flow over a loopback websocket bridge inside the app: noVNC
connects to `127.0.0.1` with a single-use token (no secrets in the
URL), and the app relays RFB to Proxmox or the tunnelled/direct VNC
port. The webview never needs custom headers or TLS-skip. Detaching a
console tab to its own window and redocking works like any other tab.

---

<a id="port-forwards"></a>


## 8. Broadcast input (multi-session)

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
   active session in/out of the **default** group. Orange when
   any group contains this session. The hover tooltip lists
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
  group ID → member set. The empty key (`""`) is the default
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

---

<a id="multi-window"></a>


## 9. Multi-window: detach + redock

### Detach a tab to a new window

Drag a tab out of the tab bar - the app opens a new top-level window
carrying just that tab. Right-click → **Detach to new window** does
the same explicitly.

The session pool is shared across windows. A detached window
recovers its session(s) from the backend pool and renders them with
xterm - same scrollback, same status events. **Split panes,
title, and group metadata survive the move** - the detach IPC
ships the full pane tree as an opaque blob, not just session IDs.

### Redock

Click the **Redock** button in the detached window's topbar, or
drag the tab back to the main window's tab bar. The pane tree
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

---

<a id="workspaces"></a>


## 10. Workspaces

A workspace is a named bundle of "these tabs in this layout". Useful
when you regularly bounce between several jobs - production for
client A, staging for client B, your own homelab - each with its
own 5-15 terminals open.

Manage them under **Settings → Appearance → Workspaces** or via the
**Workspaces** segment in the status bar (bottom-left).

- **Save current as workspace** - snapshots every open tab's
  connection + title + group metadata.
- **Open** - disconnects every currently open tab, then fans out
  connect to every connection in the workspace and restores the
  title / group chip.
- **Save here** - overwrite an existing workspace with the current
  tab set.
- **Delete** - remove the workspace; doesn't touch open tabs.

Splits inside a tab collapse to the focused leaf when you save -
multi-pane restore is on the roadmap. Sessions live in the shared
backend pool, so opening a workspace re-uses already-connected SSH
sessions when their connection ids overlap (no double-connect).

### Tab groups

Tabs can be tagged with a **group name** (right-click a tab →
*Set group name…*). The name shows as a small coloured chip in the
tab bar; the colour is deterministic from the name, so all tabs
sharing a group land in the same colour. Group metadata is part of
the workspace snapshot, so a "client-a · prod" group survives
Open/Save cycles.

Clear a group via right-click → *Clear group*, or set the name to
empty.

---

<a id="dynamic-inventory"></a>


## 12. Snippets (Ctrl+Shift+P)

Reusable command snippets you fire into the active terminal - `sudo
apt update`, `tail -f /var/log/syslog`, `kubectl get pods -A`, etc.

- **Ctrl+Shift+P** (or Cmd+Shift+P) opens the snippet palette from
  any view (Connections / Credentials / Settings / Terminal).
- Type to fuzzy-search; ↑↓ navigates, **Enter** sends the snippet
  body into the active session and closes the palette.
- The body is written verbatim plus a trailing newline so single-line
  snippets execute immediately. Multi-line bodies are sent as-is -
  no extra paste guard, snippets are your own content.
- **Broadcast aware.** If the origin session is part of an active
  broadcast group, the snippet body is fanned out to every member
  (SSH or local PTY) instead of just the foreground tab.
- The Batch exec modal has its own inline **Load snippet…** picker
  (since the global palette would fight focus with the modal) -
  picks a snippet and loads its body into the command field for
  editing before Run.

Manage the library under **Settings → Snippets**:

- **Name** - short label shown in the palette.
- **Body** - command text. Supports multi-line.
- **Tags** - comma-separated; used as additional fuzzy haystacks.
- Per-connection scoping exists in the data model (`connection_id`)
  but the editor doesn't expose a picker yet - every snippet is
  global by default.

Use count + last-used time are tracked so the palette can order by
recency on an empty query.

---

<a id="tcpdump"></a>


## 15. Connect feedback

Two improvements over plain "connecting…" spinners:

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

---

<a id="color-tags"></a>
