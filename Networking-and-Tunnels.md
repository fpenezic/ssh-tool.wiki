# Networking & tunnels

![Network profiles](images/network-profiles.png)

_WireGuard, NetBird and Tailscale profiles. NetBird and Tailscale install as one-click plugins._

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
  for that connection is connected.
- Each forward has a Start / Stop toggle on the row.
- The Forwards header shows running counts; rows show live byte
  counters (in / out).

### SOCKS5 + isolated browser

Each dynamic forward has an **Open URL…** button that launches an
isolated browser instance routed through the SOCKS5 port. Bookmarks
are per-forward - common URLs you've launched via this forward
appear as quick-launch buttons.

The launched browser uses a temporary profile so cookies and history
don't pollute your normal browsing. Configure the browser binary in
**Settings → Browser launcher** (Chrome, Chromium, Firefox, Edge are
all supported - pick the binary path).

### Tunnels from the terminal view

You don't have to scroll back to the Connections view to toggle a
tunnel or open a bookmark - every pane header gets a **cable**
button in the SSH-only toolbar group:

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
matter which window or pane they belong to. Hidden at zero.

### Quick palette shortcut

`Ctrl+K` matches forwards by description / parent connection name,
and bookmarks by name / URL. See the [Quick palette](Quick-Access-and-Shortcuts) for the full
behaviour, including the one-click bookmark flow that opens an
SSH session and starts the tunnel if needed.

---

<a id="network-profiles"></a>


## Network profiles (WireGuard / NetBird / Tailscale)

A network profile routes a connection's **first SSH hop** through an
overlay VPN, so you can reach hosts that only live on a private
network (a client's WireGuard, a Hetzner internal network, a NetBird
tailnet) without setting up a system-wide VPN. Everything runs in
**userspace**: no TUN adapter, no admin rights, no system routes, and
several profiles can be up at once toward different networks.

Manage profiles in **Settings -> Network profiles**. Assign one to a
folder or a connection via its **Network** setting (in the detail
pane); the setting inherits down the tree like the others, so a whole
"client-X" folder can go through one tunnel. A pane whose first hop
went through a tunnel shows a small VPN badge with the profile name,
and the status bar shows which tunnels are up.

Tunnels start on demand (first connection through them) and stop on
their own about two minutes after the last session using them closes.
Dynamic-inventory folders can fetch their provider API through a
profile too (for a Proxmox reachable only over the VPN); a background
refresh never starts a tunnel by itself.

### Connect policy

Each profile has a mode and a pause switch:

- **Always** - the first hop always dials through the tunnel; if the
  tunnel can't come up, the connect fails (it never silently falls
  back to a direct dial).
- **Auto** - probe a direct dial first (short timeout); only if that
  fails bring the tunnel up. Good for a host reachable directly when
  you're on-site and only via VPN from elsewhere. On-site connects
  show no VPN badge because they really went direct.
- **Pause** - a per-profile kill switch: every connection using it
  dials direct and the tunnel is stopped immediately. For "I'm on the
  network, leave the VPN alone."

### WireGuard profiles

Paste a standard `wg-quick` config (Interface + Peer). The private key
and any preshared keys are stored in the vault; the rest lives in the
profile. `PostUp` / `PostDown` / `Table` lines are ignored (there is
no system interface to script). DNS servers listed in the config
resolve hostnames inside the tunnel; without them only IP literals
work.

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
> process, which Android can't spawn - so NetBird profiles are
> Windows / Linux / macOS only. WireGuard profiles, by contrast, are
> built into the core and work on Android too.

A NetBird profile needs three things:

- **Management URL** - your NetBird control plane. Blank uses the
  `netbird.io` cloud; for self-hosted enter the URL (a bare host like
  `vpn.example.com` is fine - it's normalised to `https://`).
- **Device name** - the name this peer registers under in NetBird.
- **Setup key** - stored as an API-token credential (the setup-key
  picker has a **+ New** button so you don't have to leave the page).

**Which key.** Use a **setup key**, NOT a personal access token
(PAT). In the NetBird dashboard: **Setup Keys -> Create Setup Key**.
The key is a UUID (e.g. `A1B2C3D4-...`); a PAT (starting `nbp_`) is a
different thing and will be rejected with "setup key is invalid".

- **Reusable** - use a reusable key if you sync this profile across
  machines: each machine registers as its own separate peer (no
  identity conflict, unlike WireGuard). A one-off key works for a
  single machine only and is consumed after one registration.
- **Ephemeral** - optional; an ephemeral peer is auto-removed after
  it's offline for a while. Convenient for laptops, but the machine
  re-registers (new peer) each time it reconnects, so pair it with a
  reusable key.
- **Auto-assigned group** - assign the setup key to a NetBird **group
  that has an access policy to the hosts you need to reach**.
  Registration alone doesn't grant access; NetBird's policies decide
  what the peer can talk to. If SSH through the tunnel connects but
  times out reaching the target, the peer is almost certainly not in a
  group with a policy to that host.
- **Expiration** - set a sensible expiry; an expired key stops new
  registrations (existing peers keep working).

Each machine keeps its NetBird registration state locally (under the
data dir); it is not synced, which is what lets each machine be its
own peer. Deleting the profile removes that state and the peer stops
checking in.

For a full step-by-step (which key, groups, access policies, common
errors) see the [netbird-setup guide](https://github.com/fpenezic/ssh-tool/blob/main/docs/netbird-setup.md).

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
  admin console: **Settings -> Keys -> Generate auth key**. The key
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

---

<a id="broadcast-input"></a>


## Live tcpdump panel

For when you want to see traffic on a remote interface without
juggling a second terminal.

Open it via the **Activity** icon in the pane toolbar (pink,
between Broadcast and Reconnect).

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
   pane's tcpdump icon grows a small green dot. Click either to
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
| **LDAP** | 389 | Op tag (bindRequest, searchRequest, …) + messageID |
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

---

<a id="logtail"></a>


## Live log tail

Follow a remote log while you keep working in the terminal. Open it from
the **file** icon in the pane toolbar (teal, next to the tcpdump icon),
then pick a source:

- **journalctl** - follow the whole journal or a specific unit
  (`journalctl -f [-u <unit>]`).
- **tail file** - follow a path (`tail -F`, which survives log rotation).
- **container** - follow one running container's logs. Shown only when a
  container engine is detected (Docker preferred, else Podman); a dropdown
  lists running containers and runs `<engine> logs -f`.
- **compose** - follow a whole Compose stack: a dropdown of Compose projects
  runs `<engine> compose -p <project> logs -f`, streaming every service at
  once, each line prefixed with its service name.
- **Seed lines** - how many existing lines to show before following.

Auth uses the same root/sudo probe as tcpdump (many logs need root); the
connection's saved password is auto-fed to sudo when available.

Once running, the view **parses** the logs rather than just scrolling them:

- **Parsed / Raw toggle.** Parsed (default) detects the format - JSON logs,
  journald/syslog, nginx/apache access, or a level keyword - and colours each
  row by severity with a level tag. Raw shows the exact bytes sent (copy-paste
  fidelity, or when a guess is off). A Compose `service |` prefix is peeled off
  and the inner line classified, so colours survive Compose output.
- **Smart filter.** A bare word still greps, but the box also speaks a small
  query language (AND-combined): `level>=warn` / `level=error`, `status=500` /
  `method=POST`, `-noise` / `!noise`, `"quoted phrase"`. Autocomplete offers
  keys, level values and real field values from the current lines (Tab / Enter
  accepts); a malformed query falls back to substring, never blanking the view.
- **Group similar** (Parsed) collapses repeated lines that differ only by
  numbers / IPs / ids into one row with an `xN` count.

The view auto-scrolls to the bottom while following (scroll up to read history;
it stops yanking you down until you return). The stream **auto-reconnects** if
the remote command drops while the SSH session is still up. **Detach** (`⧉`)
pops it into its own window so you can watch logs while typing.

---

<a id="http-tool"></a>


## HTTP / SOAP request tool

For when you need to hit an HTTP endpoint that's only reachable from
inside the remote network - or you just want a quick request panel
without leaving the app.

Open it via the **Globe** icon in the pane toolbar (blue, next to
tcpdump).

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

---

<a id="connect-feedback"></a>
