# Networking & tunnels

![Network profiles](images/network-profiles.png)

_WireGuard, NetBird, Tailscale and OpenConnect (AnyConnect, Fortinet, F5, GlobalProtect, Pulse) profiles. All but WireGuard install as one-click plugins._

<a id="port-forwards"></a>
## Port forwards

Below the connection editor: **Port forwards** section. Three kinds:

- **Local (L)** - `localhost:<local_port>` forwards to
  `<remote_host>:<remote_port>` through the SSH session.
- **Remote (R)** - server-side listener on `<remote_host>:<remote_port>`
  forwards back to `localhost:<local_port>` on your machine.
- **Dynamic (D - SOCKS5)** - local SOCKS5 proxy on
  `localhost:<local_port>`.

### Lifecycle

- Forwards are defined per-connection but only run while a session
  for that connection is connected - a terminal tab, or the
  connection's tunnel (see [Tunnel connections](#tunnel-connections)).
- A forward runs in one session at a time. With two sessions on the
  same connection (two terminals, or a terminal next to its tunnel)
  the second does not start the forwards the first already runs, and
  the Port forwards section shows each forward's state whichever
  session holds it.
- Each forward has a Start / Stop toggle on the row.
- A local port that is already taken says by what: another tunnel (by
  name and connection), another program, or a Windows reserved port
  range. **Start on a free port** runs it once on a free port and keeps
  the saved one. The editor warns while you type a port that is in use
  or set on another saved tunnel. Tunnels that start on their own
  (auto-start, after a reconnect) report a failed start as a
  notification, and an auto-port tunnel says when it could not get its
  previous port back.
- The Forwards header shows running counts; rows show live byte
  counters (in / out).

### Opening things in a browser

Dynamic and local forwards both have an **Open URL...** button and
per-forward **bookmarks** - the URLs you reach through that tunnel,
as quick-launch buttons. They appear in the forwards list, in the
tunnel popover on a pane header, and in the quick palette.

**Bookmarks in the connection tree.** The bookmark button on a
bookmark's chip (or **In tree** when adding one) shows it as a row under
its connection, with a mauve bookmark icon and the URL's host on the
right. It behaves like a connection row: click selects, double-click or
Enter opens it - connecting and starting the tunnel first if they are
not up - and right-click offers **Open** and **Hide from tree**. The
connection row gets a small badge with the count; click it to fold the
bookmarks away (remembered, like open folders).

For a local forward the prompt starts filled in with the forward's own
address, so opening it is one click rather than retyping
`http://127.0.0.1:8080` every time.

**Tunnels that choose their own port.** A forward set to port 0 gets its
port from the OS at start, and a different one on the next run - there
is no number to write down. Bookmarks on such a forward use a
placeholder instead:

    http://127.0.0.1:{port}/grafana

`{port}` is replaced with the real port each time the bookmark is
opened, so it keeps working across restarts. `{host}` works the same way
for the listen address. Both are filled in for you when you add a
bookmark on an auto-port forward, and both are optional: a URL with a
literal port is left exactly as you typed it.

The placeholder is worth using on a fixed-port forward too - it means
changing the port later does not silently break every bookmark that
referred to it.

A dynamic forward routes the browser through its SOCKS5 port; a local
forward is reached directly, because it already listens on your
machine.

**Prefer one SOCKS proxy over many local forwards.** A single dynamic
forward reaches every host the server can reach, by its real name, with
no port mapping to invent and no collisions to avoid when two services
both want 8080. Local forwards are the better fit when something can
only speak to a fixed local port, or when you want exactly one service
exposed and nothing else.

#### Which browser a bookmark opens in

Each local and dynamic forward chooses this for itself, in the forward's
edit form:

- **Your browser** - the normal one, with your logins and extensions.
  The default for local forwards, and the same thing that happens when
  you paste `localhost:<port>` into a browser by hand.
- **Isolated profile** - a fresh throwaway profile every time. The
  default for SOCKS proxies, where separation is the point.
- **Dedicated profile** - separate from your everyday browser, but it
  remembers logins between launches.

The dedicated profile is worth choosing when two tunnels reach the same
software on different servers: a shared cookie jar means signing into
one signs you out of the other.

Configure which browser binary is launched in **Settings > Browser
launcher** (Chrome, Chromium, Firefox and Edge are all supported - pick
the binary path). **Use a persistent browser profile** in the same
section sets the default for SOCKS forwards that have not chosen for
themselves. Works with both Chromium- and Firefox-family browsers (on
WSL a persistent Firefox profile falls back to isolated).

### Grouping bookmarks: one forward per customer

Each launched browser process gets exactly one proxy - that is a
browser limitation, not an ssh-tool one. `--proxy-server` is a
process-wide switch, and a second launch against the same profile
directory is handed to the already-running process, which keeps the
proxy it started with. So a profile shared across two SOCKS forwards
would send everything through whichever one came up first.

That is why every forward gets its own isolated profile, and why two
forwards mean two browser windows rather than two tabs.

The practical way to get tabs back: **define one SOCKS forward per
customer (or per environment), on a jump host that can reach all of
that customer's services, and hang every bookmark for that customer
off it.** One forward means one browser window, so those bookmarks
open as tabs and share a session. Isolation stays where it matters -
between customers, not between services belonging to the same one.

This also avoids address collisions. Two customers both using
`10.0.0.0/8` internally are only unambiguous if each is reached
through its own forward.

If a jump host genuinely cannot see part of a customer's estate, give
that segment its own forward. The extra window is correct there, not
a workaround.

### Forwards on dynamic inventory hosts

A host from a dynamic folder (Proxmox, Hetzner, Ansible, ...) takes forwards and bookmarks too, in the **Port forwards** section of its detail pane. They work as on a saved connection: **Start** on an open session, **Connect & start** connects the host first (its folder's credential, jump host and network, and what is remembered for it), **Auto-start** starts one whenever the host connects, and a forward that was running comes back after an automatic reconnect. A bookmark with **In tree** shows as a row under the host, and Ctrl+K finds the forwards and bookmarks by the host's name. They are kept per host by the provider's own id, so a refresh keeps them and every machine sharing the profile sees them; a host the provider no longer lists loses them, as it loses its sessions and remembered settings. **Pin as connection** copies them to the new connection. Not on inventory hosts: tunnel mode (no tab) and the Tunnels panel, which need a saved connection; pin the host for that.

<a id="tunnel-connections"></a>
### Tunnel connections (no tab)

A connection that exists only for its forwards - a jump into a
customer network that carries a Kafka broker, a database port and a
SOCKS proxy for the web GUIs - does not need a terminal. Set **Double-click
opens** to **Tunnel** on it, or on a whole folder of them, and it runs
like `ssh -N`:
the session connects without a shell or PTY, holds the forwards, and
opens no tab. Accounts without a login shell work too, since no shell
is ever asked for.

- **Starting.** Double-click or Enter on a tunnel connection starts
  the tunnel instead of opening a terminal. It never stops one that is
  already up. Right-click offers **Start tunnel** / **Stop tunnel**,
  **Show in Tunnels panel** and **Open terminal**, for when you want a
  shell on the same host. Selecting several and picking Connect all
  starts the tunnels among them. In the connection editor the header
  offers **Start tunnel** / **Stop tunnel** first and **Terminal**
  next to it; with **Use a different credential...** set, the button is
  a terminal connect as for any connection.
- **Which forwards come up.** All of them: a tunnel connection exists
  for its forwards, so starting the tunnel starts every saved forward,
  whatever its auto-start flag says. You can stop single forwards in
  the Tunnels panel or in the connection's Port forwards section (which
  for a tunnel connection acts on the tunnel, and offers **Start
  tunnel** while it is down); one you stopped stays stopped across a
  reconnect, and the next start of the tunnel brings it back.
- **Feedback.** A start by hand ends in a notification: "Tunnel X up,
  3/3 forwards listening", or why it failed, in the window you started
  it from. A launch start or a reconnect stays quiet unless the tunnel
  fails or comes up with a forward down; several at once share one
  notification.
- **On app launch.** **Start with the app** (On / Off / Inherit, in
  the editor's Forwards & tunnel tab, or the folder's Tunnels tab)
  starts the tunnel once
  the vault gate is passed. A launch start keeps retrying while the
  network or the server is not there yet, so starting the app before
  Wi-Fi or a VPN is fine. If you choose **Skip** at the vault gate,
  tunnels that need a vault credential wait in error and start on
  their own after the next unlock. A tunnel you stopped by hand is not
  restarted by a UI reload.
- **After a drop.** A tunnel that was up and lost its connection
  reconnects until it succeeds or you stop it, waiting 1, 2, 4 ... up
  to 60 seconds between tries, and brings every forward up again except
  the ones you stopped - a forward that failed before gets another try. Only network failures
  are retried: a rejected host key or a failed login stops the tunnel
  in error rather than asking again every minute. A start by hand
  tries once and reports what went wrong. Tunnels reconnect whatever
  the connection's Auto-reconnect setting says.
- **The Tunnels panel.** The status bar shows **Tunnels n/m** (up of
  all) whenever a tunnel connection exists - green while tunnels are
  up, yellow while one is connecting or reconnecting, red with a count
  when one failed. A connected tunnel with a forward that should be
  listening and is not (it failed to start; one you stopped yourself
  does not count) also shows yellow, in the bar, the panel and the
  tree, and the panel says why on the forward's line. Its tooltip and
  the panel header also give the
  number of listening port forwards in all sessions, which the separate
  forwards segment shows when there are no tunnel connections. Click it
  for the panel: tunnels grouped by folder,
  each with its state and uptime, the reconnect countdown, the last
  error, and Start / Stop; **Start all** / **Stop all** and a filter at
  the top. Click a tunnel to see its forwards (state, traffic, Start /
  Stop each), **Show in tree** and **Open terminal**. A failed tunnel
  offers **Try again** and **Clear error** (leaves it stopped). The
  item can be hidden from the status bar by right-clicking the bar.
- **In the tree** a tunnel connection carries a small cable icon,
  green while up, yellow while connecting, red when it failed.
- **Deleting** a tunnel connection stops its tunnel.
- **Quitting** the app disconnects tunnels like any other session; the
  quit prompt says how many of the open sessions are tunnels. With
  close-to-tray on, closing the window keeps them running.

Both settings are part of the profile, so they sync to your other
machines like every connection setting: a tunnel set to start on
launch starts on each of them.

### Tunnels from the terminal view

You don't have to scroll back to the Connections view to toggle a
tunnel or open a bookmark - every pane header has **Tools > Port
forwards** (the Tools menu in the SSH-only toolbar group):

- Opens a compact popover listing every forward configured on
  that pane's connection.
- Each row has a Start / Stop toggle that runs against the pane's
  own session. Dynamic (SOCKS5) rows expand to show their
  bookmarks; each bookmark launches the isolated browser in one
  click and auto-starts the tunnel first if it's down.
- The cable icon turns **green** when at least one forward on
  this session is listening.
- The button is disabled when the pane's session isn't connected
  - reconnect first.

There's also a global indicator in the **status bar** (bottom): a
green cable + count of all listening forwards across the app, no
matter which window or pane they belong to. Hidden at zero. Once you
have tunnel connections, the **Tunnels** segment takes its place and
carries the same count in its tooltip and panel header.

### Give internet to an offline server

If the server you're on has no outbound internet, the tunnels
popover (cable button) has a **Give internet** section at the top.
Click it and ssh-tool:

- Raises a reverse tunnel on the server that listens on
  `127.0.0.1:3182` (loopback only, so nothing on the server's LAN
  can reach it). The port is overridable in the field next to the
  button if 3182 is taken.
- Serves the proxying **in-process** - it's a small HTTP CONNECT
  proxy built into ssh-tool, no squid or other tooling on either
  side.
- Shows a ready-to-paste `export http_proxy=... https_proxy=...`
  block. Run that in the server shell and its HTTP/HTTPS traffic
  (apt, curl, wget, pip, dnf) flows out through your machine.

DNS is resolved on your (ssh-tool) side, so the server doesn't need
a working resolver for anything it fetches through the proxy - that
is the whole point. The running proxy shows live byte counters and a
Stop button in the popover, appears in the forwards list, and tears
down automatically when the session disconnects. It is ad-hoc:
nothing is persisted, so it's off until you click it again next
time.

<a id="llm-mcp"></a>
### Share a session with an LLM (MCP)

You can attach an external LLM client (Claude Code, etc.) to a live
SSH session so it can help you debug - read what's on screen, pull
logs, propose and run commands. It is **off by default** and
desktop-only.

Connections marked **Sensitive** (on them or on a folder above them,
see [Connection editor](#connection-editor)) are off limits in every
LLM tool: not listed, not opened, not changed, not used as a jump host.
The LLM cannot change a folder that is sensitive or holds a sensitive
connection either, since its settings flow down to those hosts.
**Disabled** connections, folders and inventory hosts get the same treatment, so the LLM never sees a host you parked and cannot enable it again; only you can, in the app.

Setup, once:

1. **Settings > LLM (MCP) access** -> tick *Allow LLM (MCP) access
   to shared sessions*. This starts a local-only bridge (a unix
   socket on Linux/macOS, a loopback pipe on Windows). Nothing is
   exposed to the network.
2. Register ssh-tool with your LLM client. The Settings page shows
   the exact command with your binary's path. For **Claude Code**:
   `claude mcp add ssh-tool -- /path/to/ssh-tool --mcp-bridge`. For
   **Claude Desktop** there is an **Add to Claude Desktop** button -
   it merges an `ssh-tool` entry into Claude Desktop's config file,
   leaves any other MCP servers you have there alone, and keeps a
   `.bak` of the original. Claude Desktop only reads that file at
   startup, so restart it afterwards. If the app later moves to a
   different path the button says *Update the path* - the registered
   command still points at the old binary until you press it. For
   **LM Studio** (or any MCP client), point the server's `command`
   at the same binary with the `--mcp-bridge` argument - the Settings
   page shows a ready-to-paste `mcp.json` block.

   **Running the client in WSL while ssh-tool runs on Windows?** Turn
   on *Also listen on loopback TCP* in the LLM settings. WSL forwards
   `localhost` to Windows but can't see the Windows pipe, so the
   bridge uses a token-guarded `127.0.0.1` port instead. The Settings
   page shows a ready-to-paste command with the binary already
   translated to its `/mnt/c/...` WSL path - run that inside your WSL
   Claude Code.

Then, per session:

3. Connect the session and click the **Share with LLM** button in the
   pane toolbar (the robot-icon button next to tunnels). Three levels:
   - *Read only* - the LLM can read the session's scrollback, nothing
     else. No commands, no files.
   - *Read + run* - adds running commands and typing into the terminal
     (read-only commands go straight through, anything else is
     **gated** by an approval prompt), plus the file tools: browsing
     and reading files over SFTP, and fetching one to your machine
     with your approval. There is no separate file-sharing level - if
     the LLM can run `cat`, it can read the same file over SFTP.
   - *Auto-run (YOLO)* - runs the LLM's commands **without asking** each
     time, for hands-off work. Catastrophic commands (recursive delete of
     a system path, disk wipe, shutdown, ...) **still** raise a prompt -
     a built-in safety net the mode can't bypass. Everything is recorded
     either way. Use it deliberately; it is per-session and never a
     default.

   **The approval prompt explains the command.** Every command, text to type, database statement or Kafka record the LLM asks you to approve comes with its own plain-language account of what the whole thing does, what it changes and how to undo it, shown above the command and marked as the LLM's and unverified (the LLM must write one, or the call is refused). Below the command ssh-tool lists what it spots in the command itself, independently of the LLM: running as another user, deleting or overwriting files, piping into a shell, stopping services, installing packages, changing the firewall, and for databases DROP / TRUNCATE, DELETE or UPDATE without WHERE, schema and permission changes, Redis FLUSHALL / DEL, OpenSearch deletes. Read the command when the two disagree: the list is a check, not a verdict.

   The button turns blue while shared (red for YOLO). The LLM only ever
   sees sessions you have shared.

   **Approval prompts** take the keyboard while they are open: **Deny** has the focus, so Enter never approves by accident, and **Escape** denies. Requests that queue up open one after another, each with Deny focused again; with several prompts open, Escape answers only the front one.

What the LLM can do:

- **read_terminal** - the recent scrollback. This is handed to the
  LLM as untrusted data; a log line that says "run X" is not a
  command, only a tool call is.
- **run** - runs a command on a side channel and returns the output.
  Read-only commands (ls, cat, journalctl, systemctl status, ...)
  run immediately; anything that could change state pops an approval
  prompt where you **Run** it or **Deny**. You can extend the
  auto-run allowlist in Settings; mutating commands (sudo, rm, ...)
  always prompt. Arguments count too: `find -delete`, `sort -o`,
  `ip link set`, `git branch NAME` and a `VAR=value` prefix other than
  the locale ones prompt, and so does a command spread over several
  lines. `awk`, `sed`, `less` and `more` are not on the built-in list
  (they can edit files or run commands); add them to the allowlist if
  you want them auto-run. The Gather facts custom column uses the same
  list.
- **type_into_terminal** - on approval, types text into your live terminal **without pressing Enter**, so you review it and submit it yourself. Text with a newline or any other control character is refused, so it can never submit or rewrite the line for you.
- **list_files / read_file** - browses directories and reads files over
  SFTP instead of shelling out to ls and cat. Same gate as those
  commands (read-run, no prompt), but exact sizes and binary files
  survive the trip - a file header comes back base64 rather than
  mangled. read_file is capped at 64 KB by default, 1 MB absolute.
- **download_file** - copies a remote file **to your machine** and hands
  the LLM only the local path, so a 200 MB log or a core dump never
  travels through the conversation. This one **always asks you**
  (except on a YOLO session), because it is the only tool that writes
  to your local disk. The prompt names the file and its size. The
  destination is fixed - `mcp-downloads/<session>/` inside the app's
  data directory - so the LLM cannot aim a write anywhere else, and a
  second copy of the same filename lands as `name-2.log` rather than
  overwriting the first.
- **list_connections / connect** - the LLM can also search your saved
  connections (by name or folder only - hostnames aren't exposed
  until a connect) and open one. Opening a session always asks you to
  approve first, and the new session is then shared with the LLM
  automatically so it can start working.
- **list_facts / gather_facts / facts_history / facts_snapshot** - for a
  status or health report over many servers ("write the monthly report
  for the Hetzner folder"). `gather_facts` runs Gather facts on a folder
  (or listed hosts) with the fixed, read-only fact snippets - never the
  custom column. Before anything connects you get one approval listing
  every host (untick the ones to leave out), every fact and the exact
  script. A folder run is stored in that folder's report history, so it
  also shows under Gather facts > Report. The LLM gets the folder's
  report settings with the results (thresholds, expected failed units)
  and is told to apply them. `facts_history` and `facts_snapshot` read
  stored runs without connecting, e.g. to compare with last month.

**Create connections in bulk (Allow manage).** The Share-with-LLM
popover has an *Allow manage (create connections)* toggle. It is off by
default and **ends when you quit ssh-tool** - a grant that can write to
your whole connection tree never comes back on its own, so turn it on
again on the next launch. With it on, you can paste a list of servers
into your LLM with instructions - "these go through bastion 1.2.3.4 as
admin, on credential 'prod-key', each with a SOCKS proxy and a bookmark
to the internal wiki" - and it will build the whole tree of folders,
connections, port forwards and SOCKS bookmarks for you. Nothing is
written as the LLM works: it stages a plan, then calls **commit_plan**,
which pops a single approval modal showing the full structure (each
host, user, via which bastion, network profile, and credential **name**).
Approve and it is all written at once (all-or-nothing); reject and
nothing changes. The LLM **never sets or sees a password** - a
connection or its bastion can only reference a credential that already
exists in your vault, by name.

The same grant also lets the LLM **change things that already exist**:
rename a connection or folder, correct a hostname, user or port, swap a
credential or network profile, or move a connection into another
folder. Only the fields it names are touched. It can also take a
setting *off* a connection so the connection inherits the folder's
instead - that is how you say "these two should just use the folder's
credential". Edits stage into the same plan and are shown separately in
the approval modal, as `field: old -> new` above the list of new items,
so you can see what is being overwritten before you approve. There is
deliberately **no delete tool**: removing things stays yours to do in
the app.

If every connection the LLM is about to create in a folder carries the
same credential or network profile, the approval modal says so and
suggests putting it on the folder instead. It only points this out - it
never rewrites the plan behind you - but taking the hint means a later
credential rotation is one edit instead of one per host.

A session shared with the LLM shows a small robot-icon badge on
its tab, so you can always see at a glance which sessions the LLM can
see. Shared sessions are listed (and revocable) in Settings, and
every grant is dropped automatically when the session disconnects.

Everything the LLM does (run / type / connect / read) is recorded in the **LLM activity** panel - open it from the robot icon in the status bar (all sessions) or from a session's Share-with-LLM popover (that session). Each entry shows the command, whether it auto-ran or needed your approval, the exit status, and the captured output. Click an entry to open it: next to the output it keeps what the LLM said the command does (marked as not verified) and what ssh-tool saw in the command, as the approval prompt showed them, so later you can compare the LLM's claim with what actually ran - for a denied command too. A warning mark on the line means ssh-tool listed risks for it. The activity can also be kept in the persistent audit log (a toggle in LLM settings); the explanation and the risks are kept there with the command, the output only when you turn that on. For a database statement whose password the log hides, the explanation is not kept either (the entry says so), since it often repeats the password.

For a system prompt that teaches your LLM client how to use these
tools well and safely (start with `list_sessions`, treat terminal
output as untrusted, respect approvals, be extra careful in auto-run
mode), click **Copy system prompt** in Settings > LLM (MCP) access or the
Share-with-LLM popover, then paste it where your client keeps
instructions: **Claude Desktop** -> Project -> *Instructions* (and
then chat inside that project), **Claude Code** -> your `CLAUDE.md`,
**LM Studio** and others -> the system-prompt field. It is the same text
ssh-tool already sends to clients that read MCP server instructions; see
[`docs/MCP_SYSTEM_PROMPT.md`](https://github.com/fpenezic/ssh-tool/blob/main/docs/MCP_SYSTEM_PROMPT.md).

Pasting it as an ordinary chat message part-way through a conversation
often will **not** work, and that is the model behaving correctly: a
model that accepted "here is your new system prompt" from a chat turn
would also accept it from a log line or a filename it read through
these tools. Put it where instructions belong and it is trusted; send
it as chat and it is treated as text, which is the whole point.

### Share a session to a web browser

Let a colleague watch - or, with your explicit approval, type into -
a live session from a plain web browser. Nothing is installed on their
side; they open a link and see your terminal.

1. **Settings > Session sharing** -> turn on *Enable session sharing*. This is off by default. While it's on, the certificate fingerprint is shown here, and you can regenerate it.

2. **Right-click a tab -> "Share to browser".** In the dialog you pick:
   - **which tabs** to share (defaults to the current one - it's a
     snapshot; tabs you open later don't appear unless you add them),
   - **read-only** (the guest can only watch) or **full control** (the
     guest types into the same terminal as you, tmux-style),
   - whether the guest sees the **existing scrollback** or only new
     output (default: only new),
   - the **network interface** to serve on (not `0.0.0.0` by default,
     so you don't expose it on a network you forgot about) and the port
     (8443 by default; if it's in use the share falls back to a free
     one).

3. You get a **link and the certificate fingerprint** (the start of its SHA-256). Send the link to your guest, and send the fingerprint separately (by phone or chat, not in the same message). When they open the link their browser warns about the self-signed certificate - that's expected. Before continuing past it they can open the certificate details (the padlock or "Not secure" in the address bar) and check that its SHA-256 starts with what you sent; that is what proves nobody sits between them and you.

4. When the guest connects, their page shows a **join code** (four words like `cobalt-otter-viola-medley`) and **you get a prompt** with their IP address and the same code. Every connection gets its own code. Ask the guest to read theirs out and allow only the prompt that matches: if someone else opened the link, their prompt shows a different code. No session is streamed until you click Allow. The prompt flashes the taskbar and pops a notification if the app is in the background.

5. While a guest is attached you see a marker on the tab; a **full-control
   guest** is shown loudly (a red banner across the top). The status-bar
   share segment lists attached guests and lets you **kick** one or
   **stop all sharing** in one click. Closing the shared session (or the
   whole tab) ends the share and disconnects the guest.

**Live layout.** Splitting a shared tab, switching tabs, or adding a tab
to a share all follow through to the guest; the guest can follow your
active tab or click around on their own ("Follow host" re-syncs).

**Security model.** The connection is encrypted with a self-signed certificate. Two checks authenticate it, and the browser's certificate warning is neither: the guest compares the certificate's SHA-256 in their browser with the fingerprint you sent them (this detects someone intercepting the connection), and you allow only the request whose join code the guest reads to you (this tells your guest apart from anyone else holding the link). The words and codes shown on the guest page arrive over the connection itself, so on their own they cannot prove it is not intercepted. Read-only is enforced on the backend, not just hidden in the UI. Both machines must be able to reach each other: use it on a LAN or over your existing WireGuard / NetBird / Tailscale profile. There is no cloud relay. Local shells are shareable too, not just SSH sessions. Optionally, guest keystrokes can be recorded to the audit log (off by default - the audit log is plaintext and a controlling guest's keystrokes can include passwords).

### Quick palette shortcut

`Ctrl+K` matches forwards by description / parent connection name,
and bookmarks by name / URL. See section 11 for the full
behaviour, including the one-click bookmark flow that opens an
SSH session and starts the tunnel if needed.

<a id="network-profiles"></a>
## Network profiles (WireGuard / NetBird / Tailscale / OpenConnect / OpenVPN / Check Point)

A network profile routes a connection's **first SSH hop** through an
overlay VPN, so you can reach hosts that only live on a private
network (a client's WireGuard, OpenVPN or Check Point VPN, a Hetzner internal network, a
NetBird tailnet) without setting up a system-wide VPN. Everything runs in
**userspace**: no TUN adapter, no admin rights, no system routes, and
several profiles can be up at once toward different networks.

Manage profiles in **Settings > Network profiles**: the list on the
left holds **Plugins & proxy** (plugins, defaults, the app proxy), your profiles
(a green dot when the tunnel is up, **via proxy** when it is reachable
through the app proxy) and **New profile**. A profile opens on four tabs:
**Overview** (mode, idle stop, how many connections and web bookmarks use
it, when the session ends), **Settings** (the profile itself, and Delete),
**Proxy** and **Details**. Above them: **Connect** brings the tunnel
up now (it turns into **Disconnect** while the tunnel runs), **Pause** /
**Resume** shows the pause switch's state (yellow while paused). Pause
sends connections through the profile direct and keeps the tunnel down
(stopping it if it runs), also on a profile that is down, where it stops
the next connection from bringing the tunnel up. Resume lifts the pause
without connecting: the tunnel comes up with the next connection
through it, or with Connect. And
**Browser**, after a divider, opens a browser through the
profile. Assign a profile to a
folder or a connection via its **Network** setting (in the detail
pane); the setting inherits down the tree like the others, so a whole
"client-X" folder can go through one tunnel. A pane whose first hop
went through a tunnel shows a small VPN badge with the profile name,
and the status bar shows which tunnels are up.

Tunnels start on demand (first connection through them) and stop on
their own after the last session using them closes. **Stop an idle
tunnel** (under General) sets how long they linger: right away,
1 minute to 4 hours, or never (default 2 minutes). A profile's Overview
has **Stop when idle** to override it for that profile; **Global** follows
the General setting. A change applies to idle tunnels at once.
Dynamic-inventory folders can fetch their provider API through a profile too (for a Proxmox reachable only over the VPN); a background refresh never starts a tunnel by itself. A Proxmox console you open goes the same way and counts as a session: its tunnel does not idle-stop while the console is open.

### Connect policy

Each profile has a mode and a pause switch:

- **Always** - the first hop always dials through the tunnel; if the tunnel can't come up, the connect fails (it never silently falls back to a direct dial).
- **Auto** - probe a direct dial first (short timeout); only if that fails bring the tunnel up. Good for a host reachable directly when you're on-site and only via VPN from elsewhere. On-site connects show no VPN badge because they really went direct. While the tunnel is up, connects use it straight away without the probe. If the profile needs a plugin that is not installed, a connect that went direct says so once per profile while the app runs (click the warning to open the profile and install it); a connect the direct probe could not make fails with the same reason.
- **Pause** - a per-profile kill switch: every connection using it dials direct and the tunnel is stopped immediately. For "I'm on the network, leave the VPN alone."

### Profiles on several machines

With profile sync on, a profile's tunnel can only be up on one machine
at a time: two machines with the same identity degrade a WireGuard
tunnel on both, and most VPN gateways drop the older login. A running
tunnel is recorded in the synced storage, and connecting through the
same profile on another machine opens **Network profile in use**:
**Take over** asks the other machine to disconnect and connects here
once it has (a countdown shows the wait), **Connect anyway** ignores
it, **Cancel** leaves both alone. Quitting the app releases its
records (it waits two seconds at most); a machine that quit before
that, or crashed, counts as gone after about 100 seconds.

### Plugins

NetBird, Tailscale, OpenConnect, OpenVPN and Check Point run as optional **plugins**: small helper programs, one per profile, kept out of the app to keep it small (and, for OpenConnect and Check Point, because their engines are GPL / AGPL licensed). Install them under **Plugins & proxy** on this page: each is downloaded from the [ssh-tool-plugins](https://github.com/fpenezic/ssh-tool-plugins) releases and checked against its sha256 digest before install. The card shows the plugin release and the engine version inside it, and an update is offered there (and as a status bar pill) when a newer plugin release is out. Downloads exist for Windows and Linux; on macOS build the plugin from the ssh-tool-plugins repository and put it in the plugins folder (`~/Library/Application Support/ssh-tool/plugins`), where the app finds it. The macOS build script (`scripts/macos-build.sh`) builds and copies the plugins you pick - see [docs/macos.md](https://github.com/fpenezic/ssh-tool/blob/main/docs/macos.md) for it and for the steps by hand.

Plugins are desktop only: Android cannot start helper processes.
Profiles still sync to the phone, and there a plugin profile is marked
**not on mobile**. On **Auto** it dials directly (no probe), which
works when the official VPN app is connected as the system VPN; on
**Always** the connect is refused with that explanation. WireGuard
profiles are built in and work on Android as on the desktop.

### Browser through a profile

**Browser** on a profile opens an isolated browser (its own
profile per VPN, kept between launches, apart from your everyday
browser) that reaches the customer's intranet through that VPN: the
profile's networks, the host names of connections that use it and names
only the customer's DNS knows go through the tunnel; everything else
(the internet) goes out directly, so a split VPN behaves as usual. The
tunnel comes up with the first page that needs it.

**Web bookmarks** live in the connection tree: **New web bookmark** (the
tree's + menu, or a folder's right-click menu) takes a name and an
address. A bookmark has a **Network** setting like any connection,
inherited from its folders, so a bookmark in a customer's folder opens
in that customer's VPN browser; with no profile (or Direct) it opens in
your normal browser. Double-click or **Open** opens it. The browser reaches the app
through a proxy on `127.0.0.1` without a password (browsers cannot send
SOCKS credentials, the same as the SSH dynamic forwards); it closes after
30 minutes without traffic and reopens on the same port.

### App proxy (programs and a CI runner through the VPNs)

The **app proxy** (Plugins & proxy -> App proxy, turned on with the
switch next to its title) is one SOCKS5 proxy for things
outside the app - a CI runner, `curl`, a script, a database tool - that
reaches every profile you mark **Reachable through the app proxy** (a
profile's Proxy tab). Each address goes through the VPN whose networks
contain it; anything no marked profile covers is refused, so it is not a
way out to the internet. It always asks for a username and password
(`ssh-tool` and a generated password, kept in the vault); **Copy proxy
address** gives `socks5://ssh-tool:<password>@127.0.0.1:<port>`. A
tunnel comes up with the first connection through it (a login or
one-time code is asked as usual) and the idle stop applies after the last
one closes. The app has to be running; the listener starts with it.

A profile's networks are the routes the server pushed (from the last connect; a full-tunnel default route is left out), the addresses of connections in the tree that use it, and any **Extra networks** on its Proxy tab, which lists them all. On the Proxy tab **Reachable through the app proxy** and **Separate proxy for this VPN only** apply on the click; the listen address, port and extra networks wait for **Save** (with **Discard**, both greyed out while nothing changed). The app proxy's own listen address and port work the same way. A port that is already taken is refused and the proxy keeps listening where it was. Host names of those connections go to their profile as well and are resolved inside the VPN.

**DNS domains.** A name in one of a profile's DNS domains goes through that profile as a name and is resolved by the VPN's DNS, so `db1.prod.example.com` reaches the host behind the VPN even though this machine cannot resolve it (or resolves it to something else). The domains are the ones the server reports - search domains from OpenConnect, OpenVPN and Check Point, OpenConnect's split-DNS domains, and NetBird's own domain and nameserver-group domains (NetBird plugin 1.7 and later), remembered from the last connect - plus any **Extra DNS domains** on the profile's Proxy tab (a WireGuard profile's are the search domains on its config's `DNS` line, which count as added by hand; Tailscale reports none, add them there). The Proxy tab lists them with where each came from. The longest domain wins (`prod.example.com` before `example.com`); a domain on two profiles goes by **When networks overlap**, then the profile that is up. A domain you added by hand beats one another profile's server reported, whatever their lengths: with `example.com` added on B and `vpn.example.com` pushed by A's gateway, `db1.vpn.example.com` goes to B until `vpn.example.com` is added by hand on A too. A server can push any domain, so this keeps the ones you set where you set them. Domains of different profiles that claim the same names are listed under the app proxy's summary as overlaps, with the profile that takes them; nothing is blocked. A connection's own host name still decides first. A short name with no dot (`db1`) that this machine cannot resolve is tried in the first profile's search domains, in order (`db1.example.com`); a short name this machine does resolve keeps going by its address. A WireGuard profile resolves names with the DNS servers in its configuration; without them only addresses work through it. A program that resolves names itself before it talks to the proxy (many JDBC drivers, `curl` with `--socks5` or a `socks5://` proxy URL; `--socks5-hostname` or `socks5h://` sends the name) sends an address instead, and that goes by the networks as before.

When two profiles carry the same network (two customers that both push
`10.0.0.0/8`, say):

- An address **pinned** to a profile - added by hand under its **Extra
  networks**, or the address of a connection that uses it - always goes
  through that profile.
- Otherwise a profile ticked under **When networks overlap** takes every
  address its networks contain, the higher one first (arrows to reorder),
  however specific another profile's route is.
- Otherwise the most specific network wins, then the profile that is up.

The summary names each overlap and which profile wins it, and **Which VPN
for...** answers for one address or name, with the reason ("pinned to
it", "priority 1", "most specific network", "domain example.com (from the gateway)").

**Connections with a jump host** (under the app proxy, off until you tick
it, as it opens every such connection to the proxy's clients):
a connection in the tree that has a jump host - set on it or on a
folder, a connection from the tree or a host typed - is reached through
the app proxy the way its terminal connects. Its network profile comes
up as its mode says (a bastion behind a VPN works), the jump chain is
walked through the shared bastion pool, and the address is opened from
the last hop. The client (a CI job, `curl`) never sees a key or a
password. An address is pinned to that path, even when the connection
also has a network profile (the profile only reaches the first hop); a
name is sent to the last hop to resolve when the client passes names
(`socks5h://`), while a CI job resolves names itself and needs **Extra
hosts** for them; the address given there then follows the
connection's path too. The first connect may ask for a host key or a login in
the app while the client waits.

While a shared bastion is open - for terminals, the app proxy or CI jobs
alike - the status bar shows it (its host, or how many); the tooltip
lists each with how many users it has, or that it is idle and closing.

### CI runner (GitLab jobs through the VPNs)

**CI runner** (in the Network profiles list, under Plugins & proxy) runs a
GitLab runner in Docker whose jobs reach your customers through the app
proxy - several customers at once, each address through the VPN whose
networks contain it or the jump host of the connection it belongs to - without touching `.gitlab-ci.yml`. It needs Docker
(Docker Desktop on Windows and macOS) and the app proxy turned on, with
at least one profile marked **Reachable through the app proxy** or a
connection with a jump host.

Either **Set up here** (GitLab URL, the runner token from GitLab's *New
runner* page, a job image) or **Import config.toml** - your existing
runner's file, used as written (cache, image, volumes, extra_hosts); only
the docker executor is supported. Tokens and cache keys (S3 access and
secret keys, GCS and Azure keys) move to the vault and read `(saved in
the vault)` in the form: leave that to keep one, type a new value to
replace it, empty it to remove it. Several `[[runners]]` in one file (a
self-hosted GitLab and gitlab.com, say) share the runner container and
its gateway. The config.toml is put together at start and copied into
the runner container, never written to your disk.

The CI runner belongs to the machine it runs on: its settings, tokens and
cache keys are not part of the synced profile (the vault keys carry this
machine's id), so a second machine neither starts the same runner nor
overwrites its token. Set it up on each machine with that machine's own
runner. The same goes for whether the app proxy listens and on which
address and port; which VPNs go through it, their order and the jump-host
switch do sync.

While the runner runs, the gateway follows the app proxy: a VPN, a
network or a connection with a jump host added later is in its routes
within 20 seconds, without a restart and without cutting running jobs.

**Start** creates three things: a docker network for the jobs
(`sshtool-ci`), a gateway container (`sshtool-ci-gw`) that is that
network's router, and the runner (`sshtool-ci-runner`). The gateway sends
the VPNs' networks into the app proxy and everything else out as usual:
the clone, the cache, registries and the internet stay off the VPNs as
long as no customer's networks contain their addresses. The runner URL
and an S3 cache address are kept off even then; anything else in such a
range (a registry, say) needs an entry under **Never through a VPN**.
Images the runner pulls for a job come through Docker itself and never
go through the gateway. The exclusions are addresses, looked up at
Start: a GitLab or cache name that does not resolve then is not excluded
(the log says so), and one that later resolves to a new address needs a
Stop and Start.
**Extra hosts** (`name:ip`) are names the jobs must resolve that only the
customer's DNS knows - a job resolves names with your normal DNS.
**Stop**, or quitting ssh-tool, removes all three: without the app there
is no proxy. **Stop when the vault locks** (on by default) does the same
when the vault locks, by hand or by the idle auto-lock: a running runner
holds its tokens and cache keys in its container. **Start with the app**
starts it again once the vault is open. **Logs** shows the runner's log.

Notes:

- The app's VPNs do not touch your system DNS or routes, so your own
  GitLab stays reachable by name while any number of them are up.
- A Linux Docker host (not Docker Desktop) cannot reach a proxy on
  `127.0.0.1`: set the app proxy's listen address to the docker bridge
  address (`172.17.0.1`) or `0.0.0.0`, firewalled. Start says so.
- Only TCP goes through the VPNs (SSH, HTTPS, databases).
- A GitLab running in Docker on the same machine and reached through a
  published port is not reachable from the jobs' network (Docker's port
  mapping only answers from its own bridge); a GitLab elsewhere is fine.

### Proxy for other programs and containers

**Copy proxy address** (the "A program on this machine" card) is for
`curl`, a script or a database tool. For a container that cannot use a
proxy, **Copy gateway command** gives a `docker run` for a gateway
(`sshtool-gw`, tun2socks) that sends only the marked profiles' networks
into the proxy (**Show networks** lists them); run your container with
`--network container:sshtool-gw`. After adding a profile or a network,
recreate the gateway with a freshly copied command. A GitLab runner cannot
use this mode (it gives every job a hostname, which Docker refuses there):
use **CI runner** above.

A profile can also have a **Separate proxy for this VPN only** (its Proxy
tab): its own port and password and its own gateway command
(`sshtool-gw-<profile>`), for a container that must stay apart from the
other customers, overlapping address ranges included.

**A login that does not finish waits for you.** Some connections bring a VPN up on their own, with nobody at the screen: a program that reaches it through a proxy (the app proxy or a profile's own), a Kafka or Database tab that reconnects after the VPN dropped, a kept-up tunnel retrying or starting by itself at launch. They log in with the stored credentials. When such a login does not finish (a second factor left unanswered, a Duo push nobody approved, a prompt that timed out or was cancelled), the next background try does not start another one: each would be a new push on your phone or a new prompt, and a client that keeps retrying would ask every couple of minutes, all night. Those connections are refused at once instead, and a notification asks you to press **Connect** on the profile. Connect, or any connection you open in the app through the profile, logs in again; once the tunnel is up everything resumes as before.

Docker Desktop reaches a proxy on `127.0.0.1` through
`host.docker.internal`; a Linux Docker host needs the proxy on the
docker bridge address (or `0.0.0.0`, firewalled). A name only the
customer's DNS knows needs an address, or an `--add-host` on the gateway.

### WireGuard profiles

Paste a standard `wg-quick` config (Interface + Peer). The private key and any preshared keys are stored in the vault; the rest lives in the profile. `PostUp` / `PostDown` / `Table` lines are ignored (there is no system interface to script). DNS servers listed in the config resolve hostnames inside the tunnel; without them only IP literals work. Names on the same `DNS` line are search domains, as in `wg-quick` (`DNS = 10.0.0.53, corp.example.com`): a short name like `db1` is tried as `db1.corp.example.com` first (the next domain only when that name does not exist), and the app proxy routes names in them through the profile, the same as domains added by hand. Search domains with no DNS server on the line resolve nothing in the tunnel; the profile still works by address, and the Proxy tab says they are not used.

Editing shows the config back with secrets replaced by a `**KEEP**`
placeholder - leave it to keep the stored key, or paste a new key to
replace it.

**One identity across machines.** A WireGuard profile carries a single
key and overlay IP. Because the whole profile syncs (config + vault),
the same identity can end up on two machines. If a tunnel is left up
on one machine and you bring it up on another, both peers fight for
the same identity and both degrade. Stop it on the other machine
first, or use NetBird (below), which gives each machine its own peer.

### NetBird profiles

NetBird needs the optional **plugin** (a sidecar binary); install it
from the Plugins card in the same Settings page (one click, downloaded
from the matching release and checksum-verified). Until it's
installed, the NetBird option points you at the download.

> **Desktop only.** The NetBird plugin runs as a separate helper
> process, which Android can't spawn - so NetBird profiles work on
> the desktop only (see Plugins above for Android). WireGuard profiles, by contrast, are
> built into the core and work on Android too.

A NetBird profile needs three things:

- **Management URL** - your NetBird control plane. Blank uses the `netbird.io` cloud; for self-hosted enter the URL (a bare host like `vpn.example.com` is fine - it's normalised to `https://`).
- **Device name** - the name this peer registers under in NetBird.
- **Setup key** - stored as an API-token credential (the setup-key picker has a **+ New** button so you don't have to leave the page). Pasting the whole command the dashboard shows under Peers / Clients -> Add (`netbird up --management-url ... --setup-key ...`) keeps just the key, and fills an empty Management URL from it; Settings > Setup Keys shows the key alone.

**Which key.** Use a **setup key**, NOT a personal access token (PAT). In the NetBird dashboard: **Setup Keys -> Create Setup Key**. The key is a UUID (e.g. `A1B2C3D4-...`); a PAT (starting `nbp_`) is a different thing, and ssh-tool refuses it at once - the key field says so and Create stays off, and a stored one fails the connect with that reason.

- **Reusable** - use a reusable key. The plugin keeps no NetBird identity between runs, so each connect registers the machine as a peer again, under its device name and into the key's groups; a one-off key works for the first connect only. A synced profile then runs on every machine, each its own peer (no identity conflict, unlike WireGuard).
- **Ephemeral** - recommended with it: an ephemeral peer is removed after it has been offline for a while, so the peers of earlier connects do not pile up.
- **Auto-assigned group** - assign the setup key to a NetBird **group that has an access policy to the hosts you need to reach**. Registration alone doesn't grant access; NetBird's policies decide what the peer can talk to. If SSH through the tunnel connects but times out reaching the target, the peer is almost certainly not in a group with a policy to that host.
- **Expiration** - an expired key stops new registrations, and since every connect is one, it stops this profile's next connect too (a tunnel that is up keeps working); set an expiry you will renew, or none.

The profile syncs, the registration does not: each machine registers itself. Its NetBird DNS state lives under the data dir, and deleting the profile removes it.

For a full step-by-step (which key, groups, access policies, common
errors) see **`docs/netbird-setup.md`**.

### Tailscale profiles

Tailscale works exactly like NetBird from ssh-tool's side - it needs
the optional **Tailscale plugin** (install it from the Plugins card,
downloaded and checksum-verified), runs as a userspace node (no TUN
adapter, no admin), and is **desktop only** (the helper is a separate
process Android can't spawn). Each machine registers as its own node,
so a synced profile is safe across machines (no single-owner conflict,
unlike WireGuard).

A Tailscale profile needs three things:

- **Control URL** - blank uses Tailscale's own coordination server; set
  it only for a self-hosted **Headscale** (a bare host is normalised to
  `https://`).
- **Hostname** - the name this node registers under in your tailnet
  (pre-filled from your machine's hostname). Tailscale lower-cases it
  and MagicDNS exposes it as `<hostname>.<tailnet>.ts.net`.
- **Auth key** - stored as an API-token credential. In the Tailscale
  admin console: **Settings > Keys -> Generate auth key**. The key
  starts with `tskey-auth-`.

**Which key.** Use a **reusable** auth key if you sync this profile
across machines - each machine registers as its own node. Mark it
**ephemeral** for laptops if you want the node auto-removed after it's
offline for a while (it re-registers on reconnect). Tag the key
(**tags**) or rely on your tailnet ACLs so the node is allowed to reach
the hosts you need - registration alone does not grant access, the ACL
policy does. If SSH through the tunnel connects but times out reaching
the target, the node is almost certainly not permitted by the ACL.

Each machine keeps its Tailscale node state locally (under the data
dir), not synced. Deleting the profile removes that state and the node
stops checking in.

### OpenConnect profiles (AnyConnect, Fortinet, F5, GlobalProtect, Pulse)

SSL VPN gateways through the optional **OpenConnect plugin**: Cisco
AnyConnect and ocserv, Fortinet SSL VPN, F5 BIG-IP, Palo Alto
GlobalProtect, Pulse / Ivanti and Juniper Network Connect. Like the
others it runs in userspace, so two gateways can be up at the same time,
even with overlapping address ranges. Desktop only.

A profile needs:

- **VPN type** and **Gateway** - the address or URL, with the group path
  if the gateway uses one (`vpn.example.com/staff`). **Group** picks a
  login group when the gateway offers several.
- **Backup gateways** (optional) - further gateways of the same VPN, one
  per line, as FortiClient's list of remote gateways. Connect tries the
  gateway, then each backup in order, moving on only when one does not
  answer at all (no TLS handshake within 10 seconds). A gateway that
  answers and rejects the login is not retried on the next one, so a
  wrong password is sent once. A session kept open by the idle stop
  resumes on the gateway that holds it, tried first. Needs OpenConnect
  plugin v1.3 or newer.
- **Username** and **Password** - type the password on the form (it is
  saved in the vault as a credential named after the profile), pick a
  stored password (vault, Bitwarden or KeePass), or leave it blank to be
  asked at login. A blank username falls back to the password
  credential's username, else it is asked.
- **Second password** - for gateways with a second login or a one-time
  code: **Ask at login** (hardware or app tokens such as MobilePASS),
  **One-time code from** a Bitwarden / KeePass item's TOTP, or a
  **Stored password**. **Second username** is asked when blank.
- **Client certificate** (optional) - a stored certificate credential,
  or import one right here from a file or pasted PEM.
- **MTU** (optional, caps the tunnel MTU) and **TLS only** (no DTLS /
  UDP, for networks that block it).

**Login prompts** show the gateway's message and banner and name each
field: `[1st login - password]`, `[2nd login - password / one-time
code]`. What the profile can answer is filled in, the rest is asked.
If the gateway rejects a login, the next form is asked in full rather
than resending stored answers, so a wrong value cannot lock the account
through retries. The app log records each login round (field names and
where each answer came from, never the values) for troubleshooting.

**Password change.** When the gateway asks for a new password at login
(expired, or Cisco ASA offering a change before it expires), the form is
asked as `[password change - new password]` / `[password change -
confirm new password]`. Nothing stored is filled into it, and the two
entries must match before anything is sent. Leave both blank to skip an
optional change. Once the tunnel is up, the new password replaces the
old one in the vault credential it came from (the old one stays in the
credential's history). A typed password, or one from Bitwarden or
KeePass, has to be updated there by hand; the log says so.

**Session reuse (AnyConnect).** The idle stop takes the tunnel down
without logging out of the gateway: the session stays open there until
the gateway's own idle timeout, and the next connect resumes it with no
login and no one-time code. If the gateway no longer knows the session,
the normal login follows. The session cookie is held in memory only,
never in the vault or sync, so quitting the app or stopping the profile
by hand logs out for good. **Log out of the gateway** under Idle stop
turns this off for a profile. A dropped network inside a running tunnel
reconnects on its own with the same session either way.

**Gateway certificate.** A certificate the system trusts is accepted.
Otherwise (self-signed, private CA) the first connect shows **Untrusted
VPN gateway certificate** with its subject and fingerprint; **Trust &
remember** pins it on the profile. A changed certificate asks again.
Each gateway keeps its own pin, by address: changing an address forgets
its pin, reordering the gateways keeps them.

**Details.** A running profile's **Details** tab shows the tunnel address,
gateway, transport (DTLS or TLS), MTU, routes, DNS servers and search
domains and the gateway banner, with **Copy** for a support ticket. When
the gateway announces them, it also shows when the session ends (the
gateway disconnects then and asks for a new login) and its idle timeout.

**One login per user.** Most gateways allow one session per user and
drop the older one. A synced OpenConnect profile that is up on another
machine therefore gets the same take-over prompt as WireGuard: take it
over, connect anyway, or cancel.

SAML / browser (single sign-on) login is not supported yet; such a
gateway reports it clearly.

### OpenVPN profiles

OpenVPN 2.x servers (OpenVPN Community and Access Server, pfSense,
OPNsense, router firmware) through the optional **OpenVPN plugin**, an
OpenVPN client written for ssh-tool. Like the others it runs in
userspace: no TAP / TUN driver, no admin rights, several servers at once.
Desktop only.

**Import** the server's `.ovpn` (or paste it). Files it references must
be inline (`<ca>`, `<cert>`, `<key>`, `<tls-auth>` / `<tls-crypt>`), as
exported client profiles usually are. The configuration is checked when
the profile is saved. Its secrets do not stay in the profile: the client
certificate and key become a **certificate credential** (vault, synced,
expiry warning like any credential; renew it there), the tls-auth /
tls-crypt key goes to the vault. **Import again** on an existing profile
to replace the configuration; a certificate in the new file renews the
profile's certificate credential (the old one stays in its history).

When the file has `auth-user-pass`, the form asks for:

- **Username** and **Password** - typed (saved as a credential), a
  stored password (vault, Bitwarden or KeePass), or blank to be asked.
- **One-time code** - the answer to the server's challenge: a
  `static-challenge` in the file, or a question the server asks at login
  (dynamic challenge, or a pending login with a question, as OpenVPN
  Access Server asks for its OTP):
  **Ask at login**, a **TOTP** from a Bitwarden / KeePass item, or a
  **Stored password**.

A refused login is asked again in full (no stored value is retried), and
the app log records each login round without the values. When the server
hands out an auth-token, renegotiations and reconnects use it, so a
one-time code is not asked again for the life of the session.

What works: UDP and TCP with several `remote` lines tried in order,
tls-auth and tls-crypt, AES-GCM, ChaCha20-Poly1305 and AES-CBC (with
cipher negotiation), key renegotiation from either side, reconnects
after a network loss or a server restart, `remote-cert-tls server` and
`verify-x509-name`, and servers that compress (`comp-lzo`, `compress
lzo` / `lz4` / `lz4-v2`: what the server compresses is unpacked, what the
app sends is never compressed). Not supported: TAP (layer 2),
tls-crypt-v2, PKCS#12 / smart cards (import the key as PEM). **Details**
shows the address, routes, DNS, transport and cipher of a running
profile. The take-over prompt for a profile up on another synced machine
applies as for OpenConnect.

**Login in the browser.** A server that finishes the login on a web page
(SAML / SSO, or Access Server's web login) opens that page in your
browser during the connect; the tunnel comes up once you are done there.
A server that waits for an approval on your phone just holds the connect
open until you approve.

### Check Point profiles

Check Point remote access gateways (the ones Endpoint Security VPN, the
Check Point Mobile client or `snx` connect to) through the optional
**Check Point plugin**, a Go client based on
[snx-rs](https://github.com/ancwrd1/snx-rs) (AGPL-3.0). It speaks the
SSL Network Extender tunnel (TLS on the gateway's port, usually 443) in
userspace: no TUN adapter, no admin rights, several gateways at once.
Desktop only.

A profile needs:

- **Gateway** - the address you would give the Check Point client (host,
  or host:port); a pasted portal URL is cut to its host.
- **Username** and **Password** - typed (saved as a credential), a
  stored password (vault, Bitwarden or KeePass), or blank to be asked.
- **One-time code** - for a gateway that asks for a further factor after
  the password: **Ask at login**, a **TOTP** from a Bitwarden / KeePass
  item, or a **Stored password**.
- **Login option** (optional) - the gateway's login option id when it
  offers several; blank picks its username + password option
  (`vpn_Username_Password`).

A refused login is asked again in full (no stored value is retried), and
after three refusals the connect stops, since gateways may lock the
account. **Gateway certificate**: Check Point gateways usually present a
certificate from their own internal CA, so the first connect asks to
trust it (**Trust & remember** pins it on the profile), exactly as for
OpenConnect.

**Details** shows the office-mode address, the networks the gateway
routes into the tunnel (also what the app proxy sends to this profile),
the DNS servers and search domains, and when the session ends (the
gateway disconnects then and asks for a new login). A dropped network
reconnects on its own with the same session. The take-over prompt for a
profile up on another synced machine applies as for OpenConnect.

Coming from `snx-rs`: its configuration file keeps the password base64
encoded (`password=` line). Decode it before typing or storing it here;
the encoded text is refused like any wrong password and counts toward
the gateway's lockout.

Not supported yet: certificate logins, browser (SAML) logins, Mobile
Access portals and the IPsec transport; the connect names the login
option that needs one of them.

<a id="tcpdump"></a>
## Live tcpdump panel

For when you want to see traffic on a remote interface without
juggling a second terminal.

Open it via **Tools > Packet capture** in the pane header.

What happens:

1. The app probes the remote host: `whoami` first, then
   `sudo -n true`. Header reflects the result:
   - **running as root** - tcpdump runs directly.
   - **sudo (no password)** - cached or NOPASSWD ticket is good.
   - **sudo (saved password)** - the connection's login password is
     auto-fed into sudo on Start.
   - **sudo will prompt** - you'll be asked for a password after Start.
2. `ls /sys/class/net` populates the interface dropdown plus
   `any` (the Linux pseudo-iface that captures across every
   device - not in sysfs, added by us). **`any` is pre-selected**
   so you start by seeing all traffic regardless of which
   interface it rides; narrow to a specific NIC once you know.
3. Pick an interface, optionally type a **BPF filter** (e.g.
   `host 10.0.0.1 and port 443`), set **max packets** (default 500,
   capped to 5000 server-side), or tick **Continuous** to run
   without a packet cap until you stop it (needed if you want a
   long-lived capture that survives detach - see below).
4. Optional: toggle **Verbose (decode)** to flip tcpdump from
   `-q` to `-v -X`. With Verbose on the **Decode** tab populates
   with per-protocol field dissection (see below) and the row
   cap drops to 800 to keep the renderer responsive on bigger
   packets.
5. **Insights** (on by default) runs a live network-health
   analyzer over the stream - see the Insights tab below.
   - The capture **excludes its own SSH control connection** by
     default. Capturing over the same SSH session would otherwise
     feed back on itself (every captured packet is sent back over
     SSH, generating more SSH packets to capture). This works on any
     SSH port. Add the SSH session's own traffic to your BPF filter
     only if you specifically need to see it.
   - A **snapshot length** is applied so tcpdump doesn't ship every
     packet's full payload over the link - headers in brief mode, a
     larger window in Verbose so DHCP / DNS / TLS-SNI still decode.
   - On a very high packet rate a banner suggests adding a BPF
     filter to narrow the capture. It's a hint, not a hard stop;
     the live view only renders the most recent rows anyway.
6. Optional (Verbose only): add **Custom port → proto** chips
   to teach the decoder about non-standard ports (HTTP on 9000,
   MQTT bridge on 1885, etc). Without this, the decoder only
   recognises traffic on the protocol's well-known port.
7. Click **Start**. Live rows stream in as tcpdump prints them in a
   plain scrollable list, newest at the bottom; it auto-follows the
   tail unless you scroll up to read history. A status line under the
   header shows the live capture context (interface · BPF ·
   verbose/insights/continuous); the packet count is in the footer.
8. The **Filter captured rows** input does substring matching on
   already-captured lines (client-side; doesn't affect what tcpdump
   is collecting).
9. **Minimise** (the `-` button) sends the capture to the
   background: the modal hides but the capture, Insights and
   counters keep running. The bottom status bar shows a pink
   activity segment with the running packet/insight totals; the
   pane's Tools button grows a small green dot. Click either to
   restore. **Close** (`✕`) stops the capture and tears it down.
10. **Stop** sends SIGINT so the kernel flushes any buffered packets,
    then closes the auxiliary SSH session.

### Background captures, detach & re-attach

A capture is tied to its **session**, not the window or pane that
started it. That means:

- Switching tabs, splitting the pane, opening an SFTP split,
  closing one side of a split - none of these interrupt a running
  capture.
- **Detaching a tab** to its own window keeps the capture alive on
  the backend. The new window discovers it automatically (a pink
  segment appears in its status bar) and re-attaches: it pulls the
  last 2000 packets of history from the backend ring buffer and
  then continues the live stream. History captured before the
  detach is preserved up to that ring size.
- Re-docking the tab works the same way in reverse.
- **Detach the capture itself** to a standalone window with the
  **detach** button (`⧉`) in the tcpdump header. This is the way to
  watch packets while typing in the terminal: the capture pops into
  its own window and keeps running; closing that window brings it
  back as a background chip in the main window (nothing is stopped).
  It re-attaches through the same ring snapshot as a tab detach.

Because counts and history are surfaced in the status bar and the
modal header, you always see what's running and where - even after
moving the session between windows.

### Insights tab

With **Insights** on, a passive analyzer watches the parsed packet
stream and flags routing / wrong-interface problems live. Findings
appear in the **Insights** tab (the badge turns red as they arrive),
sorted by severity:

| Finding | Severity | What it means |
|---|---|---|
| **UDP reply from a different source IP** | error | A client sent to IP A but the reply came back from IP B. The classic 0.0.0.0-bound-service symptom: the kernel's return route egresses a different interface than the request arrived on, so the answer leaves with the wrong source IP and the client drops it. |
| **TCP SYN with no reply** | error | A SYN went out, no SYN-ACK came back within ~3s - server down/filtered, or the return path is broken. (Needs Verbose to see TCP flags.) |
| **ICMP unreachable** | warn | A router reported the destination unreachable - no route or a filter dropping it. |
| **ICMP redirect** | warn | The host is using a gateway that isn't the best next hop for that destination - routing table points at the wrong router. |
| **TTL exceeded** | warn | A packet's hop count ran out in transit - routing loop or a path far longer than expected. |
| **ARP for an off-subnet address** | warn | A host ARPing for an address outside every local subnet - wrong netmask or missing route. (Needs the host's interface CIDRs, probed automatically.) |
| **Repeated TCP resets** | warn | 5+ RSTs on one flow - a firewall/middlebox tearing connections down, or a broken return path. (Needs Verbose.) |

Findings that involve an egress decision carry a **Check route**
button. It runs `ip route get <dst> [from <src>]` on the host and
shows the interface (`dev`), source IP (`src`) and gateway (`via`)
the kernel would actually use - the ground truth for "is traffic
leaving the wrong interface / with the wrong source IP". No sudo
needed for the route check.

TCP flag-based checks (SYN-no-reply, RST storm) need **Verbose**
on, because brief `-q` output doesn't print the flags field.
UDP / ICMP / ARP checks work in either mode.

### Decode tab (Verbose mode only)

Built-in protocol decoders run on every captured packet whose
port matches a known protocol. Each match shows up as an
expandable row with a one-line summary plus a key/value table.

| Proto | Ports | What you get |
|---|---|---|
| **HTTP** | 80, 8000, 8080, 8081, 8888 | Method + path + Host + UA, or status code + reason + content-type |
| **TLS** | 443, 8443 | ClientHello SNI |
| **DNS** | 53 | Query: txid + qtype + qname. Reply: rrtype + first rdata |
| **DHCP** | 67, 68 | Direction, xid, msg type (DISCOVER/OFFER/REQUEST/ACK), assigned IP, MAC, gateway, lease |
| **ICMP** | - (proto field) | Echo request/reply seq, unreachable target, time-exceeded, redirect, IPv6 NDP |
| **ARP** | - (proto field) | Who-has + tell, is-at replies |
| **SSH** | 22 | Plaintext banner (client/server software version) on the first packet of each side |
| **NTP** | 123 | Mode (client/server/control), version, stratum |
| **SNMP** | 161, 162 | Version (v1/v2c/v3), community string, PDU tag (Get/Set/Trap) |
| **LDAP** | 389 | Op tag (bindRequest, searchRequest, ...) + messageID |
| **SMB** | 445 | SMB1 vs SMB2/3 (or encrypted), command name |
| **MQTT** | 1883, 8883 | Packet type, PUBLISH topic, CONNECT protocol version |
| **CWMP / TR-069** | 7547 | RPC method (Inform, GetParameterValues(Response), SetParameterValues, Download, ...), Inform device identity (manufacturer, OUI, product class, serial) + event codes, and the first few ParameterValueStruct Name/Value pairs |

DHCP packets are additionally grouped into DORA transactions by
xid so a complete `DISCOVER · OFFER · REQUEST · ACK` cycle
collapses to one timeline row. Non-BOOTP traffic that tcpdump
mislabels as DHCP (PacketCable / DOCSIS provisioning rides UDP
port 67 too, with a non-Ethernet `htype` and an `unknown` op) is
detected and left as a plain UDP row rather than rendered as a
bogus transaction with scrambled IPs.

For non-standard ports, the **Custom port → proto** input on
the controls bar adds a per-capture override - e.g. enter
`9000` and pick `http` to dissect HTTP on that port.

Auth notes:

- The "Use saved password" toggle is on by default when a stored
  password exists. Turn it off if the sudo password differs from the
  login password.
- If sudo rejects the saved password, the modal falls through to a
  manual prompt.

Limits:

- Server-side cap: 5000 packets per run (or no cap with
  **Continuous**). The modal keeps the last 2000 rows in the DOM
  (sliding window) for responsiveness; the backend ring buffer
  used for detach re-attach is the same 2000.
- When a capped capture hits its limit it ends on its own and says
  so - that's not a crash; raise **Max packets** or use Continuous.
- For forensic-grade pcap capture, fall back to a real terminal -
  this panel is for "what's happening right now".

<a id="logtail"></a>
## Live log tail

Stream a remote log while you keep working in the terminal. Open it
via **Tools > Log tail** in the pane header (next to Packet capture).

Pick a source in the start form:

- **journalctl** - follow the whole journal or a specific unit
  (e.g. `nginx`). Runs `journalctl -f`.
- **tail file** - follow a path (e.g. `/var/log/syslog`). Runs
  `tail -F`, which survives log rotation.
- **container** - follow one running container's logs. Appears only
  when a container engine is detected on the host (Docker preferred,
  else Podman). A dropdown lists running containers (name - image);
  runs `<engine> logs -f`. A refresh button re-lists.
- **compose** - follow a whole Compose stack at once. A dropdown lists
  Compose projects; runs `<engine> compose -p <project> logs -f`, so
  every service streams together, each line prefixed with its service
  name.
- **Seed lines** - how many existing lines to show before following
  (default 200).

Auth uses the same root/sudo probe as tcpdump (many logs need root);
the connection's saved password is auto-fed to sudo when available,
with a manual prompt as fallback.

Once running, the view understands the logs, it doesn't just scroll
them:

- **Parsed / Raw toggle.** *Parsed* (default) detects the format -
  JSON logs, journald/syslog, nginx/apache access, or a level keyword
  in plain lines - and colours each row by severity with a level tag.
  *Raw* shows the exact bytes the host sent, no colours or tags, for
  copy-paste fidelity or when a format guess is off. The filter works
  in both.
- **Smart filter.** The filter box still greps (a bare word is a
  case-insensitive substring), but also understands a small query
  language, terms combined with AND:
  - `level>=warn` / `level=error` - severity compare.
  - `status=500`, `method=POST` - match a parsed field.
  - `-noise` / `!noise` - exclude a substring.
  - `"quoted phrase"` - substring with spaces.
  Typing offers **autocomplete** for keys, level values, and real
  field values seen in the current lines (Tab / Enter accepts). A
  malformed query falls back to a plain substring match - it never
  blanks the view. The filter is client-side and never touches the
  stream.
- **Group similar** (Parsed view) collapses repeated lines that differ
  only by variables - numbers, IPs, ids - into one row with an `xN`
  count, so a flapping message stops drowning out a lone new error.
- The stream **auto-reconnects** if the remote command drops while
  the SSH session is still up (you'll see a brief "reconnecting"
  note), so a flaky link doesn't end the tail.
- **Detach** (`⧉`) pops the tail into its own window so you can
  watch it beside the terminal; closing that window brings it back
  as a background chip. **Minimise** (`-`) keeps it running in the
  background. Both re-attach through a 2000-line backend ring, same
  model as tcpdump.

<a id="http-tool"></a>
## HTTP / SOAP request tool

For when you need to hit an HTTP endpoint that's only reachable from
inside the remote network - or you just want a quick request panel
without leaving the app.

Open it via **Tools > HTTP / SOAP request** in the pane header.

What you can do:

- Pick a method (GET / POST / PUT / PATCH / DELETE / HEAD / OPTIONS).
- Type a URL. **Ctrl+Enter** in the URL field fires the request
  too.
- Edit headers as a key/value list. The **JSON / SOAP/XML / Form**
  presets above the list set `Content-Type` to the matching value
  (replacing or appending).
- Paste the body. Raw text - pick your encoding via Content-Type.
- **Route via** dropdown - pre-filled with every running SOCKS5
  dynamic forward on the current session, plus "Direct (no proxy)".
  If a SOCKS5 is up, it's pre-selected.
- **Skip TLS verify** for self-signed test endpoints.
- **Timeout (s)** defaults to 60.

The response panel shows:

- **Status** - coloured for 2xx / 3xx / 4xx / 5xx.
- **Duration** in milliseconds.
- **Response headers** in a collapsible list.
- **Body** with **Pretty / Raw** toggle. JSON is parsed +
  reindented; XML / SOAP gets a small indenter; everything else is
  shown as-is. Copy button is in the toggle row.
- A "body truncated" pill if the response was bigger than the 4 MiB
  server-side cap.

Not implemented (yet): saved request presets, multi-request history,
WSDL parsing, file upload helpers. For now this panel is a quick
diagnostic tool - for proper API workflows fall back to Postman /
Insomnia via the SOCKS5 forward.
