# Quick access & shortcuts

## Quick palette (Ctrl+K)

**Ctrl+K** (or Cmd+K) opens a fuzzy-search palette across folders,
connections, dynamic-inventory entries, port-forwards and SOCKS5
bookmarks. Type to filter by name, hostname, folder path,
description, or bookmark URL.

- ↑ / ↓ - navigate matches.
- **Enter** - context-sensitive: connect to a connection, start /
  stop a tunnel, open a bookmark.
- **Esc** - close.

Connections rank slightly above folders at similar scores; tunnels
and bookmarks rank slightly below so a query that matches both a
host and a tunnel surfaces the host first. The empty query view
shows connections / dynamic entries / folders only; tunnels and
bookmarks appear once you start typing so they don't swamp the
list.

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

---

<a id="snippets"></a>


## Keyboard shortcuts

### Global

| Combo | Action |
|-------|--------|
| **Ctrl/Cmd+K** | Open Quick palette |
| **Ctrl/Cmd+Shift+P** | Open Snippet palette (fires into active terminal) |
| **Ctrl/Cmd+S** | Save the open editor (connection / folder / credential) |
| **Esc** | Close Quick palette / modal / context menu |
| **F12** | Open DevTools (development aid) |

A `?` button next to the top-nav Search opens an in-app cheat sheet
listing every shortcut and mouse gesture - same content as this
table but reachable without leaving the app.

### Terminal tab navigation

Active only while the Terminal view is showing - they don't hijack
combos elsewhere in the app.

| Combo | Action |
|-------|--------|
| **Ctrl+Tab** | Next tab (wraps around) |
| **Ctrl+Shift+Tab** | Previous tab (wraps around) |
| **Ctrl+1** … **Ctrl+8** | Jump to tab N |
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
| **Ctrl/Cmd+Shift+P** | Open / close (also a button in the pane toolbar) |
| **↑ / ↓** | Navigate matches |
| **Enter** | Send highlighted snippet to active terminal |
| **Esc** | Close |

A snippet body can carry `${var}` or `${var:default}` placeholders. When
you fire one that has them, the palette prompts for each value (defaults
pre-filled) before sending - for example
`journalctl -u ${svc} --since ${since:-1h}` asks for the unit and the
time window. Snippets with no placeholders fire immediately. The values
are typed each time and never stored.

A fresh install ships a starter set. An existing install isn't touched -
click **Load defaults** under **Settings → Snippets** to add the ones
you don't already have (duplicates are skipped). The set:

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

---

<a id="android-mobile"></a>
