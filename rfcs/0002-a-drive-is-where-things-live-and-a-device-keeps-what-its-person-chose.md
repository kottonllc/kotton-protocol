# 0002: A drive is where things live, and a device keeps what its person chose

## Context

Replication is by location today. A named root has members, the devices that hold its key, and
targets, the places it is kept; a person adds a storage as a target with `sync add`, and the
engine runs one worker per target. A mount records pins and a cache budget that nothing yet
enforces. So the pieces of a drive exist, some as records. What is not decided is the model they
serve: members replicate to one another as well as to targets, the bare `sync` verb fans out to
every node the person has paired, the first-release page says a second device "brings the
other's things", and enrolling a storage asks "keep your things here too?". A person reading
those sees a mesh that copies everything everywhere, with the storage as one more node.

Identity rides in the transport. Devices speak QUIC with mutual TLS, each certificate derived
from the device's identity-bound key, and a node accepts connections only from the devices it
has paired with. That is one handshake for QUIC. Pairing itself is a committed ephemeral key
exchange a person confirms by comparing six digits, which introduces a device's key to the set;
the browser's door signs that exchange's transcript under a device key because a browser has no
QUIC. So a device proves itself one way over QUIC and another way where QUIC is absent.

What, then, is the storage model: where things live, what a device holds, how a device proves
itself to a drive, and how it reaches one?

## Decision

**A drive is where a person's things live.** A drive is a tenancy on a storage, unless its
person keeps it on their devices alone (below): the storage keeps sealed packs it cannot open,
for the tenants it admits, and a person's drive is their tenancy on one, whether they run the
storage at home or rent it. A person may have several drives, on one storage or many; anything
may be kept in one. Each is a tree the storage keeps for the tenancy, and a device names a drive
by the storage's key, the tenancy and the tree, wherever the storage runs. A storage is one of
two programs a host may run for a person (RFC 0007); the other, a mailbox, holds what is sent to
a person until a device of theirs collects it, keeps no drive, and is handed nothing of one, its
listing included. A device keeps two places for a person, where what is sent to them waits and
where each drive is kept, and the two may be at one host.

**A drive's name is sealed at the storage that keeps it.** A drive's existence cannot be a
record inside it, since a device must know a drive is there before it can read anything in it.
So a device seals the person's name for a drive under the person's key, with the tree as
associated data, and the storage keeps the sealed name beside the tree and hands it back when
asked which drives the tenancy has. What is sealed is the name and the drive's id, minted at
random once, when the drive is made, but for the first drive's, and sealed with every copy a
move makes; a name sealed under a second domain, for an unfinished move, marks a tree a move has
begun, which is not a drive. The storage holds only its own id for the tree, minted fresh for
every storage the drive is kept on, so no two landlords hold an identifier in common for one
drive. The drive's id names no storage, so it says nothing of a first landlord. A device learns
the person's drives from the storages it reaches: a storage's listing, its names opened under
the person's key, is the authority for which drives that storage keeps, and a device reads it
after every pass with that storage and whenever it is asked for its drives, so a drive made or
moved on one device is known to the others at their next pass. A device passes with a storage
when its person changes a drive there, and when another of their devices leaves it a note that
one changed, which waits at the person's mailbox as anything sent to them does (RFC 0007); a
storage tells nobody. Two finished copies that share an id are one drive kept twice, as a move
leaves it for a moment; two that do not are two drives. The person's first drive is named
`personal`. It is made at the first storage the person enrols, by the device that enrols it, and
the person runs no verb for it: its name is sealed there like any drive's, it lives on that one
storage until a move carries it, and each device's local tree is its view of it, whole or on
demand as its pins say, wherever it lives. Its id is the one constant id, `first`, kept inside
the sealed name as every id is and opened by no storage, so that every device of the person's
finds from a storage's listing alone which drive its local tree is a view of; in nothing else is
it set apart, and it moves, is pinned and is claimed whole as any drive is. A storage enrolled
after the first is a place for drives: it holds nothing of the person's until a drive is made or
moved there. A device makes `personal` only when no listing it reaches carries `first`, so two
devices apart from each other may each make one, and then two finished trees carry `first` with
no move begun between them. They are not one drive kept twice. A device that finds both keeps
syncing with the one it synced with before, or with neither until its person chooses, and tells
the person; the person names one `personal`, and the other is resealed by that device under a
fresh random id and a name the person gives it, as a drive like any other. A verb that merges
two drives is left open.

**A person may keep a drive on their devices and at no storage.** Such a drive is a device-only
folder. Nothing of it is held at a storage, sealed or not: its tree is kept by the devices of
the person's that keep it whole, and a device that fetches on demand fetches from one of those.
The choice is made of a drive, when it is made or by a move, and holds for everything in it: a
folder is kept where its drive is kept, and a verb that would set a folder otherwise is refused
and names the drive. A storage is the default, and a drive is device-only only where its person
said so; where a person has enrolled no storage, `personal` is device-only, made by their first
device, and a device admitted later takes it from the device that admits it. A person's devices
pass a device-only folder's changes to each other directly, each admitting the other by the
identity's log (RFC 0005) and answering it what a storage answers a device for a drive, for a
device-only folder and for nothing else. The device that changed it sends the person's own
mailbox a sealed note, as for any drive (RFC 0007), and a device passes when a note arrives,
when it comes to stand inside an unlock and at each unlock. Nobody orders the changes: every
device that holds the key resolves the same history to the same state, as it does for a drive a
storage keeps. The two devices must reach each other on one network. A pass where only a relay
joins them is not built: RFC 0007 gives a device no door of its own for another device of its
person to come to, and until one is written a pass is on one network alone. A device that keeps
a device-only folder whole lets go of none of its history, since how long a change must be kept
so that a device that was off can still take it is not decided. Before a drive is made or set
device-only its person is told what that gives up: two devices must be on, unlocked and on one
network at once for a change to pass, a device that is off has what it had, and losing every
device that keeps the folder whole loses the folder. A storage enrolled for the recovery copy
alone keeps the identity's log and the sealed copy recovery needs, and no drive: it brings a
person's identity and keys back to a new device, and nothing of a device-only folder. The
setting is changed either way by a move, from a device that keeps the drive whole: to a storage,
which then keeps it as it keeps any drive, or from one, whose tree is retired once that device
holds all of it. The storage removes a retired tree as it removes anything a tenant asks it to:
on an act signed as the count in force in the person's log asks, and at counts of one after a
wait in which it can be cancelled (RFC 0007).

**A device keeps what its person chose.** For each drive and each folder, the person says
whether this device keeps a local copy or fetches on demand; the pin settings are that choice,
`pin` is the verb that sets it, and the mount's cache budget is the room the device gives it.
Sync is a device keeping its chosen folders current with the drive: it sends its changes to the
drive and takes the drive's changes for the folders it keeps. A device is not a target of
another device; devices replicate to drives, and read from them, and a device-only folder is the
one drive a device answers for. The bare `sync` verb syncs this device's drives, not every node.

**Each side proves itself under its key, in the protocol.** Pairing introduces a device's key to
a person's set, as it does now. After that, every connection a device opens to a drive or to
another device begins with a handshake under both keys, defined by the protocol and run the same
way over every transport: each side shows that it holds its own key, a device for itself and a
drive or the other device for itself, so nothing standing between them, a relay included, can
answer as either. An ephemeral exchange keys the channel first, and a durable key crosses only
inside it or not at all, so the path sees ephemeral values, authentication tags and ciphertext
and never a durable key (RFC 0005 is the handshake). The transport need add no confidentiality
of its own, and a relay or a nearby listener learns no more of who is talking than it does now.
A drive serves a connection only from a key in the set it admits, but for the one answer it
gives a recovery claim, and a key removed from the set is refused at its next connection once
the drive holds the removal (RFC 0005). A transport carries bytes and confers no identity: QUIC
on a local network or across the internet, a circuit through a relay, and a link such as
Bluetooth are transports, and a drive is reached over any of them the same way. Which of them a
device takes to a drive kept on a host is RFC 0007's: a relay's circuit, unless its person set
the device otherwise. The QUIC path
that exists is the first transport, and until the handshake exists it keeps its mutual TLS.

**The relay joins what cannot reach each other directly.** It carries circuits and holds
nothing past delivery, as RFC 0001's row says; in this model the circuit a device needs most is
the one to its drive.

**Devices know each other, and a person may hand one device's things to another directly.**
Pairing and admission stay, and a device recognises the person's other devices. Recognition is
the identity layer, not replication. An act between two devices with no drive between them is a
verb the person invokes, one at a time, over the same transports. The first such verb is a
transfer. On one device a person names something that device holds, a file or folder from its
local tree or from a folder it keeps, and one of their other devices. The two must reach each
other directly, on one network; a transfer is refused when only a relay joins them, and a link
such as Bluetooth joins them when a transport for it exists. The receiving device asks its
person: where it has a compositor, the compositor draws the prompt, as it draws every prompt an
app must never draw; where it has only a terminal session, the daemon asks there; a device with
nobody to answer refuses when the offer times out. The person says where the bytes land. They
cross under whatever proves identity on that transport at the time, mutual TLS on the QUIC path
today and the protocol's handshake once it exists, and the two devices are in no standing
relationship afterwards: the receiving device is not a target of the sending one. What landed
is the receiver's, and if it landed in a folder the receiver keeps on a drive, the receiver's
own sync carries it there as it carries any change. The protocol defines the offer, the
acceptance, the refusal and the stream. It is built on the QUIC path that exists, right after
the model's edges above.

**Exit.** A person's things are on their drives, and a hosted drive is held by a landlord who
can decline to serve. Principle XIII is kept by one means the person alone controls: a device
that keeps every folder of a drive holds the whole of it, and needs nobody. Every device of the
person's sees every drive they have, by default; a device's aperture, set at pairing, may narrow
that. What differs otherwise is whether a device keeps a drive whole or fetches on demand. Each
device has one default for the drives it has not been told about, and a person sets a drive or a
folder the other way on that device: the nearest setting wins, a folder's over its drive's over
the device's default, and `default` at any level means follow the one above; the first device's
default is whole and a device paired later defaults to on demand, and a person may choose
otherwise on any of them. Whatever its default, the device that creates a drive keeps that drive
whole until told otherwise, so something holds the whole from the first day. Whenever no device
of the person's keeps a drive whole, the person is told so, where they choose what each device
keeps; when a device that keeps a drive whole runs short of room, it says so and names the
setting that keeps less. One verb collects: a person tells any device to keep a drive whole, and
it fetches what it lacks. A device's pin settings, its default and its exceptions, are its own:
they are kept on that device, and nothing of them replicates. What a device publishes is one
claim for each drive it keeps whole, that this device keeps this drive whole: a sealed record in
that drive, written by that device alone, withdrawn when the device stops keeping the drive
whole, and counted for nothing once the device is removed. The telling, and which devices keep a
drive whole, are read from the claims and nothing else, and the drive learns nothing from them.
A device fetches a drive's index before it consults any claim or setting, so neither can
withhold the index. This is the shape a person knows from the switch other services give each
device, keep on this device or online only; the telling is the one thing those lack, because
here the keeper of record is the person's own device, not the service. Two more things help and
are not exits: a drive may be exported whole, sealed, to another drive or a disk, which needs
the landlord to be serving; and a person may have several drives, which are as full as something
filled them. The first release has the default, the telling and the collecting verb; the export
is the drive's verbs' when `kotton-storage` is cut.

**The types.** A claim is one record per device and drive, in that drive: the device, by the
identifier of the key it presents, and the drive it is about, and nothing else; that it exists
is the claim. A pin setting is the device's own and is never sent to another device or a
storage. A drive, as a device describes it to its person, is its id, its name, the storage or
storages that keep it, its size as each storage last said, the devices that claim it whole, and
whether a move of it is unfinished. A drive's sealed name is its name and its id.

## Consequences

- One path to design and hold: device to drive, with the same verbs answered by a device for a
  device-only folder and for nothing else. Member-to-member replication and the bare `sync`
  verb's fan-out leave the engine.
- The person's choices are the policy. A device holds the folders it was told to keep; a device
  with no reachable drive has those and nothing else, as every drive a person has used behaves.
- A drive orders what it receives; devices that hold the key resolve what the order means. A
  drive that cannot read a pack cannot merge it. What a drive retains of older versions is the
  drive's verbs' question, when `kotton-storage` is cut, and with it whether a storage lets go
  of older versions on one device's asking or by the rule RFC 0007 gives a removal.
- A second device joins by being paired; it sees every drive on demand, and is told which to
  keep whole. The first-release page's line for a second device says that, and `enrol` stops
  asking whether to keep things on a storage: a storage is where things are kept.
- One handshake replaces one and a half. Mutual TLS stops carrying identity, so a drive may be
  reached over a transport that cannot do it, and a storage behind a TLS terminator is one
  implementation among any. On the QUIC path two key exchanges then run, QUIC's own beneath the
  protocol's; that cost is accepted for one identity story over every transport. "Nothing
  listens for strangers" becomes "nothing answers a stranger past the handshake", and the threat
  model says so when the system changes.
- The relay learns no more of a circuit than it does now: its two ends, as handles. What a
  relay learns when it carries for a device that stands at it is RFC 0007's.
- A landlord holds only the drives the person put there, so two landlords do not each hold a
  complete copy whose sizes and timings match. Redundancy across storages is a thing the person
  does, by export or by a later verb, not a default: the device that makes `personal` keeps it
  whole until told otherwise, the telling says when no device keeps it, and losing the one
  storage a drive lives on loses it unless a device keeps it whole. How a device that keeps a
  drive whole places it on a storage when the drive's storage is gone is a later verb, left
  open.
- A storage learns how many drives a tenant has and the size of each, which it sees already, and
  never their names or their ids; a move shows the two landlords a tree of one size appearing at
  one and leaving the other, so size and timing remain the leak the threat model names. Whoever
  opens the person's key learns each drive's name and id, and from the id nothing of where the
  drive was first kept.
- A drive is moved or made by one device at a time. The storage that keeps a tree holds a lease
  on it, in memory only, for the device moving it; the tree refuses writes from the person's
  other devices while the lease is held, and a retire is refused without it. A device making a
  drive holds a lease for the person at one storage. A refused write stays on its device and
  goes at its next pass. The lease names no drive, is shared with no other landlord and outlives
  no restart, so the storage learns only that some device of the tenant is moving or making a
  drive.
- A device's settings never leave it: its folders and its default are on it alone, and a device
  wiped and paired again comes back to on demand. A drive's claims go where the drive goes, so
  a move or an export carries them, and a drive retired by a move, or deleted when a verb for
  that exists, leaves no claim behind. A claim withdrawn is a delete and replicates as one, or
  a device that let a drive go would still be counted. A person's claims in a drive are sealed
  under that person's key, and under no key a drive's holders would share.
- Two of a person's devices on different networks have no direct verb; what one is to hand the
  other goes by way of a drive a storage keeps. A device-only folder does not pass between them
  until they share a network: that is what the folder costs, its person is told so before it is
  set, and whether a relay may join two devices of one person is left open, with the reason this
  page refuses a transfer there, which it does not give.
- A device-only folder leaves a storage's host nothing of the folder: no bytes, no sizes and no
  times. The person's mailbox is still handed a sealed note when it changes, as it is for any
  drive (RFC 0007). What the folder's history costs a device grows until a rule for letting go
  of it is decided, left open.
- The direct transfer is the first nearby-device verb. Two devices on one network sharing a
  fetch, or working together with no drive reachable, are later verbs on the same layers, each
  decided by its own RFC; nothing here forecloses them.

## Reaches

- `kotton`: the sync engine (members are not targets), the peer listener in the user daemon,
  which holds the key and answers the handshake, and `kquicd`, which carries its frames and
  answers nothing (RFC 0005; mutual TLS kept until the handshake exists), the drive's verbs in
  `kvaultd` (today a storage keeps one pool per tenant; several drives for one person on one
  storage is new work there), the pins and budget the daemon enforces, the claims a device keeps
  a drive whole as records and the fetch that collects a drive whole, the two notices, `enrol`,
  and the daemon's side of the transfer: the offer received, the prompt asked, the bytes placed.
- `kotton-cli`: the pin policy's verbs and its default as a setting, the collecting verb, the
  bare `sync`, and the transfer verb.
- `kotton-dist`: the nine lines' second-device line.
- `kotton-protocol`: the handshake, the drive's verbs, the pin policy's types, and the
  transfer's offer, acceptance, refusal and stream, the record a claim is, the drive as a device
  describes it and the form of its sealed name, and the question a daemon puts to a terminal
  session and its answer, shipping in the first tag, `v0.1.0`, which follows the golden-encoding
  check, or in a patch after it, since each is a new request.
- `kotton-compositor`: the transfer's prompt, where a device has one. `kotton-desktop`: the
  pin settings and the collecting verb as a surface, one desktop among any.
- `kotton-relay`, `kotton-storage` and `kotton-mailbox` when cut.
- `design/processes.md` and `design/threat-model.md` here describe the system as it is and are
  corrected in the pull request that changes it.
