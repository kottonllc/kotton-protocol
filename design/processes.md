# Processes and crates

The rule that lays out the code: **a process holds exactly the authority it acts on**, and a
crate answers the question "on whose authority does this act?"

## Processes

| Process | What it is | Talks to | Over |
| --- | --- | --- | --- |
| `kdeviced` | the device daemon; runs as the same OS user as each `kuserd` it starts and each client that reaches it; when it runs, starts one `kuserd` per registered user; it opens no store, hands no key to a supervised child, and can reach no user's data | spawns `kuserd`; the operator CLI `kctl` | a device socket with challenge-response |
| `kuserd` | the user daemon; opens the device's store, a file of Kotton's under the install's base directory, and reads from it the device operational key; opens the roots of every user it serves from that user's sealed copy, under their passphrase, and holds them in memory only while their unlock is open; holds the keys, store, apps, windows and sync engine of those users, and the one peer listener: each user on the machine when `kotton-start` runs it, one user when `kdeviced` starts it | the CLI and REPL, the shell, the sidecars, peers | the user socket; QUIC to peers, carrying the one handshake under TLS that carries no identity |
| `kuid` | the compositor: owns the draw surface, composites app windows, routes input, draws prompts; draws the card a drive is made on and the card that shows and renames one when `kuserd` raises it, is told that drive's name and the space it takes and never its id, and hands the name typed there to `kuserd` and to nothing else; opens the computer's own file dialog when `kuserd` asks for one, hands what the person picked there to `kuserd` and to nothing else, and opens no file that was picked | `kuserd`; on Linux also the file-dialog service of the person's own desktop (xdg-desktop-portal, no program of Kotton's), or the program `zenity` where there is none: either is told which dialog to show and answers what was picked | a socket pair handed to it at spawn, so there is no path to impersonate it on; the session's D-Bus to that service, or `zenity` run as a child |
| `kinferd` | the inference runtime: no key, no store, no network | `kuserd` only | a pair of pipes at spawn; kernel sandboxing on Linux |
| `ksyncd` | watches the local tree and triggers sync; no key | `kuserd` | the user socket with a bootstrap token |
| `kquicd` | the QUIC gateway: carries the peer listener's frames to the user daemon over the user socket and answers nothing; holds no key of Kotton's | remote devices; `kuserd` | QUIC in; the user socket out |
| `khttpd` | the HTTP and WebSocket gateway for a browser; holds a remote-origin token and can reach no local-tier verb | a browser; `kuserd` | HTTPS in; the user socket or a relayed circuit out |
| `kvaultd` | the storage and the mailbox, one program today (RFC 0007's two are not built): keeps sealed packs it cannot open and holds what is sent to its tenants; no apps, no display, no plaintext verb | devices, the relay, the landlord | QUIC with seven verbs; a local control socket; HTTP to a shelf |
| `kotton-relay` | circuits; no inbox | nodes, `kvaultd`, gateways; a relay it carries to | HTTP and one WebSocket route |
| `kotton`, `kctl` | the CLI and REPL for a user; the device-owner CLI | `kuserd`; `kdeviced` | the sockets, with a session token |

What runs depends on what starts it. The start script an install carries, `kotton-start`, and
`just desktop::run` run one `kuserd` and no `kdeviced`, and that one daemon loads every user
registered on the machine, so the keys of every unlocked user are in one process. Inside it,
users are kept apart by the session (each token names one user, and a request acts for the user
its token names), by each user's store under `users/<id>/` with a database of its own, and by
each user's keys. Started by `kdeviced`, a `kuserd` is told one user: it loads that user and no
other, refuses to create another, and listens on a socket named for that user, which `kotton`
reaches only when `KUSERD_IPC_NAME` names it and `kctl` dials by name. Either way, every
`kuserd` on a machine opens the two machine databases, reads the one peer port, and opens the
device's store under the install's base directory. `kdeviced` hands a supervised child no key and
registers none: the `kuserd` it starts are not supervised children, so they read the device's
key from the device's store themselves, and open each user's roots from that user's sealed
copy, under the passphrase that user gives. No Kotton process reads or writes a platform's secret
store, and a build check refuses a crate that depends on a library for one or names one's calls, the
bindings to the machine's hardware excepted. `kdeviced`, each `kuserd` it starts and their clients
run as one OS user, and the users a device serves are told apart by their keys, never by OS
accounts. On Unix each end holds that: `kdeviced` answers only its own OS user at its socket, and
`kctl` and `kuserd` say nothing to a device socket another OS user serves. A device daemon above
several OS accounts is not this design and would take an RFC of its own. Outside the daemons, `kctl`
keeps its operator key in the device's store and reaches it by one door, which takes `kdeviced`'s
challenge and answers the key's public half and a signature over the login message; `kotton device
reset` removes the base directory, the device's store with it, and nothing else: every file Kotton
keeps for the install is there. A key the machine's hardware made for Kotton stays in the hardware,
and what it was made to open goes with the directory; and `kvaultd` keeps its own key in the
device's store of its state directory, and its other entries and the admission keys of the relays it
stands at in plain files of its own beside it. One process per user on the path an install runs is
on the [not-built list](not-yet.md).

A user's directory on a device, `users/<id>/`, holds one tree that syncs and any number that do
not. `data/` is the tree a storage keeps once one is enrolled: every pass, join and recovery works
on it, and the daemon's own records sync in it. `drives/` holds the drives of the device's own (RFC
0002), each a sealed store of its own in a directory with a random name that is not the drive's
id, and `own-drives.sealed` is the record of them: each drive's id, its name, its directory and
when it was made, sealed under the user's key and in no tree a pass carries. A drive of the
device's own is in no table a mount is named from, so no pass, peer or storage can be handed one;
a change in one starts no pass and sends no frame to a watcher, and nothing is fetched for one.
Its content key and its path key are made from the user's two and the drive's id, inside `kuserd`,
each time it is opened, and are written nowhere and handed to no other process. So what rests in a
drive's directory opens as that drive and as nothing else, neither as another drive nor as the
tree in `data/`; where it does not open, that drive is refused in plain words, nothing in it is
changed, and the user's other drives open. A content id is the same in every drive of one user. A
drive of the device's own is opened only where its store rests in its directory on this device.
`kuserd` keeps each up beside `data/` and dials nothing to do it, with no storage enrolled: it
packs what is loose, lets go of deleted files after thirty days, makes one
snapshot of history past its term and compacts a drive's packs after a pass that packed something or made a
snapshot. Removing a user
removes their directory, and these with it. `config.toml` says which layout the directory has,
`layout = 2`: a directory that says another, or none, is refused in plain words before anything
is opened or written, and is left as it was. `kuserd` makes a user's first drive of the device's own when
their identity comes to the device, under fixed words, and answers the verbs that make, list, show
and rename one; no storage is told of one. Not built: a window that shows one, and a move of one to
a storage.

Every request on every socket has a trust tier, assigned in one exhaustive match: a new
request is a compile error until someone assigns it one. A remote caller of the user daemon is
answered by that daemon and by no process in front of it. A device is answered by the one
handshake, under a key the daemon holds, at the door it reached: the peer listener's, whether
its frames came over QUIC, a relay's circuit or `kquicd`, or a door the daemon opened on the
local network. One of a user's own devices is answered under that user's device key, for as
long as that user stands: from the moment their key can be read until their unlock ends, and a
connection admitted before then is answered nothing after it. A contact's device is answered
under the pair's key for the hour. A user daemon has no standing of its own: with no user
standing, the peer listener is bound and answers under no key. A browser is answered by the
ceremony of the browser's door, through `khttpd`.
A gateway carries frames it cannot open and holds none of a person's keys. From there each is
answered only the verbs its tier allows, a device as the peer the handshake named. Pairing's
socket is not such a door: a device that reaches it is answered by pairing's ceremony, under
TLS that carries no identity, and not by the handshake.

The REPL path builds and runs with no compositor, no guest app and no GTK (`just
headless::build`). The window adds `kuid`, the GPU renderer and the three bundled apps; the
daemon embeds the apps only when they exist, and their absence is an ordinary state.

An app may ask `kuserd` to save copies of files it was granted into a folder on the computer,
and the person picks the folder in the computer's own dialog, which `kuid` opens over that app's
window. The name of every file being saved is drawn by `kuid` on a card first, the dialog opens
only from that card, and no name is given to the dialog. The folder picked is `kuserd`'s authority to write beneath it, over nothing, for that one
transfer. An app may likewise ask for files to be brought into a folder it may write: the files
the person picks are `kuserd`'s authority to read them, for that one transfer, and it follows no
link out of them. Where a picked folder or file is goes from `kuid` to `kuserd` and no further:
to no app, no log and no store. `kuserd` takes `kuid`'s word for what was picked, as it
takes its word for what the person clicked: the compositor is trusted with both.

An app may likewise ask `kuserd` to copy or move a thing from one drive it holds a directory in to
another. `kuserd` opens it under the one drive's keys, seals it under the other's, checks, and for a
move deletes; nothing of the content passes through the app, its runner or `kuid`, and no dialog
opens, because both ends are the app's own grants, asked again at each file.

Where an app asks that one file it may write be opened in the computer's own program for its kind,
`kuserd` writes the working copy and brings each save back, and `kuid` asks the person on a card and
starts the program, which is given none of `kuid`'s streams or descriptors and none of Kotton's
environment, so nothing of the socket pair to `kuserd`; the app starts nothing and is told no path,
and the open stands on the app's grant and ends with it. Before it takes a person's keys, at a lock
and at its own quit, `kuserd` looks once more at each copy of theirs, within two seconds in all, and
brings back a save that has finished. Before the program is started it notes in the person's own
database that the app has a file open, and nothing of which, and an app whose open a lock, a quit or
a stop ended is told so once, when it next starts and asks. That is built on Linux, and not yet run
with a real program, or on Windows or macOS. Not built: an open is not ended by a grant that ends by
time or by count, and on Linux and macOS the person does not choose which program opens the file:
the one the computer uses for its kind does. On Windows they choose in the computer's own picker,
which is written and not yet run there.

An app may ask `kuserd` for the card a drive is made on, or for the card of a drive it writes the
whole of and this device keeps alone. The ask says which card and gives no text. `kuserd` takes it
only in answer to a click, a pointer release, or Enter or Space that it delivered itself, held to
its own record of the app's grants. `kuid` draws the card over that app's window. The name typed
goes from `kuid` to `kuserd` and no further: to no app, no log and no store but the drive's own
record. `kuserd` makes the drive, or renames the one it resolved at the ask, for the person the app
was started for, and takes `kuid`'s word for what the person typed, as it does for what they
clicked. The app is told nothing of the card. `kuid` holds each as it holds every card an app asks
for: one at a time, over the window that asked and gone with it, with every key and every use of the
pointer its own while it is up. Typing goes into the field at once; a button or Enter acts only once
the card has been in front of the person for half a second. A raise `kuid` does not show it answers
as not shown, and `kuserd` then makes nothing.

A whole frame that `kuid` cannot read as a request it knows is answered with an error in its turn,
and `kuid` stays up; `kuserd` takes that answer to a raise as not shown. A frame over the limit or
cut short ends `kuid`, because where the next one starts is not known.

## Crates

`core/` is privileged code, laid out by whose authority each crate acts on.

- **Mechanism, nobody's authority.** `common` (conventions and constants), `sys` (the
  platform abstraction), `pair` (the pairing handshake, with no I/O of its own), `proc`,
  `time`, `infer` (the inference mechanism).
- **Carriers.** `context` holds per-user and per-device data and handles, never behaviour.
  `devicekey` holds the type of a user's device key and nothing else; `identity`, `peer` and
  `device` name it and no other crate does.
- **Primitives.** `wire` (every wire format and persisted shape; the request and response
  enums live here and their surfaces are pinned to committed files, and a field that carries a
  token, a code, a credential or a key prints as `<redacted>` and crosses the wire unchanged),
  `schemas`, `crypto`, `net`, `fs`, `diag`, `ipc`.
- **Domains, one principal each.** `identity`, `peer`, `record`, `sealed` (address a store's
  objects without the means to open them), `store`, `sync`, `org` (an organisation that
  splits its key by threshold signing), `grant`, `msg`, `app`, `outbound`, `surface`,
  `secret`.
- **Two authorities in one crate.** `device`: its `runtime` acts on the machine's (the
  device's operational key and the one peer listener), its `users` module on that of each
  user the process serves (it resolves their roots, among them the device key the listener
  answers under while that user stands, and opens their stores). `kvaultd` presents the
  device's operational key as its own. A user daemon presents it to no drive and no other
  device: it stands, dials and pairs for each user under that user's device key, which is made
  for one identity on one device and is never the machine's. A user's device key is sealed
  in that user's copy as a fourth entry, under a key made from two parts: one made from the
  copy's unlock key, and a secret this device keeps for the copy in its own store, never in a
  platform's, under a random identifier the copy carries, so the store names nobody. Neither
  the credential with the copy nor the device's store alone opens it, so a copy opened without
  this device's store, moved or restored, opens to the user's roots and not the key, and that
  unlock says so; a recovery or a join gives the device a new key, and removing the user
  removes the secret. The key is read only while their unlock is open, so the doors
  their own devices reach, their reservations and the dials that prove it stand only then and
  are withdrawn when it closes. A device that joined an identity seals the same way, under the
  passphrase its person chooses for it at the join, before anything is dialled: where the join
  handed it the data keys, its copy lists them with the device key, and nothing else: a join
  hands no part of the identity's key. Where it handed none of the person's keys
  and no copy of theirs stands there, it seals the device key alone. A join writes none of
  what it seals to any store: each key goes from the hand to the seal and to memory, so that
  user stands there only while the unlock is open too. Where a copy of theirs already stands
  there, a join is dialled only where their device key reads and under the passphrase that copy
  is sealed under; one that then hands none of their keys keeps the copy as it was and writes
  no key. A create and a recovery seal from memory as a join does, so each that completes leaves a
  sealed copy. A person a device records and keeps no sealed copy for is named in the daemon's log
  at its start and told so at an unlock from the terminal, with the ways back: recover with their
  recovery words, or join again from another of their devices. Not built: the window saying so.
  `kuserd` builds `device` for its users and `kvaultd` for its pools, through the same module.
  Separating the two is on the [not-built list](not-yet.md).
- **Enforcement, which decides who is asking.** `session`, and the daemons above.
- **The sandbox.** `wasm`, which loads a component, satisfies its imports, and asks `kuserd`
  for what the app asks. It holds no grant: `kuserd` verifies an app's signed grants and runs
  the grant check on every file call, transfer and open outside. `wasm` is sent which
  interfaces the app has and until when it may open another app, and is told each drive the
  app reaches by a number of that one instance's: never a drive's id, a signed grant or a
  key, and, for an app that is not the desk, no identifier of the person. For the desk it is
  sent the roots of what its person keeps, each with its members' identifiers and where on
  this computer its files are.

`client/` has no authority of its own and asks: `kotton-client` (the SDK the CLI uses),
`shell` (the command engine, compiled natively for the REPL and as a guest for the window),
`cli`, `web-pair` (the browser's half of pairing), `record-file`.

`guest/` is confined code and is not in the workspace: `sdk/kotton-app` (the contract and
SDK), `apps/` (the project's own apps), `examples/` and `extensions/`.

`infra/relay` is the relay. `infra/release` is the installers and the start script. `tests/`
is the integration suite, which runs real daemons, a real `kvaultd` and a real relay on one
machine. `xtask/` is the build and check tooling.

A dependency rule between the regions is checked at build: `core` may not depend on `client`
or `guest`, and `client` may not depend on `guest`.

## Where to look first

- `core/wire/src/ipc/` for everything the daemon can be asked.
- `core/kuserd/src/agent/` for what it does about each request.
- `core/store` and `core/sealed` for how a thing is kept.
- `core/msg` for conversations and sharing.
- `core/kvaultd` and `infra/relay` for the rented instances.
- `client/shell/src/commands/` for every verb a person types.
- `tests/tests/suite/` for how the whole thing is exercised end to end.
