# The threat model

What each party can and cannot learn or do, as the code stands. Where the answer is "today,
and not by design," it says so.

## A mailbox's landlord and a storage's

Learns: that a tenant exists and under which operator key; the tenant's identity, as its key
log, which it holds from enrolment, and the keys of the tenant's devices it was told of; how
many trees it keeps for them, the size of each, and when one appears or leaves; when those bytes
change; and which packs are read and written and when; and which of the tenant's devices is
moving or making a drive, and when. For a move it sees that already from which device writes.
For a making, the making lease is taken at one of the tenant's storages whichever storage the
drive is made at, so that storage learns of a making it may otherwise never see: which device of
the tenant is making a drive, and when, with no name and no place. Cannot learn: a filename, a
file's size, how many files there are, which chunks belong together, or the shape of a drive's
folders. Cannot be compelled to produce plaintext, because it holds none and has no verb that
returns any. A warrant yields no plaintext. It yields the sealed bytes, who the tenant is and
which devices are theirs, and whatever of the above the landlord kept. Volume and access pattern
are the known leaks; fixed allocation and oblivious access are the known answers and are not
built. By design (RFC 0007)
there are two programs, a mailbox that holds what is sent to a tenant until a device of theirs
collects it and a storage that keeps their drives, each with its own key and line and neither
handed where the other is; what is above is the storage's. Each is reached at the relay it
stands at and learns no address a device connects from, but for a device whose person set it to
dial that one directly. Each is handed nothing a relay is shown, but the doors it stands under
itself and the value of each circuit that reaches it, and, the mailbox alone, the label its
tenant's device waits under to be woken, for one stand. A mailbox holds a key to ask for each
device of each tenant, under which a device is told whether something waits and nothing else. It
holds its tenant's doors as a set for each hour, at a count from a fixed ladder and in no order,
so it learns at which door of which hour something arrived, when and how much, and neither how
many people its tenant knows nor which door of one hour is which of the next. It knocks at its
tenant's relay when something comes to wait and dials no device, so it learns when each device
is on, to the hour, by an ask each time the device comes to wait and once an hour while it
waits; and, when it knocks, whether a device was waiting. A mailbox its tenant has
left learns, for the hours already handed it, at most a week, what arrives at the doors it still
answers and all else that a mailbox learns, since each device still asks it. Where it stands at
a relay its tenant does not, it is handed which relay its tenant stands at. A storage knocks
nowhere, dials nothing and is handed no relay. A person's keys are used toward either only when
something is carried, so a mailbox learns the moment its tenant takes what waited and nothing
of an unlock in which nothing waited. A storage learns when its tenant's bytes
move and when its tenant unlocks, since each device reads its listing then. From a device that
holds a channel open to it to be told of a change, which only a device that connects to it
itself does, it learns more: that the device is connected and unlocked, to the second, until
the moment it locks, and its address for all of that time. It answers on that channel what it
was asked and tells nobody else. Where a storage's
landlord rents its disks, the party it rents from holds the sealed trees and learns how much
there is and when it moves, and nothing that says whose; it can be asked for them without the
landlord hearing of it, and a tenant is told what the landlord says of it. Both admit by the
identity's log, so a landlord of either holds who the tenant is and the list of their devices,
two landlords can tell they serve one person, and one who runs both learns both halves and which
arrivals are a note that a drive changed. Where two tenants share a device their mailbox's
landlord can tell that they do, since both ask when the device comes on; a storage's cannot.
Neither delivers anything for a tenant. Today the two are one program, `kvaultd`, under one key;
a device dials its address before it tries a relay's circuit, so the program learns that
address; it is handed labels its tenant's devices also stand under, is connected to only inside
a person's unlock, and tries what its tenant has not yet sent; each until the reference's issue
under that RFC lands.

## A relay's operator

By design (RFC 0007) learns: handles, bytes and timing; which handles are awake; the address
each device, mailbox and storage that stands at it connects from, and which of its admission
keys made each tag; for each circuit one of those devices asks it to carry to another relay,
that relay's key and addresses, when and how much, a sealed open and its answer's kind, and
nothing that names a door there; and of a circuit that arrives from another relay, that relay's
address and no device's. Can tell that a node which holds many doors at the end of many busy
circuits is likely a mailbox or a storage, and, where it holds that program's line, which door
is its own and so its key. Cannot learn: whose a mailbox or a storage is, who operates one, a
tenant's name, which of the people who stand at it asked for a circuit beyond the address they
asked from, or any durable identity of a person on any route, because every handle is per
contact and per epoch, and the label a device waits under to be woken (RFC 0007) is made for one
stand, from a value drawn for it, at this relay and no other. While a person is unlocked the
doors their contacts reach them at keep their labels for an hour, so a relay can tell one device
at two addresses inside that hour; that is not removed. Of a door at another relay it is handed
nothing that names it; what is left to judge doors by is times, sizes, the kind of each answer
and which far relays a device opens together, and timing is not covered. That it is handed no
handle rests, for an open it carries, on the fresh value it reports being the far relay's, which
is its own word, and at first contact on the key it reports, which is its word too (RFC 0007,
the seventh concession). The reference's relay is built to hold nothing past delivery, of what
it carries outward as of what it carries in, and to write down no far relay, no handle and no
address; the run that would hold that of what it carries outward is not built, a tenant cannot
check it of a relay someone else runs, and no line here rests on it. Where a person stands at
several relays, each is handed the same. What a relay is handed of a person who runs it is that
person's own record. Of a tenant it is routing, at a relay the tenant chose and leaves asking no
one. A relay reached by a device whose person set it to dial directly learns that device's
address. Today no relay carries outward and a device connects itself to each contact's relay, so
that relay learns the device's address and the device's own relay learns nothing of which relays
it reaches, until the reference's issue under that RFC lands.

## The network a device is on

By design (RFC 0007) sees one remote address at a time beyond itself for each relay the device
stands at, one of those the relay's line names, with when and how much, and how many connections
the device holds there, one for each door it stands at, a number that follows its contacts, and
one more for each of the device's people who keeps a mailbox, with a sealed frame on it when
something comes to wait; and on each connection a version byte, fresh values, lengths and sealed
bytes. Cannot learn which relays the person reaches, or whom. A device whose person set it to
dial directly shows this network each relay, mailbox or storage it connects to. The network the
device is on, and the host's, are shown one connection held for as long as the unlock lasts.
Today a device
connects to each contact's relay and to `kvaultd` itself, and this network sees each of them,
until the reference's issue under that RFC lands.

## A listener between two relays

Sees the two relays' addresses, when and how much, and a version byte, fresh values, lengths and
sealed bytes: no handle, no key and no signature (RFC 0007). Where each relay carries one
person, it sees that those two people's relays speak.

## One who holds a mailbox's or a storage's line and stands at its relay

By design (RFC 0007) can make the label of that program's door for the hour and, where the
relay's rule lets them stand, hold a place at it. Learns when a first knock is made there.
Holds, durably, the program's key, which the line already gave. Joins that to the mailbox or the
storage, and to no person and no address. Is answered as nobody: what answers a knock is proved
by the program's key.

## One landlord running both

By design (RFC 0007) one who runs a person's mailbox and the relay their device stands at learns
what the two above learn, joined in one place and no other: for as long as a tenant's device
waits at the relay, who the tenant is beside the address it waits from, since the label it waits
under is one its mailbox can make; and at each ask and each carry, since the door the mailbox
stands under and the value of each circuit are in both views. So it learns who the person is
beside the address their device connects from, which relays that person reaches and is reached
from, and when. No other value a mailbox holds is among what a relay is shown, and the label,
the ask and the knock are the same whoever is unlocked. One who keeps the person's storage too,
which is what most hosts will be, holds beside this how much the person keeps and when it moves,
and nothing more. A landlord who runs a mailbox or a storage and the relay it stands at, where
the person's devices stand elsewhere, learns the address of the person's relay and no device's,
and, where it is a mailbox, that relay's line: the two hosts then hold in common, for one stand,
the label the device waits under. This is the cost of renting both from one provider, and it is
conceded, in the concessions page's row for one operator. It also holds, at the relay's side,
what the concessions page's rows for that relay hand it, now set beside who: a count of doors
that follows the person's contacts, and when the person's own doors open and close, which is
their unlock. Those two are conceded in their own rows, and end when a device's doors keep one
shape, a design that is not built. Today such a landlord learns more at `kvaultd`'s side: which
handles belong to the same person, and when that person's unlock is open. That is not conceded,
and the reference owes it, until its issue under that RFC lands. By design the person is told
what this landlord is handed, before it is so and at every `status`, and never that the landlord
keeps it; that readout is not built. The ways out that ask no one are to stand at a relay
someone else runs and remove this one, to run a relay and stand at it, or to put a network of
your own choosing beneath, which changes the address and nothing else. Another is to move the
mailbox alone, to another host or to a machine of your own, which needs nothing from the
landlord you leave; for the hours already handed it, at most a week, that landlord can still
answer at your doors and learns what arrives there, and what it holds back waits with its
sender. The other is to rent storage elsewhere and move a drive, which holds only where another
host is open to you, and needs the first landlord to serve while the move runs and nothing else;
a device of yours that keeps the drive whole cannot feed the move instead today, and should.

## One host that keeps for two people of one device

By design (RFC 0007) one that holds a mailbox for each holds no key, no label and no value
common to the two, and can tell that they share a machine all the same: both ask each time the
device comes on, wakes or finds its network again, and each hour after. It needs no relay for
that. Where it also runs the relay the device stands at, it is shown both waiting at one
address. One that keeps only storage for the two cannot tell, unless their devices connect to it
themselves, when it is shown one address under both. This is conceded, in a row of its
own, and the way out is a mailbox each at a different host.

## An app

Reaches what it was granted and nothing else, and has no network. Is handed one directory for each
path it was given in each drive it reaches, and is told of a drive only through one: a directory on
the whole of a drive may ask the drive's name, whether this device, a storage of the person's or one
a host runs keeps it, that keeper's name, and how many places hold all of it. A directory on less is
told nothing of its drive. Is told that its drives changed by a message that is always the same
bytes. Can draw inside its own window and nowhere else; cannot read the clipboard or draw a prompt.
May ask for Kotton's own card about a drive, gives it nothing and is told nothing of it. The
compositor is trusted with what the person typed there, as with what they clicked and picked, and is
told that drive's name and space and no id. The signed approval of an install is read and verified
by `kuserd` and by no other process, and a signed approval that does not verify gives the app
nothing. An app that ships with Kotton is given what its manifest asks at the first opening its
person asks for, signed then by their device key, and they are asked nothing; what they take back
stays taken back. The program that runs the app is sent which interfaces the app has, and no signed
grant, no key and no drive's id; for an app that is not the desk, no identifier of the person
either. For the desk it is sent the roots of what its person keeps, each with its members'
identifiers and where on this computer its files are. One gap today: an extension could invent a
name on first run and keep it, which is a working join key, but nothing in the daemon calls the
extension machinery yet, so no user is exposed to it. By design (RFC 0004) cannot wear another
publisher's name: a schema is named by the key that publishes it, and a grant prompt shows the name
the person gave that key or says they gave none, so an app can ask for a stranger's schema but
cannot make it look like a friend's. Today a schema's name is a string anyone may declare and the
prompt shows it as declared, until the reference's issue under that RFC lands.

## A contact

Holds the key to what you shared with them and nothing else, and keeps what they were once sent.
One who operates the relay they stand at sees which relays you reach them from, every relay you
stand at, together (RFC 0007), which the reach note on their card already names, and never where
your device is, unless you set that device to dial directly. Can prove delivery only under a
device key your own reach note lists, so neither a mailbox nor a relay can forge a receipt. A
member removed from a channel cannot open the next epoch.

## A remote caller

Reaches a gateway that holds no user key and no persistent state, and from there only the
verbs its trust tier allows; no remote caller reaches a local-tier verb. A browser is trusted
as far as its vendor and its extensions are, and the Kotton client running in it is not: the
browser is the concession for a person who has not installed Kotton.

## Someone with your device

Locked: holds cached ciphertext, mutable pointers, `users/<id>/mount-pins.json` (which key domain
each mount is pinned to), and the session token file, which is on disk in plaintext today and should
not be. The keys it holds are in files of Kotton's under the install's directory, and none is in a
secret store of the operating system's. Your keys are there sealed under your passphrase, as each
person's of that device are under theirs, whether the identity was created, recovered or joined
there. Where the device keeps a recovery copy, your data roots are in it too, sealed under your
recovery words. Each drive of the device's own is there sealed, in a folder with a random name:
what reads without your keys is how many there are, how many files each store keeps with their
sizes and times, and the length of the record of them, which grows with their number and their
names, and no name or id of a drive and nothing in one. The device's own keys, the machine's and
the operator's, are in the device's store,
with a secret for each sealed copy that names nobody and is one of the two parts that person's
device key is sealed under, the other made from their passphrase. That store is protected today by
the file's mode or access list, and by the disk's encryption where the disk has it, and is not yet
sealed to the machine's hardware, a [concession](concessions.md): whoever reads the file holds the
device's keys, which open nothing of yours. Unlocked: is you, until you rotate the keys that device
held, which the identity log records and your contacts follow. A device you joined is one in this
respect too: what the join handed it is sealed under the passphrase you chose for it there and read
only while it is unlocked.

A copy you saved out of Kotton, into a folder you picked, is an ordinary file of the computer's
and yours to keep or remove: it is not sealed, it can be read whether Kotton is locked or unlocked,
and Kotton keeps no record of where it went.

A file you open externally, in a program of the computer's own, is a readable copy under the
install's directory, in a folder of its own that the computer's mode or access list keeps to the
account Kotton runs as, from when you say Continue on Kotton's card until you say you are done, lock
or quit, or the app's grant is taken back or the app removed, when Kotton removes it and does not
overwrite it. Before a lock or a quit takes your keys, Kotton looks once more at each copy, within
two seconds in all, and brings back a save that has finished; one still being written then, or made
after, is not brought back. Where Kotton stopped without either, as when the device lost power, or
on Windows while that program still holds the file, the copy stays past a lock until Kotton next
starts or the program lets go, a [concession](concessions.md), and a save Kotton had not yet brought
back when it stopped is not brought back. The app you opened the file from is told once, when it
next starts, that an open was ended by a lock, a quit or a stop, and not which file, so that it can
tell you. Nothing of yours is put there unless you said so, for that file, that time (RFC 0003), and
no copy is left readable to wait for an unlock; what the other program keeps or sends of the file is
the computer's. This is built in the daemon and held by its tests on Linux; it is not yet run with a
real program, or on Windows or macOS.

## Someone with your phrase

Holds the identity, not only the data, because the phrase is the identity's authority. With the
phrase and the storage's line, which is not secret, they can run `id recover` on a device of
their own: it puts back the data roots from the copy the phrase opens, and rotates the identity
onto that device's key by an event the phrase's reserve key signs. Each node the device names
checks the event against the log, admits the device as yours, and syncs your things to it. It
then signs as you, and a contact who gets a note from it follows the log to its key and from
then refuses what your other devices sign with the key it replaced.

Your other devices are not told. The event goes to the nodes the recovering device names and to
no device, so each of yours keeps the log as it was and shows nothing; your nodes still admit
them, and they read and write your files as before, because the data roots did not change.
Messages are different: a contact who followed the log seals to the new key from then on, so
what they send reaches the holder's device and not yours, which open mail with the key the
rotation replaced; the holder receives as you as well as signing as you. Nothing you can do
withdraws the phrase that was used, so it stays the authority for whoever holds it: a recovery
you run on a new device takes the identity back onto that device's key, they can do the same on
another, and neither recovery unpairs the other's devices at a node. The rotation is in the log,
signed, for any node or contact it reaches; nothing yet shows it to you, refuses a device it
rotated away from, or lets you contest it, and the contest window the event carries is not
enforced. So guard the phrase as the identity itself, not as a password: keep it in a drawer.
Pairing never carries the seed or an unwrapped key on the wire, so a recording of a ceremony
does not yield it.

## The inference engine

Parses an untrusted model file inside a large runtime, so it is a separate process that can
open neither the store nor the network, and the daemon feeds it through a channel it
controls.

## This project

Has no exemption from any of the above. Its apps are confined like anyone's, its relay reads
nothing, its mailbox and its storage open nothing, and its licence forbids a fork from removing
a user's ownership without saying so in source. There is no account with us, and nothing of
yours on a server of ours.

## What this model does not cover

Anonymity: the relay you stand at sees your source address and which relays you reach, and a
relay you reach sees your relay's address; where your relay carries you alone, that address is
yours at every relay you reach (RFC 0007). Nothing here hides who is talking to a relay, only
what they say and to whom. Kotton runs over the network you choose and adds no hop to it; a
tunnel or an onion route beneath is yours to add. Traffic analysis across relays, and padding
and timing on any leg. A compromised build of Kotton itself, which is what reproducible builds
and signed releases are for and which are only partly in place. A release's signature proves its
sums were signed by a key in `infra/release/allowed_signers`, read from the repository at the
release's tag, so a first install trusts the host that serves the repository for that key
([decision 0007](decisions/0007-the-release-key-is-read-from-the-repository.md)). A post-quantum
adversary: the ciphers are modern and not post-quantum, and this model takes no position on it.
