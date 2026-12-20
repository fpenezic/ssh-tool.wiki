# Dynamic inventory

<a id="dynamic-inventory"></a>
## Dynamic inventory (Proxmox / Hetzner / DO / Linode / Vultr / Scaleway / EC2 / Ansible / NetBird peers)

A **dynamic folder** auto-populates its contents from an external
provider on a refresh interval. The entries inside aren't stored
as connection rows in the DB - they're a live cache. Connecting to
an entry constructs an ephemeral connection in memory, inherits
the dynamic folder's credentials / jump host / SSH options, and
runs through the standard SSH layer.

### Creating a dynamic folder

- Right-click a parent folder (or empty tree area) > **New dynamic
  subfolder...** Pick a provider, fill in the config, save.
- Required: an **API token credential** stored in the vault. The
  folder editor has an inline "+ New token credential" form so you
  don't have to switch tabs.

### Providers

**Proxmox VE.** Config: base URL (the load-balancer URL works fine - `/cluster/resources` returns the whole cluster regardless of which node answers), API token id (`user@realm!tokenid`), and the token secret credential. Filter: include hosts (Proxmox nodes), include guests (VM + LXC), tag whitelist/blacklist, hide-stopped. Hostname source: the node / VM / container name (the default, for when DNS resolves it) or **IPv4 address**, the address the guest reports through the QEMU guest agent (VMs) or its interface list (LXC). IPv4 address takes an optional preferred subnet (CIDR); with one, the first address inside it is used on any interface, without one the first IPv4 (loopback, link-local and bridges such as `docker0` or `br-*` are skipped). It costs one extra API call per running guest on each refresh; VMs need `qemu-guest-agent` running with the agent enabled in the VM options, and the token needs `VM.GuestAgent.Audit` (PVE 9) or `VM.Monitor` (older). A guest that does not answer (stopped, no agent, missing privilege) keeps its name. Nodes take the address `/cluster/status` reports for them (the node address on a single node, the corosync ring address on a cluster; with a separate corosync network, the preferred subnet keeps the wrong one out and the node keeps its name).

**Hetzner Cloud.** Config: API token credential, hostname source
(name / public IPv4 / private IPv4 - pick what reaches the server
from where you sit), label whitelist/blacklist, hide-stopped.
Hetzner has no DNS auto-record, so the hostname source picker is
load-bearing.

**DigitalOcean.** API token credential + hostname source
(name / public IPv4 / private VPC IPv4). Read-scope token from
Cloud > API > Tokens & Keys is enough. Droplet `tags` map straight
to the filter tag vocabulary.

**Linode (Akamai Cloud Compute).** API token credential + hostname
source (label / public IPv4 / private IPv4). Read-only Linodes
scope. Tags include a synthetic `region=<region>` plus the user's
own tags. Private-IP detection uses RFC1918 ranges + Linode's
192.168.128/17 private block.

**Vultr.** API token credential + hostname source (label / main
public IPv4 / internal IPv4). Read-access token. Tags include a
synthetic `region=<region>`.

**Scaleway.** API token credential + **zone** (required; e.g.
`fr-par-1`, `nl-ams-1`, `pl-waw-1`) + hostname source. One folder
per zone - the API scopes server listings by zone.

**AWS EC2.** Reuses the `api_token` credential shape: the
credential's token id field holds the **access key**, the secret
holds the **secret access key**. Folder config also needs the
**region** (`eu-central-1` etc.); one folder per region. Hostname
sources include EC2-specific options (Name tag, Public DNS, public
IPv4, private IPv4). The Name tag is the default. Tags include a
synthetic `region=<region>`. Requires IAM permission
`ec2:DescribeInstances`. SigV4 is signed inline so there's no AWS
SDK dependency.

**Ansible static inventory.** Reads a local `.ini` or `.yml`
inventory file (format auto-detected by extension). Config:

- **Inventory file path** - absolute path; **Browse...** button
  opens a native file picker.
- **Host pattern** / **Group pattern** - optional fnmatch globs
  (`web*`, `prod_*`).
- **Display name** - `inventory_hostname` (default) or
  `ansible_host` value if you'd rather see IPs in the tree.
- **Jump host credential** - SSH-capable credential
  (password / key / agent / opkssh) applied to every hop parsed
  out of `ansible_ssh_common_args`. Target host credentials
  almost never work on the bastion; without this picker connects
  through a jump host will fail authentication.

What gets lifted from the inventory at connect time:

| Ansible var | Becomes |
|---|---|
| `ansible_host` | actual SSH dial target (overrides hostname) |
| `ansible_user` | per-host username override |
| `ansible_port` | per-host port override |
| `ansible_ssh_common_args` / `_extra_args` | jump chain (`-J`, `ProxyJump=`, `ProxyCommand=ssh -W` all recognised) |

Each Ansible group the host belongs to becomes a **tag** - group
filter in the sidebar narrows to hosts carrying it, and Ctrl+K
matches tags too. Folder structure stays **flat** (every host as
a single entry); we don't mirror Ansible's DAG.

Per-connect overrides via the entry's detail pane (**Use different credential...**): credential, username, password, **jump host** (`[user@]host[:port]` - replaces the entire parsed chain) and **jump credential** (one-off override of the folder-level picker). All fields reset after Connect.

**Remembered per host** (every provider): hosts in one dynamic folder can use different accounts without being pinned. In **Use different credential...** the credential and username fields open with what is remembered; **Save for this host** stores them right away (an emptied field goes back to normal resolution: Ansible host variables, then the folder), or tick **Remember the credential and username after the connect works**, or **Remember for <host>** in the username prompt (on by default there), and the host keeps them once a connect works: they win over the folder's credential and username (Ansible host vars included) and lose only to a one-off override. The detail pane shows what is remembered, with **Forget**. They are stored per host by the provider's own id, so a refresh keeps them; a host the provider no longer lists loses them (hiding stopped hosts does not count). They sync with the profile like the rest of the tree.

**NetBird peers.** Lists the peers of a NetBird network as your own NetBird profile sees them: no API token, the NetBird plugin reports the peers its network map holds (what the NetBird policies let this machine reach). Config: the NetBird network profile, plus the usual tag filters and **Hide offline peers**. The list arrives while the profile's tunnel is up and updates as soon as NetBird changes it (a new peer, one going offline); the last list stays in the tree while the tunnel is down, and a timer refresh never starts the tunnel. **Refresh now** does start it. Each entry connects to the peer's NetBird IP through that profile, whatever Network the folder inherits; the credential and username come from the folder as usual. **NetBird SSH**: when a peer runs NetBird's own SSH server (`netbird up --allow-server-ssh`, plus a policy with the NetBird SSH protocol), NetBird takes port 22 on the peer's NetBird IP for it, so a connect from this folder reaches that server instead of the peer's sshd. Its host key is the one NetBird publishes for the peer, so it is trusted without a prompt (and the sshd key you may have trusted before on that address is not reported as changed). A server started with `--disable-ssh-auth` needs no credential: the NetBird policy is the access control, and you pick the local user (the folder's username, or the prompt). A server with JWT login (the default) asks for your NetBird identity: the connect opens the NetBird login (your IdP) in the browser, as the NetBird client does, and sends the token it gets as the SSH password; the local user is still the one you connect as, and the NetBird policy decides which local users your identity may use. The token is kept by the NetBird plugin in memory, so further connects in the next minutes, and later ones while the identity provider renews it, need no browser. The connect button says "NetBird SSH login" while it waits. Needs NetBird's PKCE login to accept a `localhost` redirect, which NetBird's own client also uses. The list cannot tell which peers run the server: NetBird does not publish that. The detail pane shows the NetBird name, whether the peer is online and whether a tunnel to it is open. No OS or NetBird groups: NetBird hands those out only through its management API. Needs the NetBird plugin `netbird-v1.10` or newer; an older one leaves the folder with "update the NetBird plugin".

> The five non-Hetzner cloud providers were added together and have
> not yet been tested end-to-end against real accounts. Please file
> a bug if your provider misbehaves - the per-provider Fetch path
> is small and easy to inspect.

### Visual cues in the tree

- **Globe icon** instead of folder.
- Folder name + icon tinted **teal** so dynamic folders stand out.
- **Provider pill** (`proxmox` / `hetzner` / `ansible` / ...) inline
  next to the name.
- **Red `!` dot** when the last refresh errored - hover for the
  message.
- Tooltip on the name shows provider + "refreshed Nm ago" + last
  error if any.
- Count badge shows cached entry count (or hidden if empty).
- **Per-entry icon** based on kind: VM -> Monitor, LXC -> Box,
  host / server -> Server tower. Consistent across the tree,
  Ctrl+K palette, and the detail-pane header.

### Inspecting an entry

Click a VM / LXC / server / node to open its detail pane. The pane
is **read-only** - the source of truth is the provider, not the
local DB.

- Header: name + status pill + provider chip + folder breadcrumb.
- Actions: **Connect** (with stopped-VM confirm), **Copy host**,
  **Refresh inventory**.
- Facts grid:
  - Proxmox: resource type, hosting node, VMID, vCPUs, memory,
    disk, uptime.
  - Hetzner: server id, server type, datacenter, image, public
    IPv4 / IPv6, private IPv4, created.
  - DigitalOcean: droplet id, public IPv4, private IPv4.
  - Linode: linode id, region, public IPv4, private IPv4.
  - Vultr: instance id, region, main IPv4, internal IPv4.
  - Scaleway: server id, public IPv4, private IPv4.
  - AWS EC2: instance id, public / private IPv4, public DNS.
- Tags / labels row.
- **Live load bars** (CPU / Memory / Disk) for Proxmox, colour-
  coded green<60 / yellow<85 / red>=85. Hetzner doesn't expose live
  load on the `/servers` endpoint, so the section is hidden.
- Collapsible **Raw provider payload** with the JSON for everything
  not covered above.

### Connecting

- **Double-click an entry** in the tree (or click Connect in the
  detail pane) to start an SSH session.
- The session inherits the dynamic folder's credentials, jump
  host, and SSH options - same cascade as a regular tree branch.
- A **stopped** entry triggers a confirm dialog ("connect anyway?")
  in case the VM is reachable on another address or the status is
  stale.
- The session's connection id is `dyn:<entryID>`. It doesn't
  appear as a row in any connection list - it lives in the
  session pool until disconnected.
- A failed connect surfaces inline in the entry's detail pane
  (red row above the facts grid). The previous `alert()` modal
  with the `wails.localhost says` title is gone.

### Bulk actions

- **Ctrl-click** entries to toggle them in / out of a multi-
  selection set; **Shift-click** selects a range. The detail pane
  switches to a bulk view showing the count and two actions:
  - *Connect all* opens one terminal tab per selected entry in
    parallel.
  - *Batch exec...* runs a single command across the whole selection
    and shows per-host stdout / stderr / exit in a single modal
    (same component the regular multi-connection batch panel
    uses; results expanded by default).
- The Batch exec modal also has a **Load snippet...** picker so you
  can pull a saved global snippet straight into the command
  field before pressing Run.

### One-shot credential / username / password override

Same gesture as on regular connections: **Use different
credential...** next to Connect opens an inline block with three
independent override fields. Resets after the next press; nothing
persists. Useful for hitting a fresh dynamic host with a
different identity without editing the folder's inherited
credential.

### Refresh behaviour

- The folder refreshes on its configured interval (default 60s).
- Manual refresh via right-click > **Refresh now** or the button
  in an entry's detail pane.
- A refresh error leaves the previous entries cached (last good
  state) and surfaces the error via the red `!` dot.

### Editing the config

Right-click a dynamic folder > **Edit dynamic config...** Same form
as creation. Changing the refresh interval restarts the timer.

### Pinning a dynamic host as a permanent connection

Some hosts in a dynamic inventory don't really need to be
dynamic - they don't move, you've got custom notes for them, and
you want them to survive even if the API token gets revoked or
the provider rotates the IP. Click the host in the tree to open
the detail pane, then **Pin as connection...**. The host becomes
a real connection inside the same folder (any per-attempt
credential override you picked becomes the new connection's
default credential; Ansible vars like `ansible_user` and the
parsed jump chain are carried over). Future inventory refreshes
skip that host's external ID so it doesn't appear twice - once
as the real connection, once as a dynamic ghost.

To **unpin**: just delete the pinned connection like any other.
The next inventory refresh re-includes the host as a dynamic
ghost.

A jump chain that names a pinned host (a folder that jumps through it) goes through the pinned connection, with that connection's settings.

### Linking a dynamic host to a connection you already have

When a connection you already have is the same machine as an inventory host - a catalog copy of a VPN gateway that you also see in your Proxmox folder, say - right-click the host and choose **Link to connection...**, then pick the connection (one with the same address is chosen for you when there is exactly one). The host is then no longer listed in its inventory folder or in Ctrl+K, so the machine shows once. A jump chain that names the host goes through the linked connection instead, with its address, user and credential: a folder that sends its hosts through the gateway, with the gateway's connection inside it, now dials the gateway directly and the others through it, instead of the gateway through itself. A Proxmox console opens on the linked connection as on a pinned one. Nothing is copied and nothing is owned: the connection's top line on its **Connection** tab says which host it stands for, and **Unlink** there lists the host again after its folder refreshes. A catalog connection stays linked across a new sign-in to the catalog; the link syncs with the profile, and goes when the provider no longer lists the host or the connection is deleted.

### Converting a whole dynamic folder to static

When the source of truth stops changing - you got handed a
one-off Ansible inventory, or you're retiring an API token but
want to keep the snapshot - open the dynamic folder editor and
click **Convert to static...**. Every cached host becomes a
regular connection in the folder, the provider link is dropped,
the refresh timer stops, and the folder behaves like any other
folder you created by hand. **Irreversible** from the UI; existing
pinned connections in the same folder are untouched.
