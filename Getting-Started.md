# Getting started

![Vault setup](images/vault-setup.png)

## 1. First launch - vault setup

On first launch the app shows a **vault gate**. The vault stores
credential secrets (passwords, private keys, opkssh material)
encrypted on disk with:

- **Argon2id** key derivation (interactive-grade parameters:
  m=19MiB, t=2, p=1)
- **XChaCha20-Poly1305** authenticated encryption

Two paths:

- **Set master passphrase** (first run) - you choose the passphrase
  that protects the vault.
- **Unlock vault** (subsequent runs) - type the same passphrase.

Optional: **Remember on this machine** ticks the auto-unlock sidecar.
The next launch skips the prompt by deriving the unlock key from a
file kept under the OS keychain when available.

The vault file lives outside the SQLite DB so the encrypted secrets
don't share blast radius with the connection tree.

**Auto-lock**: Settings → Vault → "Auto-lock after idle (minutes)"
re-locks the vault and re-prompts at the VaultGate after the
specified idle period. 0 (default) disables. Open terminal sessions
and port forwards keep running across a lock - only the credential
tree is re-protected.

---

<a id="layout-overview"></a>


## 2. Layout overview

The main window has a top tab bar with four sections:

- **Connections** - folder tree on the left, connection editor on the
  right.
- **Credentials** - credential folder tree on the left, credential
  editor on the right.
- **Settings** - side-nav with grouped settings panels.
- **Terminal** - visible only while at least one session is open.
  Shows tab bar + pane tree.

On the right edge of the top tab bar:

- **Native terminal** button - opens a fresh local OS terminal
  (no SSH attached). Useful for quick local commands without
  leaving the app. Spawns Windows Terminal / PowerShell / cmd
  per Settings → Connection → External terminal on Windows;
  Terminal.app on macOS; `$TERMINAL` or a fallback list on Linux.
- **Search** button (`Ctrl+K`) - opens the quick palette.

The sidebar (left column) of Connections and Credentials views is
**resizable** via the drag handle between sidebar and detail. Width
persists across launches.

The **OS window and taskbar title** reflect what you're looking at:
the active terminal tab's name (e.g. `myhost - ssh-tool`), or the
section name on the Connections / Credentials / Settings views. Handy
when several windows are open or you're alt-tabbing.

The **window remembers its geometry** across runs: size, position,
which monitor (in a multi-display setup) and whether it was maximised.
Relaunching reopens it where you left it.

A **status bar** along the bottom (22 px) surfaces, from left to
right:

- **Workspaces** dropdown - recent workspaces + Save current as… +
  Manage…
- Live session count (clickable, jumps to Terminal). Coloured
  yellow if any are in error.
- **Active tunnels** indicator (green cable + count) when at
  least one port-forward is listening anywhere in the app.
  Hidden at zero.
- Broadcast indicator when a group is active (with member count).
- Focused connection name + host (Terminal view only).
- Update-available pill when a newer release is published.
- Version pill on the right - click to jump to Settings → About.

Toast notifications appear in the bottom-right corner for
non-blocking confirmations (saves, errors). Click a toast to
dismiss early, otherwise they auto-dismiss after a couple of
seconds.

---

<a id="connections-tree"></a>
