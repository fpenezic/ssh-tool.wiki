# Quick access & shortcuts

<a id="quick-palette"></a>
## Quick palette (Ctrl+K)

**Ctrl+K** (or Cmd+K) opens a fuzzy-search palette across open tabs, folders, connections, session and launcher rows, dynamic-inventory entries, port-forwards and SOCKS5 bookmarks. Type to filter by name, hostname, folder path, description, or bookmark URL; a session row matches its own name and its connection's (`lab / build`).

- ↑ / ↓ - navigate matches.
- **Enter** - context-sensitive: connect to a connection, open a session row (back in its tab when it is already open), start / stop a tunnel, open a bookmark.
- **Ctrl+Enter** or **Ctrl+click** - mark a connection without
  connecting. See below.
- **Esc** - clear the query; with nothing typed, close.

Connections rank slightly above folders at similar scores; tunnels
and bookmarks rank slightly below so a query that matches both a
host and a tunnel surfaces the host first. The empty query view shows open tabs, session rows, connections, dynamic entries and folders; tunnels and bookmarks appear once you start typing so they don't swamp the list.

### Opening several hosts at once

Mark connections with **Ctrl+Enter** (or Ctrl+click) and they get a coloured stripe; the footer counts them. **Enter** then connects every marked host, plus the highlighted one when it is not marked yet (the footer then reads "connect 2 marked + this"): mark two, search the third and press Enter to open all three. `clear` in the footer drops the set.

Marks survive retyping the query, so hosts that no single search
matches can still be collected: find the first, mark it, search
again, mark the next. Only connections can be marked - tunnels,
bookmarks and commands are not things you open five of at once.

Hosts are dialled one after another rather than all at once, because
a connection may need the vault unlocked, a host key accepted or a
password typed, and those prompts are modal - firing them in
parallel would stack prompts from different hosts with no way to
tell them apart. If some hosts fail the rest still open, and the
failures are reported together in one message.

### App commands

The palette also carries app commands: **Open Settings**, **New
local shell tab**, **Lock vault**, **Record / stop recording
session**, **Browse session recordings**, **Check for updates**,
plus an **Open workspace** row per saved workspace. Type `>` to
filter to commands only.

### Visual status

- Connection / dynamic entry label is **green** when at least one
  session is connected to it, with a `connected` pill (and `(N)`
  count when there is more than one).
- Forward row shows a `running` pill when the tunnel is listening,
  and the cable icon turns green.
- Bookmark / forward sub-line shows the parent connection name -
  blue when not connected, green when connected.

### One-click bookmark

Clicking a bookmark whose parent connection isn't connected yet
does the whole chain in one shot: opens the SSH session (and
registers a new terminal tab so you can see it), starts the SOCKS5
tunnel, launches the isolated browser at the bookmark URL.

<a id="keyboard-shortcuts"></a>
## Keyboard shortcuts

### Global

| Combo | Action |
|-------|--------|
| **Ctrl/Cmd+K** | Open Quick palette |
| **Ctrl/Cmd+Shift+P** | Open Snippet palette (fires into active terminal) |
| **Ctrl/Cmd+S** | Save the open editor (connection / folder / credential) |
| **F2** | Rename the selected connection or folder in the tree, in place |
| **Esc** | Close Quick palette (a typed query is cleared first) / modal / context menu |

The `?` button next to the top-nav Search opens **Help**: links to this user guide, the release notes and the issue tracker, and a cheat sheet of every shortcut and mouse gesture (the same as this table).

### Terminal tab navigation

Active only while the Terminal view is showing - they don't hijack
combos elsewhere in the app.

| Combo | Action |
|-------|--------|
| **Ctrl+Tab** | Next tab (wraps around) |
| **Ctrl+Shift+Tab** | Previous tab (wraps around) |
| **Ctrl+1** ... **Ctrl+8** | Jump to tab N |
| **Ctrl+9** | Jump to last tab (Chrome / VS Code parity) |
| **Ctrl+Shift+W** | Close active tab |
| **Ctrl+Shift+T** | Reopen most recently closed tab (32-deep stack, SSH only - local shells lose identity on close) |

The shifted Close / Reopen variants are intentional: plain
`Ctrl+W` and `Ctrl+T` map to `delete-word` and `transpose-chars`
in readline, and we don't want to fight the embedded shell. Tab
switches restore focus to the active pane's xterm so you can keep
typing without an extra click.

### Terminal

| Combo | Action |
|-------|--------|
| **Ctrl+F** | Open search bar |
| **F3** | Next search match |
| **Ctrl+wheel** | Zoom in/out |
| **Ctrl+Shift+L** | Force a clean redraw (clears the WebGL glyph cache - fixes the rare full-screen-TUI ghosting; plain Ctrl+L stays the shell's clear-screen) |
| **Ctrl+Shift+C / V** | Copy / paste (Windows mode) |
| **Cmd+C / V** | Copy / paste (Mac mode) |
| **Middle-click** | Paste (Linux mode, on selection) |
| **Right-click in pane** | Smart copy/paste toggle (Windows mode) |

### Tree

| Combo | Action |
|-------|--------|
| **Ctrl/Cmd+click** | Toggle into multi-selection |
| **Shift+click** | Range select (cross-folder) |
| **Arrow Up / Down** | Move focus + auto-select next/prev visible row |
| **Home / End** | Jump to first / last visible row |
| **Arrow Right / Left** | Expand / collapse folder |
| **Enter** | Connect (on a connection) - single or fan-out for multi-select |
| **Space** | Select without connecting |
| **Double-click connection** | Connect |
| **Delete** | Delete selected connection / folder (confirm modal - Enter confirms, Esc cancels) |
| **Esc** | Clear an active name filter; with none, back to the home pane |
| **Right-click** | Open context menu (positions itself to stay on-screen) |
| **Right-click empty area** | New connection / New folder at root |

The Arrow Up / Down navigation walks rendered rows (collapsed
subtrees are skipped) and wraps at the edges. The selected row is
scrolled into view automatically; sidebar scroll position is
preserved across edits / reloads.

### Multi-line paste guard

| Combo | Action |
|-------|--------|
| **Enter** / **Y** | Confirm paste |
| **Escape** | Cancel paste |

### Snippet palette

| Combo | Action |
|-------|--------|
| **Ctrl/Cmd+Shift+P** | Open / close |
| **↑ / ↓** | Navigate matches |
| **Enter** | Send highlighted snippet to active terminal |
| **Esc** | Close |
