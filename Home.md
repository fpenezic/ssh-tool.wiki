# ssh-tool

![ssh-tool](images/connections-tree.png)

Cross-platform SSH connection manager: a tree of connections with folders
and inheritance, an encrypted credential vault, a multi-tab terminal with
split panes, port forwards (incl. SOCKS5), userspace VPN profiles
(WireGuard built in; NetBird, Tailscale, OpenConnect, OpenVPN and Check
Point as plugins), Kafka and Database tabs, dynamic inventory from a
dozen cloud and virtualisation providers, opkssh certificate auth, and
encrypted profile sync. Windows, Linux, macOS, and Android.

Built with Go + [Wails v3](https://wails.io/) and Svelte 5.

## Install

**[Installation](Installation)** - step by step for every platform:

- **Windows** - one `.exe` from [Releases](https://github.com/fpenezic/ssh-tool/releases), no installer. [Details](Installation#windows)
- **Linux** - apt and dnf repository (`apt upgrade` / `dnf upgrade` keep it current), `.deb` / `.rpm`, or the plain binary. [Details](Installation#linux)
- **macOS** - one build script that clones, builds and installs the app. [Details](Installation#macos)
- **Android** - the signed APK from Releases. [Details](Installation#android)

## Guide

- **[FAQ](FAQ)** - quick answers: creating a connection, SOCKS5 proxies,
  bookmarks + instant browser launch, jump hosts, port forwards.
- **[Getting started](Getting-Started)** - first launch, vault setup, the
  window layout.
- **[Connections & credentials](Connections-and-Credentials)** - the
  connection tree, folders + inheritance, the credential vault, color
  tags and custom icons.
- **[Sessions & file transfer](Sessions-and-Transfer)** - terminal tabs
  and split panes, SFTP, the VNC console, broadcast input, multi-window,
  workspaces, snippets.
- **[Networking & tunnels](Networking-and-Tunnels)** - port forwards,
  WireGuard / NetBird / Tailscale network profiles, the live tcpdump
  panel, the HTTP/SOAP request tool.
- **[Share a session to a browser](Session-Sharing)** - let a colleague
  watch or type into a live session from a plain browser; you approve
  every guest and compare a word-code. Encrypted, no cloud relay.
- **[LLM integration (MCP)](LLM-Integration-MCP)** - share a live
  session with Claude Code / LM Studio to debug together, gated and
  local-only, with an activity log. Includes a paste-in system prompt.
- **[Dynamic inventory](Dynamic-Inventory)** - live host lists from
  Proxmox, Hetzner, DigitalOcean, Linode, Vultr, Scaleway, AWS EC2 and
  Ansible.
- **[Import / export & settings](Import-Export-and-Settings)** - importing
  from RDM / ~/.ssh/config / MobaXterm / PuTTY, encrypted backups + sync,
  the settings reference, logs, storage locations.
- **[Quick access & shortcuts](Quick-Access-and-Shortcuts)** - the Ctrl+K
  palette and the full keyboard-shortcut reference.
- **[Android / mobile](Mobile)** - what the mobile build does and its
  differences from desktop.

The VPN plugins (NetBird, Tailscale, OpenConnect, OpenVPN, Check Point)
are optional one-click downloads from within the app (Settings -> Network
profiles -> Plugins).

> This wiki is generated from `docs/USER_GUIDE.md` in the repo and tracks
> the latest release.
