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

A person's files are in one drive today, and the person did not make it. The reference makes a
drive named `personal` at the first storage a person enrols, each device's local tree is its
view of that drive, and `drive create` makes a drive that no device keeps a tree of. So before
the person has said anything, everything they have is one thing, in one place, and the place is
a storage. A person already decides where a thing lives: on this computer, on that one, on a
disk at home, with a service. Nothing in the model lets them say so.

What, then, is the storage model: where things live and who says where, what a device holds, how
a device proves itself to a drive, and how it reaches one?

## Decision

**A drive is where a person's things live, and its person says where it is kept.** A drive is a
tree of a person's things under a name that is theirs to give. A person has as many as they make,
and anything may be kept in one. Where a drive is kept is its person's choice, made when the drive
is made and changed only by a move of it, and it is one of three: on one device, at a storage, or on
several of the person's devices and at no storage, which is a device-only folder (below). Whichever
it is, a drive has a keeper that holds the whole of it, always: the device, for a drive on one
device; the storage, for a drive at a storage, which may run on a computer of the person's or at a
host; and for a device-only folder a device that keeps it whole, of which there is always one. A
keeper is not offered on demand. To free one, its person moves the drive to another keeper, and the
one left lets go only once the other holds all of it. The software picks none of the three for them,
but for a device's own first drive, which is kept on that device: a verb that makes a drive and is
not told where is refused and names the choices. No drive but a
device's own first is made for a person without their act, and nothing is moved or copied from one
drive to another unless the person does it. A new thing starts in the drive its person puts it in.

**A device is given a drive of its own when a person's identity comes to it.** When a person's
identity first comes to a device, made there, joined from another of their devices or recovered, the
device makes a drive for them and asks nothing. The drive starts under plain words for a computer,
the same on every device of its kind, with a number after the words where a drive that device
already shows the person is called that. The words say nothing of the device or of its person, and
the person renames the drive when they like. Where the drive cannot be made the identity still
comes, the device says so, and its person makes one when they like. The drive is kept on that device and at no
storage. Its tree, its name and its id are in the person's store on that device. Its name and its id
are sealed under the person's key. Its tree is sealed under two keys of the drive's own, one for
content and one for paths, each made from the person's key of that kind and the drive's id: the
device makes them when it opens the drive and writes them nowhere, so a person holds and recovers
the keys they did before, and what rests where one drive is kept opens as that drive and as no
other. A thing's content id is the same in every drive of its person's. Nothing of the drive is held
anywhere else, sealed or not: no storage is told of it, no note of a change to it goes to the
person's mailbox, no claim is written for it, and no other device of the person's is told that it
exists. Two people at one device have a drive each, and neither's says anything of the other
(Principle XIV). A person may make more drives on a device, and each is the same kind of thing as
the first, which is set apart in nothing: it is renamed, moved and, when a verb for that exists,
deleted as any drive is, and the device makes no other unasked, so a device may come to have none. A
device joined to the person's others takes no drive and nothing of one from the device that admits
it: it learns the person's mailbox and storages as RFC 0007 has it, sees the drives those storages
keep, and its own drive starts empty. A drive of a device's own is whole on that device by what it
is and has no pin setting. It is one copy, and where a device shows such a drive it says so, "one
copy, on this device", as a fact about the drive beside its name and not as a question asked before
the drive is made: losing the device loses the drive. A phrase recovers a person's identity, their
keys and the drives a storage keeps, and nothing of a device's own drive. A device's own drive is a
store of its own beside the tree a storage keeps and is never that tree, so a storage enrolled later
finds nothing of it there and nothing is moved to make room. No release has gone out, so a person's
folder laid out before this is not carried over: the device says in plain words that it does not
open it, and changes nothing in it. Built: the store of a device's own drive, its record, its
upkeep, its going when its person leaves the device, the verbs that make, name and list one, the
making of the first when an identity comes to the device, and the line that says it is one copy,
where the terminal makes or lists one. Not built: a window that says the first could not be made,
which the terminal alone says.

**A drive kept at a storage is a tenancy there.** The storage keeps sealed packs it cannot open,
for the tenants it admits, whether a person runs the storage at home or rents it. A person may
have several drives on one storage or many. Each is a tree the storage keeps for the tenancy,
and a device names such a drive by the storage's key, the tenancy and the tree, wherever the
storage runs. Every device of the person's sees it, and it is the same drive on each: a change
one device makes is taken by the others at their next pass. A storage is one of two programs a
host may run for a person (RFC 0007); the other, a mailbox, holds what is sent to a person until
a device of theirs collects it, keeps no drive, and is handed nothing of one, its listing
included. A device keeps two places for a person, where what is sent to them waits and which
storage keeps each drive that one does, and the two may be at one host. A storage a person
enrols is a place for drives: it keeps the identity's log and the sealed copy recovery needs
from its enrolment until it is left, whether or not it keeps a drive, and no drive until the
person makes one there or moves one there. A move that takes its last drive away leaves the copy
where it is. Once a storage is enrolled, but one enrolled for the recovery copy alone, what a
person's devices need to know each other, and whatever else is the system's own and sealed under
the person's key, is kept current through it with no act of the person's; only the person's
things wait for their say, and the storage holds nothing readable of either. The protocol names
no carrier for the system's own but the log. As the reference does it today, the daemon's sealed
records, the set of the person's devices and the marks of what was read among them, sync in the
store it keeps for `personal`; what carries them where no drive a storage keeps is made unasked is
not decided.

**A drive's name is its person's, and is sealed where the drive is kept.** A person names a drive
what they like and renames it when they like. The software gives one name alone, the fixed words a
device's own first drive starts under, which its person may change as any other, and no name means
anything to it. A drive's existence cannot be a record inside it, since a device must know a drive
is there before it can read anything in it. So for a drive a storage keeps, a device seals the
person's name for it under the person's key, with the tree as associated data, and the storage keeps
the sealed name beside the tree and hands it back when asked which drives the tenancy has; a rename
seals the new name in its place. What is sealed is the name and the drive's id, minted at random
once, when the drive is made, and sealed with every copy a move makes; a name sealed under a second
domain, for an unfinished move, marks a tree a move has begun, which is not a drive. The storage
holds only its own id for the tree, minted fresh for every storage the drive is kept on, so no two
landlords hold an identifier in common for one drive. The drive's id names no storage and no device,
so it says nothing of where the drive was first kept. A device learns the drives a storage keeps
from the storages it reaches: a storage's listing, its names opened under the person's key, is the
authority for which drives that storage keeps, and a device reads it after every pass with that
storage and whenever it is asked for its drives, so a drive made, renamed or moved on one device is
known to the others at their next pass. A device passes with a storage when its person changes a
drive there, and when another of their devices leaves it a note that one changed, which waits at the
person's mailbox as anything sent to them does (RFC 0007); a storage tells nobody that did not
ask, and a device that holds a channel open to one passes when it answers that something
changed (RFC 0007). Two finished
copies that share an id are one drive kept twice, as a move leaves it for a moment; two that do not
are two drives. No id is constant and no drive is the first. The id `first` is minted by no device,
and a sealed name that carries it names a drive like any other, under the name sealed with it. What
marks a move is a retire pending at the storage left; two finished trees that both carry `first`
with none pending are two drives and not one kept twice. A device that finds both keeps syncing with
the one it synced with before, or with neither until its person chooses, and tells the person; the
person picks which of the two is resealed, by that device, under a fresh random id and a name they
give it. A device shows its person no two drives under one name: a making, a rename or a move that
would is refused and says so, and where a drive a storage keeps arrives under the name of a drive
the device already shows, the device says so and tells the two apart by where each is kept until one
is renamed. A verb that merges two drives is left open.

**A thing is in one drive, and moving it is its person's verb.** A copy from one drive to another
makes a second thing: nothing joins the two afterwards, a change to one is not a change to the
other, and a device does not show them as one thing in two places. A move from one drive to another
copies the thing to the drive it goes to, checks on this device, by content id, that that drive
holds the whole of it, whoever keeps that drive, and only then removes it from the drive it left, as
a delete there. The check waits on no storage. Where a storage keeps the drive it went to, the
device keeps what came in until the storage has answered that it holds it, whatever the device was
told to keep. A move cut off leaves the thing where it was and may leave a copy where it was going;
it never leaves neither. A thing's earlier versions stay in the drive they were made in. Moving a
drive is another verb and changes its keeper, not what is in it, at any time its person likes. It is
run from a device that holds the whole of the drive: to a storage, which then keeps it as it keeps
any drive, and every device of the person's then sees it; from one storage to another; or from a
storage, to that device's own keeping or to a device-only folder. The keeper left lets go only once
the new one holds all of it: a tree at a storage is retired then, and a device that was the keeper
may then be set to on demand.
A move from one storage to another carries what recovery needs before it carries the drive.
Before anything of the drive is copied, the device reads the identity's log and the sealed
copies recovery needs as the storage left serves them, and sets them beside its own. Of the two
logs one must be the beginning of the other, and the device hands the new storage the longer,
which that storage checks for itself, event by event, as it checks any log. A sealed copy
carries the event of the log it was made at and the identity's signature over that event, the
words the copy is filed under and the copy as sealed (RFC 0010), so whoever holds the log checks
a copy against it and opens nothing. With the log the device hands its own sealed copies and
those the storage left holds that it has checked against the log, of each only what the log
still answers a claim for, and each sealed as it is. For a set of words a storage keeps a copy
its person's identity signed over one it cannot check, and otherwise the one it had. The device
then reads them back and goes on only where the new storage serves that log, and each of those
copies byte for byte as one of the two held it. The device holds no words: it compares sealed
bytes and opens nothing. The move is refused, with nothing of the drive moved and nothing
retired, where the two logs are not one the beginning of the other, where the new storage holds
a log longer than both, where the only copy for a set of words is one the device cannot check,
where a copy filed under no words is one it cannot check and the device holds no copy of its
own, and where the new storage does not serve back what it was handed; the person is told that
the drive is kept where it was. A move cut off and run again makes the same check before the
storage left lets go. So the storage left retires nothing until the new one serves every sealed
copy that the device held or checked. A copy made before this carries no signature, and the
device that made it and holds the identity signs it when it next hands its copies to a storage.
One a device took from a storage with no signature it hands on as it came. The storage left is
not left by the move: it keeps the log and its copies, above, until its person leaves it.
A move from a storage to one device's own keeping leaves every other
device what it holds, changes it had not sent included: each shows the drive as kept nowhere it
reaches, and lets go of what it holds only on its person's word. The move says before it runs that
changes other devices have not sent are not in it. The drive keeps its id and its name. The storage
removes a retired tree as it removes anything a tenant asks it to: on an act signed as the count in
force in the person's log asks, and at counts of one after a wait in which it can be cancelled (RFC
0007).

**Where a person's contacts are kept is open, and is settled before messaging is built on this
model.** Every device of a person's must know the same contacts. A device stands at a contact's
doors by the key made for that contact; whichever device carries first takes what waits at the
mailbox, and what it files is read by the others; and a device that recovers stands at the doors
the person's contacts already open and reads what was filed (RFC 0007). So a person's contacts,
what is filed and their names for keys cannot be kept where one device alone sees them. Where
they are kept is not decided here. Two candidates stand beside each other: one drive, which is
the person's setting, asked for when a second device or a mailbox is added; or the set travels
with the identity itself, as the data keys do. Until one is chosen, "the drive that keeps its
person's contacts" names wherever that is. The keychain and what an app writes are things, each
kept in the drive it was put in (RFC 0003), and the access log is kept on the device that made
it.

**A person may keep a drive on several of their devices and at no storage.** Such a drive is a
device-only folder. It is not a device's own drive: every device of the person's sees a
device-only folder, as it sees a drive a storage keeps, and the devices that keep it whole
answer the others for it, where a device's own drive is seen and kept by one device and answered
for to nobody. Nothing of a device-only folder is held at a storage, sealed or not: its tree is
kept by the devices of the person's that keep it whole, and a device that fetches on demand
fetches from one of those. The choice is made of a drive, when it is made or by a move, and
holds for everything in it: a folder is kept where its drive is kept, and a verb that would set
a folder otherwise is refused and names the drive. A device-only folder is not built. A person's
devices pass a device-only folder's changes to each other directly, each admitting the other by
the identity's log (RFC 0005) and answering it what a storage answers a device for a drive, for
a device-only folder and for nothing else. The device that changed it sends the person's own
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
person's identity and keys back to a new device, and nothing of a device-only folder. The last
device that keeps a device-only folder whole is its keeper and is not set to on demand: the verb
is refused and names the move. A drive is made a device-only folder, or a device-only folder
moved to a storage or to one device's own keeping, by a move of the drive, as above.

**A device keeps what its person chose.** For each drive a storage keeps and each device-only
folder, and for each folder in one, the person says whether this device keeps a local copy or
fetches on demand; the pin settings are that choice, `pin` is the verb that sets it, and the
mount's cache budget is the room the device gives it. Sync is a device keeping its chosen
folders current with the drive: it sends its changes to the drive and takes the drive's changes
for the folders it keeps. A device is not a target of another device; devices replicate to
drives, and read from them, and a device-only folder is the one drive a device answers for. A
device's own drive syncs with nothing. The bare `sync` verb syncs this device's drives, not
every node.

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
transfer. On one device a person names something that device holds, a file or folder from a
drive of its own or from a folder it keeps, and one of their other devices. The two must reach
each other directly, on one network; a transfer is refused when only a relay joins them, and a
link such as Bluetooth joins them when a transport for it exists. The receiving device asks its
person: where it has a compositor, the compositor draws the prompt, as it draws every prompt an
app must never draw; where it has only a terminal session, the daemon asks there; a device with
nobody to answer refuses when the offer times out. The person says where the bytes land, in a
drive of the receiving device's own or in any drive it sees. They cross under whatever proves
identity on that transport at the time, mutual TLS on the QUIC path today and the protocol's
handshake once it exists, and the two devices are in no standing relationship afterwards: the
receiving device is not a target of the sending one. What landed is a second thing, in the drive
it landed in, and the sender keeps what it had; if it landed in a folder the receiving device
keeps on a drive, that device's own sync carries it there as it carries any change. The protocol
defines the offer, the acceptance, the refusal and the stream. It is built on the QUIC path that
exists, right after the model's edges above.

**Exit.** A person's things are on their drives, and a hosted drive is held by a landlord who
can decline to serve. Principle XIII is kept by one means the person alone controls: a device
that keeps every folder of a drive holds the whole of it, and needs nobody. A device's own drive
is whole on its device from the day it is made, and a drive whose keeper is a storage on a
computer of the person's is whole there. Every device of the person's sees every drive a storage
keeps for them and every device-only folder, by default; a device's aperture, set at pairing,
may narrow that. To see a drive is to list it for the person: a drive a device has not answered
for is listed there, and is given to no app there. What differs otherwise is whether a device
keeps such a drive whole or fetches on demand. The software picks neither. When such a drive
first shows on a device, at its making or from a storage's listing, the device asks its person
which, and until they answer it fetches the drive's index and nothing else. An open or a `cat`
at a terminal then fetches that one thing and keeps nothing of it, and the question stands. A
device with nobody to answer stays unanswered until `pin` sets the drive whole or on demand; no
wait ends in either answer, and no setting but the drive's own answers for it. The answer is
changed on that device at any time, either way: a drive kept whole that has grown is set to on
demand, and the device lets go of what it need not hold; one on demand is set to whole, and the
device fetches what it lacks. The answer is taken back on that device, on its person's word,
at any time, and is taken at once, whether or not the drive's keeper can be reached. The drive
is then given to no app there, and the device withdraws its claim where it made one. It sends
what it has not sent, and lets go of each of the person's things in the drive once the drive's
keeper has answered that it holds it; what the keeper does not yet hold the device keeps until
it does, however long that is, and tells its person so. The drive is unanswered on that device
again: listed, its index kept, its changes passed both ways, and the question stands. Where a
storage on a computer of the person's keeps a drive, a device of theirs on that computer does
not take its answer back for it, and neither does the last device that keeps a device-only
folder whole. A drive leaves its keeper by a move. A person may give a device a default, and
none is set until they set it. It says how the device holds a drive it has answered for whose
own setting is `default`, and it answers for no drive. `pin <drive> default` is refused where
the device has no default, and names `pin default`. The nearest setting wins, a folder's over
its drive's over the device's default, and `default` at any level means follow the one above.
The drive's keeper is not a device's setting: the storage holds the whole whatever each device
was told, and which storage that is is changed at any time by a move.
A drive moved from a device to a storage is whole on that device still, and stays so until its
person says otherwise. Whenever no device of the person's keeps a drive whole, the person is
shown that, where they choose what each device keeps: that the only whole copy is at the storage
that keeps it, which is named, and, where a host runs that storage, that it is at a host. A
choice that would leave it so says so as it is made, by the claims this device holds, and is
taken all the same: it is a fact shown, not a question the device must be answered before it
obeys. When a device that keeps a drive whole runs short of room, it says so and names the
setting that keeps less. One verb collects: a person tells any device to keep a drive whole, and
it fetches what it lacks. A device's pin settings, its default and its exceptions, are its own:
they are kept on that device, and nothing of them replicates. Which drives a device has answered
for is its own in the same way, kept there by each drive's id and sent nowhere. What a device
publishes is one claim for each drive it keeps whole, that this device keeps this drive whole: a
sealed record in that drive, written by that device alone, withdrawn when the device stops keeping
the drive whole, and counted for nothing once the device is removed. The telling, and which devices
keep a drive whole, are read from the claims and nothing else, and the drive learns nothing from
them. A device fetches a drive's index before it consults any claim or setting, so neither can
withhold the index. This is the shape a person knows from the switch other services give each
device, keep on this device or online only; the telling is the one thing those lack, because here a
whole copy can be on the person's own device, and they are shown when none is. Two more things help
and are not exits: a drive may be exported whole, sealed, to another drive or a disk, which needs
the landlord to be serving; and a person may have several drives, which are as full as something
filled them. The first release has the asking, the telling and the collecting verb; the export is
the drive's verbs' when `kotton-storage` is cut.

**The types.** A claim is one record per device and drive, in that drive: the device, by the
identifier of the key it presents, and the drive it is about, and nothing else; that it exists
is the claim. A pin setting is the device's own and is never sent to another device or a
storage. A drive, as a device describes it to its person, is its id, its name, where it is kept,
which is this device alone, the storage or storages that keep it, or the devices that keep a
device-only folder, its size, as each storage last said where a storage keeps it, the devices
that claim it whole, and whether a move of it is unfinished. A device describes no drive of
another device's own. A drive's sealed name is its name and its id, kept at the storage for a
drive a storage keeps and in the person's store on the device for a drive of the device's own.

## Consequences

- One path to design and hold: device to drive, with the same verbs answered by a device for a
  device-only folder and for nothing else. Member-to-member replication and the bare `sync`
  verb's fan-out leave the engine.
- The person's choices are the policy: which drive a thing is in, which keeper holds each drive,
  and what each device keeps of the drives it sees, each changed when they like. A device holds
  its own drives and the folders it was told to keep; a device with no reachable drive has those
  and nothing else, as every drive a person has used behaves.
- A drive orders what it receives; devices that hold the key resolve what the order means. A
  drive that cannot read a pack cannot merge it. What a drive retains of older versions is the
  drive's verbs' question, when `kotton-storage` is cut, and with it whether a storage lets go
  of older versions on one device's asking or by the rule RFC 0007 gives a removal.
- A second device joins by being paired, and nothing moves: it has a drive of its own, empty,
  and sees every drive a storage keeps for its person, each of which it asks about when it first
  shows: whole here, or on demand. What its person had on the first device's own drive stays
  there until they
  move or copy it to a drive both see, or hand it across. The nine lines' second-device line,
  which is `kotton-dist`'s, says that, and `enrol` asks nothing about what is kept: a storage is
  a place for drives, and holds none until its person makes or moves one there.
- A person with two devices and no drive a storage keeps has two drives that do not meet. That
  is what keeping everything on a device's own drive costs, and the person is shown it where
  each drive is shown. Their contacts are not of that cost: every device knows the same, by
  whichever of the two ways, once one is chosen; with no storage enrolled, what keeps them the
  same after a device joins is part of that question.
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
  does, by export or by a later verb, not a default: a drive has one keeper, how many devices keep
  it whole beside the keeper is what the person answered on each, the telling says when none does,
  and losing the one storage a drive lives on loses it unless a device keeps it whole. A device's
  own drive is one copy, and a copy of anything in it elsewhere is one its person made. When the
  storage a drive lives on is gone, which only its person can say, a device of theirs that holds the
  identity's key places the drive on another storage: it enrols that storage where it is not theirs
  already, hands it the log and every sealed recovery copy it holds, where it holds one, and reads
  them back, only then removes the storage that is gone from its person's set, and makes the drive
  at the other under the drive's id, where its passes carry what that device holds. What only the
  storage that is gone held is lost, and the person is told whether this device holds all of the
  drive, and whether recovery words made earlier will still open a copy, before they say it is gone.
  Should that storage answer again, nothing it keeps is merged.
- A storage learns how many drives a tenant keeps there and the size of each, which it sees
  already, and never their names or their ids. Of a device's own drive a storage, a mailbox and
  a relay learn nothing: not that it exists, how many a device has, a size or a time, and a
  storage enrolled and not yet given a drive holds the person's log, the recovery copy, what is
  the system's own, sealed, and no drive. What a person moves or copies from a device's own
  drive to a drive a storage keeps arrives there as any write does. A move of a drive between
  storages shows the two landlords a tree of one size appearing at one and leaving the other, so
  size and timing remain the leak the threat model names. Whoever opens the person's key learns
  each drive's name and id, and from the id nothing of where the drive was first kept.
- A drive is moved or made by one device at a time. The storage that keeps a tree holds a lease
  on it, in memory only, for the device moving it; the tree refuses writes from the person's
  other devices while the lease is held, and a retire is refused without it. A device making a
  drive at a storage holds a lease for the person at one storage; a drive of a device's own is
  made with no lease and tells no storage. A refused write stays on its device and goes at its
  next pass. The lease names no drive, is shared with no other landlord and outlives no restart,
  so the storage learns only that some device of the tenant is moving or making a drive.
- A device's settings never leave it: its folders and its default are on it alone, and a device
  wiped and paired again comes back with none, asks again of each drive, and has a new drive of
  its own and nothing of the one it had. A drive's claims go where the drive goes, so a move or
  an export carries them, and a drive retired by a move, or deleted when a verb for that exists,
  leaves no claim behind. A claim withdrawn is a delete and replicates as one, or a device that
  let a drive go would still be counted. A person's claims in a drive are sealed under that
  person's key, and under no key a drive's holders would share.
- Two of a person's devices on different networks have no direct verb; what one is to hand the
  other goes by way of a drive a storage keeps. A device-only folder does not pass between them
  until they share a network: that is what the folder costs, its person is told so before it is
  set, and whether a relay may join two devices of one person is left open, with the reason this
  page refuses a transfer there, which it does not give.
- A device-only folder leaves a storage's host nothing of the folder: no bytes, no sizes and no
  times. The person's mailbox is still handed a sealed note when it changes, as it is for any
  drive a storage keeps (RFC 0007), and is handed none for a device's own drive. What the
  folder's history costs a device grows until a rule for letting go of it is decided, left open.
- Recovery brings back a person's identity, their keys and the drives a storage keeps. It brings
  back nothing of a device's own drive, and a person who keeps everything there and loses the
  device has their identity and no things.
- Left open, each for its own RFC: seeing into another device's own drive on demand, and with it
  whether a device may be told that another's drive exists; a sealed copy of a device's own
  drive kept at a storage for recovery alone, which no other device reads; a drive two people
  hold as one (RFC 0003); and where a person's contacts are kept, which is settled before
  messaging is built on this model.
- Every device of a person's holds the sealed copies recovery needs, and it is not a setting. A
  device that joins is handed them with the log by the device that admits it (RFC 0005). At each
  pass a device takes from each storage it is admitted at the events of the log it lacks and the
  copies that storage serves. When words are made or the identity rotates, the device it is done
  on hands the log and the copies to each storage a drive of the person's is reached through and
  to each other device of theirs that answers with their log. By each of the three a device keeps
  by one rule, and opens nothing: it takes a copy only where its own log holds the event the copy
  was made at and the key the log named at that event signed the copy; it puts none in place of a
  signed copy it holds; and it drops a copy only where the copy is filed under words its log
  answers no claim for. From a log that parts from its own it takes neither events nor copies. A
  device that joined holds no key of the identity's: it checks a copy and signs none. A device
  whose identity key its log shows replaced makes no words and admits no device. Where the log
  still admits it, it stays one of the person's devices and its passes go on as before; whether a
  recovery rotation withdraws a device is RFC 0005's to say. The copy is the sealed keys and no
  files; whoever takes a device takes it, and it opens under the words alone. A move carries the
  copies of the device it is run from and those the storage left serves that it has checked. Where
  neither holds a copy there is none to carry, and the move goes on.
- Not built: a device that is off when words are made or the identity rotates is handed nothing
  then. The device they are made on asks each other device once and goes on when it has answered
  or the dial has given up, so making words takes as long as that; a device that was not reached
  takes the log and the copy at its next pass, from a storage, and a person who keeps no storage
  hands them to it by joining it again.
- Left open, for the move of a device's own drive to a storage: whether the drive keeps there
  the keys made from its id, or is sealed again under the person's as it goes. Where it keeps
  them, every device that opens it makes them from the id, so the id goes with the drive sealed
  under the person's key, as the sealed name carries it, and is shown to no storage. The move
  can check the copy it made by content id, which is the same in both drives.
- Not built: a removal taken only where the content is still the one checked; a move of a drive to
  one device's own keeping; the asking when a drive first shows; that a drive a device has not
  answered for is given to no app; the taking back of an answer, and a verb for it at a terminal,
  which follows the first release (RFC 0003); the reseal of one of two trees that carry `first`; a
  device-only folder; and the transfer. The reference makes one drive a storage keeps, `personal`,
  at the first storage enrolled, and a device paired later starts with that drive on demand.
- The direct transfer is the first nearby-device verb. Two devices on one network sharing a
  fetch, or working together with no drive reachable, are later verbs on the same layers, each
  decided by its own RFC; nothing here forecloses them.
- A content id is compared in the user daemon and shown to no app, no storage and no log.

## Reaches

- `kotton`: the sync engine (members are not targets), the peer listener in the user daemon,
  which holds the key and answers the handshake, and `kquicd`, which carries its frames and
  answers nothing (RFC 0005; mutual TLS kept until the handshake exists), the drive's verbs in
  `kvaultd` (today a storage keeps one pool per tenant; several drives for one person on one
  storage is new work there), the pins and budget the daemon enforces, the claims a device keeps
  a drive whole as records and the fetch that collects a drive whole, the two notices, `enrol`,
  which makes no drive, the drive of a device's own, made and named when an identity comes to
  the device and kept in the person's store there, the asking when a drive first shows, which
  drives a device has answered for and the taking back of an answer, the move of a thing between
  drives that checks before it removes, and the daemon's side of the transfer: the offer
  received, the prompt asked, the bytes placed.
- `kotton-cli`: the pin policy's verbs and its default as a setting, the collecting verb, the
  bare `sync`, the place `drive create` is told, `drive rename`, where each drive is kept as
  `drive list` and `status` say it, the transfer verb, and, after the first release, a verb that
  takes a device's answer for a drive back.
- `kotton-dist`: the nine lines' second-device line, and the guide's account of a first drive.
- `kotton-protocol`: the handshake, the drive's verbs, the pin policy's types, and the
  transfer's offer, acceptance, refusal and stream, the record a claim is, the drive as a device
  describes it, with where it is kept, and the form of its sealed name, the place a making is
  told and the rename, and the question a daemon puts to a terminal session and its answer,
  shipping in the first tag, `v0.1.0`, which follows the golden-encoding check, or in a patch
  after it, since each is a new request.
- `kotton-compositor`: the transfer's prompt, where a device has one, the card a drive is made on,
  the card that shows and renames one, the card a drive is answered for on, and the taking back
  of an answer. `kotton-desktop`: each drive shown with where it is kept,
  the pin settings and the collecting verb as a surface, one desktop among any.
- `kotton-relay`, `kotton-storage` and `kotton-mailbox` when cut.
- `design/processes.md` and `design/threat-model.md` here describe the system as it is and are
  corrected in the pull request that changes it.
- RFC 0003, edited in place (no tag exists): `drive create` is told a place, `drive rename`,
  `drive move --here`, that no pin setting is the software's, that a device's default answers
  for no drive, which drives every device sees,
  and that a storage keeps the recovery copy until it is left. RFC 0007: no note is sent for a
  drive of a device's own, where a person's contacts are kept is named as open here, and a move
  of a drive from one storage to another carries the log and every sealed recovery copy to the
  new one first, and the storage left keeps its own.