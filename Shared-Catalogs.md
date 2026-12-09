# Shared Catalogs

<a id="shared-catalogs"></a>
## Shared catalogs

A **catalog** is a connection tree your team shares. Its folders, connections and port forwards show up in your tree under the catalog's root folder and stay in step with it: when a colleague adds a host or changes a port, your tree follows on the next sync. Secrets are never shared. A credential from someone's own vault and a network (VPN) profile are not part of the catalog: you set your own under **My settings** on a catalog folder or connection, like any setting, and the folders below inherit it. The catalog's notes are the place to say which credential a folder needs. Only a credential everyone can reach the same way, a **Bitwarden / Vaultwarden** item or opkssh, goes into the catalog, as a **placeholder**.

If the catalog server has an icon of its own, it shows next to the catalog's name in Settings -> Catalogs and on the catalog's folder in the tree, before you sign in as well.

A catalog lives on a **catalog server**, a separate self-hosted service that your team or company runs. The server is not part of this repository and is not open source at this time; ssh-tool is the client. Ask whoever runs it for the catalog's address, or for a code from its web page. To run one yourself, its packages and binaries are published at [ssh-tool-catalog-releases](https://github.com/fpenezic/ssh-tool-catalog-releases/releases) (Settings -> Catalogs links there while no catalog is attached).

### Adding a catalog

- **Settings -> Catalogs -> Add catalog**: enter the address and sign in through your browser (your company's identity provider, or the server's own login).
- **Add with a code**: paste a code from the catalog's web page ("Connect ssh-tool"), or the whole `ssh-tool://` link into either field. No browser sign-in is needed on that machine; this is how the Android app adds a catalog.
- Once connected, Settings -> Catalogs opens on the catalog with **Getting started**: how many connections and folders it shares with you, the placeholders left to bind, and **Open its connections** (the catalog's folders open in the tree).
- Each machine signs in on its own. Signing out (or **Remove catalog**) ends that machine's session on the server.

**Folders in your tree** (Settings -> Catalogs, or **Hide in my tree** on a catalog folder): untick the catalog folders you do not work with. They leave your tree, search and Quick Connect on all your machines, and come back when you tick them again; they keep syncing meanwhile. This is a view, not access: what you may see is set in the catalog.

Sync runs in the background on an interval and on **Sync now**. The catalog's root folder shows its state: signed out, a sync error, or how many placeholders still wait for you.

**Where the catalog sits in your tree** is up to you: drag its root folder anywhere at the top level or into one of your own folders, not an inventory (dynamic) folder (or **Move to folder...** in its menu). Only the root moves; what is inside stays as the catalog has it. If you delete the folder you put it in, the catalog goes back to the top level.

**All seats taken**: a catalog licensed for a number of users can refuse you while every seat is in use. The app keeps you signed in, shows the catalog's message as the sync error on its root folder and tries again on the next sync, so it works again by itself once a seat is free. Adding a catalog with a code shows the same message instead of calling the code invalid. Signing in through the browser to a catalog whose seats are all taken shows that message too, and the sign-in does not complete.

**A catalog server behind a VPN**: pick a network profile under **Network** when you add the catalog (or the code), or later under **Edit** on the catalog. Everything the app sends to that catalog then goes through the profile: sync, sign-in, publish, your edits, icons. **Sync now**, a sign-in and your edits may bring the VPN up, as a connect does. The background sync does not: it uses the VPN when it is already up, and otherwise the catalog shows **waits for VPN** and syncs once the VPN is up. A profile in auto mode (or paused) is the exception: with the VPN down the background sync tries the server directly, and when that fails the catalog shows a sync error instead. A browser sign-in happens in your browser, which does not go through the app's VPN profile; when only the profile reaches the server, add the catalog with a code instead.

**Shared bookmarks**: a catalog forward can carry bookmarks for everyone (catalog servers from protocol revision 6). They show next to your own with a people icon and open the same way; writers add or change them under **Catalog record** in the forward's editor. Your own bookmarks, and which ones are pinned in the tree, stay yours. When publishing, a forward's bookmarks go only if you tick **Forward bookmarks**, and their addresses are listed for review first. A `{port}` placeholder (for a forward whose local port is picked at start or set per user) can be shared from catalog protocol revision 9, as the port only (`http://127.0.0.1:{port}/admin`); with an older server such a bookmark stays yours.

**Open in ssh-tool** on the catalog's web page opens that connection, folder or placeholder here: the app selects it in the tree (or opens the placeholder in Settings -> Catalogs), syncing first when it has not got the record yet. A link never connects, starts a forward or runs anything. For a catalog this app is not attached to, it offers the catalog's connect page in your browser; a record you cannot see is reported as not shared with you or no longer existing.

### Your own credentials, and placeholders

- **My settings**: open a catalog folder or connection and set your credential, network profile or jump host there, as for your own tree; it stays on your machines and is inherited below.
- **Placeholders** (Bitwarden / Vaultwarden items, opkssh, and credentials that older publishes turned into placeholders): a placeholder names what a connection needs, and each person binds it to their own credential, network or jump host; the catalog never holds the secret. When you connect to a catalog connection whose placeholder you have not bound, a dialog lists what it needs and you pick yours once. Every connection that uses that placeholder works from then on. A one-time code placeholder can be left as "I type the code myself".
- **From the editor**: a catalog connection whose credential comes from a placeholder you have not bound shows a picker next to its Credential field; binding there binds the placeholder for every connection that uses it (the Credential field itself is for that one connection only).
- **New credential...** next to a credential placeholder's picker (connect dialog, Settings -> Catalogs, the editor) makes one with the placeholder's name. In Settings and the editor it is bound as soon as it is saved; in the connect dialog it is picked for its row and bound with **Bind picked** or **Bind and connect** (Cancel keeps the new item, unbound). **New network profile...** does the same for a network placeholder with a WireGuard config (paste it or **Load .conf file...**), bound the same way (at once in Settings, by the Bind buttons in the connect dialog); **Other VPN types...** opens Settings -> Network profiles on a new profile with the name filled in, for NetBird, Tailscale and the plugin VPNs, which you then bind here. The connect dialog names what is still missing; **Bind picked** keeps what you chose and closes it, for example while the VPN profile it also needs is not set up yet. **New jump host...** next to a jump host placeholder's picker adds a bastion of your own at the top of your tree (name, `user@host:port`, a credential optional or made there); Settings binds it at once, the connect dialog picks it for **Bind picked** / **Bind and connect**. It stays yours, the catalog does not get it.
- **In the Path**, a jump host or network placeholder you have not bound shows by name, dashed (`your-bastion (not bound)`); a click opens it in Settings -> Catalogs.
- **Settings -> Catalogs -> Placeholders** lists the placeholders still to bind first, grouped by the folder they are defined on. The ones you have bound sit behind **Show N bound placeholders**, with a filter by placeholder, what it is bound to or folder.
- A placeholder backed by a **Bitwarden / Vaultwarden** item needs no binding when you can read the same item: the app finds it.
- **Open in Bitwarden**: when the catalog's operator has set a link for the backend, a placeholder backed by an external item has an **Open in Bitwarden** button (Settings -> Catalogs and the connect dialog). It opens the item in the team's web vault with your own account, for example to see which collection it is in or to ask for access. The link only opens https addresses, and an admin's change of it reaches the app on the next sync.
- **Placeholders for all spaces** (catalog servers from protocol revision 12): a placeholder can sit at the catalog level instead of in one space, so every space uses it and colleagues bind it once (Settings -> Catalogs lists them first, under **All spaces**). Only catalog admins create or change one. When an admin publishes a space that uses the same opkssh or Bitwarden item as a placeholder of another space, the publish moves that placeholder to all spaces and reuses it (untick **reuse** to make a new one instead); **New placeholders for all spaces** (on by default for a new space) puts the publish's new placeholders there.
- Connects you did not click (workspace restore, tunnel autostart, MCP, the CI runner) never ask; they fail with the placeholder's message instead.

### My settings and the catalog record

Each catalog folder and connection has two views in its editor:

- **My settings (this machine)**: anything you change stays yours and overrides the catalog for you only: a port, a username, a tunnel autostart, notes, tags, an icon. **Reset** goes back to the catalog's value.
- **Catalog record (everyone)**: shown when you have write access. Saving changes the record for everyone with access to that folder. When someone else saved first, the editor shows both versions field by field.
- **Suggest a change (a writer decides)**: shown instead when you can read the record but not change it (catalog servers from protocol revision 7). You edit the record as a writer would, add an optional note for the reviewer, and **Suggest** sends it to the folder's writers; nothing changes until one of them accepts it on the catalog's web page, then everyone gets it with the next sync. Your open suggestions show above the form, with the values you suggested, and **Withdraw**. A suggestion can use only the catalog's own placeholders (a credential or jump host of yours that the catalog does not know is refused) and cannot carry an uploaded icon image. The port forwards of a connection are not suggested from the app yet.
- **Access to a single connection** (catalog servers from protocol revision 23): a catalog manager can give you one connection without its folder. The folders above it then show as locked outlines holding just that connection. With write access you edit that connection and its forwards for everyone; moving or deleting it, and adding anything to its folder, stay with the folder's writers.
- Setting a credential on one connection offers **"Set it on the folder instead"** when the connections next to it would use the same one.

### Publishing a folder or a connection

Right-click one of your own folders -> **Publish to catalog...** moves it into a catalog folder you can write to. The folder keeps behaving the same for you; it just becomes catalog records that everyone with access to the target sees. Dragging the folder onto a catalog folder opens the same dialog with that folder chosen.

A single connection publishes the same way (right-click -> **Publish to catalog...**, or drag it onto a catalog folder), straight into the catalog folder with its port forwards. What it takes from your own folders (user, port, jump host, ...) goes onto it, so it connects the same way. It needs a catalog server that supports it; an older one says so, and a folder still publishes there.

- **What to send**: tick what goes (user names, notes, tags, icons, port forwards, database, Kafka and VNC settings, the initial command, terminal behaviour). What you untick stays yours only. Without user names colleagues log in as themselves: their own under My settings, or asked at connect.
- **What is never sent**: a credential from your own vault and a network (VPN) profile stay yours, in your own My settings; colleagues get those connections without them and set their own. Without a credential a connection asks for the user name and password at connect. Bitwarden / Vaultwarden items and opkssh credentials go by default, since everyone with access can use them the same way; untick them all, or one credential under Placeholders, to keep a private item yours.
- **Jump hosts**: a bastion outside the folder goes as a copy inside the folder, independent from then on, and you keep jumping through your own. A bastion from a dynamic inventory (a Proxmox VM, say) goes as a bastion record made from its current address; you keep jumping through your inventory host. Either can be left out ("Do not send it"); colleagues then set their own jump host. A jump host typed into the chain (an address, not a saved connection) goes as it is.
- **Review**: every free-text value that could carry a secret (initial command, environment variables, SSH options, addresses) is listed for review before you can publish, and so is every reference that stays local.
- **Icon images** go to the catalog when its server takes images (PNG, JPEG or WebP, at most 256 KiB and 1024x1024). One the server would refuse stays yours, with the reason. The server takes a limited number of new images per hour; a large first publish sends the rest in the background, shown in the status bar.

### Matching the connections you already had

If you had these hosts before the catalog arrived, **Match my connections...** in Settings -> Catalogs (under the catalog) pairs your own connections with the catalog's, so you can move over without setting everything up again.

- **Pairing**: same protocol, host name (case and a trailing dot ignored) and port. When several catalog connections fit, the one with your user name wins; otherwise the dialog asks, one by one or with **Prefer a catalog folder** for all of them at once. A second copy of an already paired host stays where it is (**Match this one instead** swaps them). Connections in catalog folders you hid are skipped.
- **What moves**: your credential, user, network profile, jump host, database and Kafka logins go into My settings of the catalog connection. When the catalog connection uses a placeholder you have not bound, the placeholder gets bound instead, which serves every connection using it. Other settings fill in only what the catalog leaves unset; the catalog's own values stay. Notes, tags and icon come over only where the catalog has none. Saved passwords are copied, favourites and recent use carry over.
- **Forwards**: one the catalog also has (same kind and target) keeps your local port, bookmarks, browser mode and auto start, and your copy of it goes; any other becomes your own forward on the catalog connection.
- **References**: workspaces, snippets and other connections that jump through the old connection point at the catalog connection.
- **A value every connection of a catalog folder shares** (for example your user name for one customer) is set once on the folder.
- **Your copies** move to a **Matched to <catalog>** folder with their settings written onto them, so they still work, and leave Recent and Quick access to the catalog connections. Tree search and Ctrl+K leave them out too, so a host is found once, as the catalog connection; the folder itself stays in the tree. Delete them when you no longer need them. With **Remove folders left empty** (on by default) the folders they came from go too once nothing is left in them; a folder that still holds a connection or a dynamic inventory stays.
- **Large lists** are grouped by catalog folder: tick or untick a whole folder, filter by name, host or folder, and expand only what you want to check. What goes on the folder, and what every matched connection of it gets, shows once on the folder line; the rows show only what differs. **Used in** tells which workspaces, snippets and jump hosts move along.
- **Undo last match** reverts the last run: your copies go back to their folders and the catalog connections lose what the match gave them. A value you changed since stays as it is, and the result says how many. A copy you deleted from the Matched to folder does not come back.
- Profile sync takes the result to your other devices; run the match on one of them.

### Leaving a catalog

- **Remove catalog** detaches it on this machine. With **Keep its connections as a local folder** ticked, the folders, connections and forwards stay as your own, working as before; placeholders you had not bound become empty fields, listed after the removal and noted on each connection.
- **Copy to my connections...** (right-click a catalog folder or connection) makes an independent copy under one of your own folders. The copy does not follow the catalog.
- A record a colleague deleted, or that you lost access to, stays in your tree marked as removed, with **Keep as local** or **Delete**.

### Profile sync and backups

Catalog connections travel with profile sync and backups so your other machines and a restore keep your bindings and your own settings, but each machine syncs the catalog itself. An app older than 1.3 that shares your sync profile does not see catalog connections at all and leaves them alone.
