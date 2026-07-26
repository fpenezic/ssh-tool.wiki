# Connections & credentials

![Connections tree](images/connections-tree.png)

_The connection tree with folders, favorites (Quick Access), and tag filters._

## Connections tree

### Structure

- Folders form a tree. Each folder has **inheritable settings**:
  default username, default port, default credential, jump host
  chain, color tag, auto-reconnect, verbose connect log.
- Connections live under a folder (or at root). They override any
  inherited setting per-connection.

### Quick access

A pinned **Quick access** panel above the tree lists:

- **Favourites** (any connection flagged with the star)
- **Recent** - last 10 connections you connected to (`last_used_at`).
  Excludes anything already in favourites.

Collapsible; collapsed state persists.

### Name filter

A live search bar above the tree filters by connection name OR
hostname (case-insensitive substring). While the filter is
active every folder containing a match auto-expands so you don't
have to chase them. Clear with the **×** at the right or by
emptying the input. This is separate from the Ctrl+K palette
(see the [Quick palette](Quick-Access-and-Shortcuts)) - the palette is one-shot fuzzy-and-connect; the
filter narrows the tree itself so you can still browse, select,
right-click, and edit.

### Tag filter

Above the tree, a **tag filter** row exposes every distinct tag
across your connections. Click a tag to filter the tree to entries
that wear it.

### Drag and drop

- Drag a folder or connection between folders (drop intents:
  before / after / inside).
- Drop on the empty area below the tree to move to root.
- Cycle prevention: you can't drop a folder inside its own subtree.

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
  - **▶ Run command…** - fan out a single one-off command to every
    selected connection in parallel. No PTY, no terminal tab; each
    host opens its own quiet SSH chain, runs the command, returns
    stdout/stderr/exit. Useful for "uptime" / "df -h" / "systemctl
    status nginx" across a flotilla. Capped at 8 concurrent
    connections; per-stream output capped at 1 MiB; default
    per-host timeout 60 s. Save the command as a snippet straight
    from the modal so the next run is one click.

### Right-click on a connection

- **Connect** (or *Connect all (N)* in multi-select)
- **Open in external terminal** (single only) - spawns the OS
  terminal preferred in Settings (Windows Terminal / PowerShell /
  cmd on Windows; default app on macOS / Linux) running
  `ssh user@host` with the resolved port and jump chain. SSH
  client must be on PATH (Windows 10+ ships OpenSSH).
- **Open VNC console** (single only) - opens a noVNC remote-desktop
  tab. See [VNC console](Sessions-and-Transfer#vnc-console).
- **Mark / Remove favourite**
- **Clone connection** (single only)
- **Export…** - opens an export modal carrying just this set of
  connections in TOML or JSON. See [Import / Export](Import-Export-and-Settings).
- **Move to folder…**
- **Delete connection** (with confirm dialog listing each victim)

### Right-click on a folder

- **New subfolder…**
- **New connection here…**
- **Rename…**
- **Move to folder…**
- **Export folder…** - bundles the whole subtree (every nested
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

Optionally, connection rows inside folders you have **expanded** show
a reachability dot (a hollow ○): green when a TCP connect to the SSH
port succeeds, red when it's refused or times out, blank when the host
isn't probed. Enable it under **Settings → Network → Liveness probe**
(off by default; the re-probe interval, default 60s, is configurable
there).

Only connections in currently-expanded folders are probed, so it stays
cheap even on a large tree. The probe routes through a connection's
WireGuard profile or an already-open bastion when there is one and
never brings a tunnel or bastion up just to probe - a host behind a
sleeping VPN or an unopened bastion shows no dot rather than a false
red. Any folder can opt out (**Liveness probe → Off** in its settings,
inherited by children). A separate toggle extends probing to
dynamic-inventory hosts (only entries the provider reports as running).

### Connection editor

Two-column grid (auto-fit on narrow widths). Fields:

- **Name**, **Hostname**, **Username**, **Port**
- **Credential** - pick from your credential list, or leave blank
  to inherit from a folder
- **Password** - per-connection override stored in the vault under
  `conn_pass:<connID>`. Set / Clear buttons; an inline hint shows
  when a password is stored. This is independent of the credential
  selection above.
- **Jump host chain** - recursive editor. Each hop has hostname,
  user, port, credential, and optionally another `via` hop.
- **Color tag** - picker; resolves through folder ancestors if
  unset on the connection.
- **Auto-reconnect** - On / Off / Inherit. When on, sessions that
  drop without a manual Disconnect retry with exponential backoff.
- **Verbose connect log** - On / Off / Inherit. Emits TCP / handshake
  / auth diagnostics to the Connect diagnostics block below the
  header during connect.
- **Keepalive interval (s)** - seconds between SSH keepalive global
  requests. Empty = inherit, 0 = off. Useful for connections behind
  NAT that drop idle TCP sessions after 1-5 minutes.
- **Tags** - chip editor with type-and-enter.
- **Notes** - markdown textarea with an **Edit / Preview** toggle.
  Supports headings (`#` through `######`), `**bold**`, `*italic*`,
  `` `inline code` ``, fenced code blocks, `-`/`*`/`+` unordered
  lists, `1.` ordered lists, `---` horizontal rules, and
  `[link](https://…)` links. HTTP/HTTPS links open in the system
  browser. Use it as a mini runbook per host: what it does, who
  owns it, restart command, gotchas.
- **Icon** - Upload PNG/SVG/JPG/WebP/GIF (≤256 KB). Clears to the
  default monitor icon.

The header carries: favourite toggle (★), Connect button, **Use
different credential…** toggle, Resolved settings (collapsed; shows
the merged settings JSON for debugging).

### One-shot credential / username / password override

The **Use different credential…** button next to Connect opens an
override block with three independent fields:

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

A matching block exists on dynamic-inventory entries (see [Dynamic inventory](Dynamic-Inventory)).

Below the editor:

- **Quick actions** - copy buttons for Host / User / Password /
  ssh command, plus **Launch in system terminal** which opens the
  OS terminal preloaded with the equivalent `ssh ...` invocation.
  Password copy auto-clears the clipboard after 30 seconds. The
  system-terminal launcher prefers Windows Terminal on Windows,
  Terminal.app on macOS, and falls through gnome-terminal /
  konsole / xfce4-terminal / xterm / alacritty on Linux.
- **Port forwards** - see [Port forwards](Networking-and-Tunnels#port-forwards).

### Empty state

When the tree has no folders and no connections, an empty card
points the user at the new-connection button + the import paths in
Settings.

### Loading skeleton

Cold load shows pulsing skeleton rows instead of a blank panel.

---

<a id="credentials"></a>


## Credentials

The Credentials view mirrors the Connections layout: folder tree on
the left, credential editor on the right.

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
- **vault** - placeholder for external secret managers (HashiCorp
  Vault, Bitwarden/Vaultwarden). Schema in place; integrations not
  yet implemented.

### Storage modes

- **managed** - full secret material lives in the app vault.
- **file_ref** - credential row holds a path; secret stays on disk.
- **external** - for delegated kinds (agent, opkssh, vault).

### Tree operations

- Drag credentials between credential folders.
- Drop on empty area below the tree = move to root.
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

### Credential detail panel

When a credential is selected:

- **Name**, **hint**, **tags**, **default username** - inline edit.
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
- **Used by** - lists the folders / connections referencing this
  credential. Each entry is a shortcut: click it to switch to the
  Connections view, expand the ancestor folders, select the row and
  scroll it into view.
- **Delete** - confirm dialog with usage references so you see
  which folders / connections still point at this credential.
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

When a credential **folder** is selected, the header exposes:
**Rename**, **+ Folder** (subfolder), **+ Credential** (creates in
this folder), **Delete**.

### Creating a credential

Click `+` in the credentials header (or **+ Credential** in a folder
header). Modal walks through:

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

### Icon

Credentials accept the same custom-icon upload as connections.

---

<a id="terminal-sessions"></a>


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

---

<a id="custom-icons"></a>


## Custom icons

Both connections and folders accept a custom icon - PNG, SVG, JPG,
WebP, or GIF, up to 256 KB. Set via the **Icon** field in the editor:

- **Upload** - file picker, uploads + assigns in one step.
- **Clear** - reverts to the default icon (Lucide monitor / folder).

Image storage is content-addressed by MD5 in the `images` table; the
same icon used 600 times across an RDM import stores one row.

Default UI icons across the app use **Lucide** (server, folder, key,
key-round, lock, etc.) - emoji placeholders have been replaced. See
`iconMap.ts` in the frontend for the central mapping.

---

<a id="import-export"></a>
