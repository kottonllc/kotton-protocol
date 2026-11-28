# 0009: A device is found on a local network only while its person has it open

## Context

RFC 0002 decided that a person may hand one device's things to another directly, on one
network, and that each later verb between nearby devices is decided by its own RFC. RFC 0003
names the verbs: `send`, and `device receive`, which says whether a device has a listener and an
announcement on the network it is on. RFC 0007 says which machines a device connects to beyond
its own network, and leaves a door on a local network to this page. No page says what a device
puts on a network so that another can find it, to whom the door then answers, or what moves
onto a local path once it is open.

The reference has the door.

- **Three answers, closed until told.** Closed, ten minutes, or always on one network, which it
  knows by its router. A device announces nothing when it starts, and one whose door is closed
  binds no socket that discovery uses and does not look for other doors.
- **Two announcements.** To the person's own devices an open door is announced under names
  only those devices can recognise, which change with the network and the day. To contacts it
  is one beacon, whatever the number of contacts, named by a value drawn when the door opens;
  a contact on the same network derives from that value and the two people's keys the bytes
  the door answers to, and a datagram that bears any other bytes is dropped unanswered.
- **One answer opens it to everyone the person knows.** The door a person opens to move a file
  between two machines of their own answers every contact of theirs on that network, and
  while it is open what the device sends a contact goes by the local network as well as by the
  relays, without being asked to.

What does a device announce, when, and for how long? Whom does an open door answer? What goes
by a local path, and who said so? What does everyone else on that network then hold?

## Decision

**A door on a local network is the person's answer, and it is closed until they give one.**
`device receive off|10m|always` has three answers. Off is where a device starts: it has no
listener, announces nothing, and does not look for another door, since a look is heard by the
network as an announcement is. `10m` opens the door on the network the device is on for ten
minutes; it is kept in memory only, so it ends with a restart, and nothing says afterwards
where two devices met. `always` keeps the door open on one network, the one the device is on
when it is set, known by its router and by no name a network gives itself; on every other
network that door is closed. A device that moves to another network closes. Before a door
opens the person is told what opening shows, below, and `status` says it at every showing while
the door is open, with the minutes left. Nothing is announced before the person asks.

**An open door answers the person's own devices, and the contacts its person named.** `device
receive 10m` opens to the person's own devices. `device receive 10m <contact>...` opens to them
and to the contacts named, and to no other contact. `device receive always` opens to the
person's own devices, and to a contact only where `device direct on` is set for that contact
(RFC 0007): that contact is already shown where the device connects from. A share made nearby
(RFC 0003) opens the sender's door to the one contact it is for, for ten minutes, after saying
what that shows; the recipient's door is open to the sender only by the recipient's own act, at
a device of theirs. One person cannot open another's door, and a sender is told only that no
device of the contact's is open to them on this network.

**Nothing moves to a local path unasked between people.** To a contact, a delivery goes by the
local network only where a share names that path, or where `device direct on` is set for that
contact; everything else a person hands a contact goes through the relays the two added, while
a door stands open as while it is closed. Between a person's own devices an open door is used
for what they hand each other, `send` among it. A share made nearby is the share RFC 0003
describes, the same sealed copy and the same receipt, landing in the same place, and no relay
carries it. Nothing of it waits at a vault, so a device of the recipient's is awake and open
when it is made; where none is, nothing is sent, by this path or by another.

**One announcement for an opening.** While a door is open the device announces, on that
network, one thing, whatever the number of devices and contacts the door is open to: a name
drawn at random for that opening, one address the device holds on that network, and a port
drawn for that opening. It announces nothing else. Everyone on the network hears it. The
announcement lasts as long as the opening does. A standing door takes a new name and a new port
each day, a day being 86,400 seconds counted from the epoch, the same at every device. Finding
and being found are one answer: a device looks for another's announcement only while its own
door is open.

**The door answers a knock, and nothing else.** Every datagram sent to an open door begins with
a knock of 16 bytes, and the door drops, unanswered, a datagram that begins with anything else.
A knock is made by the two parties a door is open between and by no one else. For a contact it
is made from the two identities' keys, and for another of the person's devices from the two
device keys the identity's log names: the first 16 bytes HKDF-SHA256 yields from an exchange
between the Montgomery forms of the two keys, with no salt, and as its info the ASCII bytes
`kotton-door-knock`, the name the door announced, the hour as eight bytes, a value of 32 bytes
that both derive from the network they are on, and the key of the door's own side. A door
holds one knock for each party it is open to, for the hour and the one before. A knock admits
nobody. It lets a datagram through to RFC 0005's handshake, which runs behind it as it runs at
a relay: under the keys the pair derives for the hour at a contact's door, and under the two
devices' keys between a person's own. So what is proved on a local path, and to whom, is what
is proved on any.

- *What a knock rests on.* The exchange is between two lasting keys, in their Montgomery
  forms, as the derivation of a pair's keys for the hour already is, and its output goes into
  the derivation and nowhere else, which is what RFC 0005 asks of every such use. A knock is
  not a hash of anything a listener holds: without one of the two private keys no key can be
  tried against it. It is the same on every datagram one party sends one door in one opening
  and hour, so a listener can tell those datagrams are one party's, which their source address
  already says, and it is not the same at the next opening, since the name is drawn again.
  This page names no pattern of the Noise framework: the knock is a derivation, and the
  handshake behind it is RFC 0005's, unchanged.
- *Not built.* One announcement for every party a door is open to; a door that answers the
  contacts named and no others; a delivery that takes the local path only when asked. The
  reference's door, its three answers, its silence at start and its knock exist, as Context
  says, and are held to this page.

**What an announcement carries, and what it must not.** On a network or on a radio, an
announcement of Kotton's carries:

1. No name anyone gave: no device name, host name, person's name or petname.
2. No hash or prefix of anything that lasts: not of an identity's key, a device's key, a
   contact's key, a phone number or an address. A hash of a lasting value is a lasting value.
3. Nothing from an earlier opening: the name and the port are drawn again each time, and each
   day for a standing door.
4. Nothing that keeps counting: no sequence number, no time of opening and no time left. Every
   field that changes, changes at the one moment.
5. No address made from hardware, and on a radio the platform's rotating address or none.
6. Nothing about the device or its person: no version string, no list of what it can do, and
   no count that follows their devices or their contacts.
7. Nothing before the person asks, and no question either: a closed door neither announces nor
   looks.

The offer a pairing ceremony makes on a local network is held to the same seven.

- *Why.* Each of the seven is a way a nearby device has been followed or named in a system
  that was deployed. A discovery protocol that sent short hashes of a phone number and an email
  address let both be recovered by trying, since phone numbers are few (Stute and others, "A
  Billion Open Interfaces for Eve and Mallory", USENIX Security 2019; Heinrich and others,
  "PrivateDrop", USENIX Security 2021). Names a person gave a device are read by anyone who
  browses a local network's service discovery (*DNS-Based Service Discovery (DNS-SD) Privacy
  and Security Requirements*, RFC 8882). Fields that did not change when a radio address did
  let a device be followed across the change (Martin and others, "Handoff All Your Privacy",
  PoPETs 2019; Becker, Li and Starobinski, "Tracking Anonymized Bluetooth Devices", PoPETs
  2019), as did sequence numbers under randomised addresses (Vanhoef and others, AsiaCCS 2016).
  None of these documents was reached when this page was written; each is named and not
  quoted, and is to be read as published before this page merges.
- *What remains.* While a door is found by announcing, everyone on that network learns that a
  device at that address runs Kotton and is open, from when until when. That is conceded, in
  Consequences.

**What crosses in the clear.** On the local network: the announcement, which is a name, an
address and a port, each made for the opening but the address, which is the network's; on each
datagram to the door, the knock; and then RFC 0005's own, a version byte, fresh values, lengths
and sealed bytes. No durable key is among them, no signature, and no hash of a durable value.
This is the row of everyone on a network where a door is open, which the threat model gains
with this page.

**What each party holds, what it could become, and whose.** Over months, with a door opened as
this page has it.

| Party | Is handed | Of that, what lasts | What it could compose, and whose |
|---|---|---|---|
| Everyone on a network where a door is open, and whoever runs it | that a device at an address runs Kotton and is open, and for how long; a name and a port for that opening; which two addresses then exchange datagrams, when and how much | the address the network leased, and the hardware address beneath it where the platform does not rotate one; both are the network's and are in every packet the device sends there | on a network the person returns to: when a device there opened, and with which other address. At home it is the household's. At a workplace or a café it is a record at whoever keeps it, of times and not of content or of who. Ended by closing the door; the way that announces nothing is the relays |
| A contact a share went to nearby | that this person's device is on the network theirs is on, now; its address there | what they keep | when the two were on one network, which each already knows by being there. Each side owns its copy (principle V) |
| A contact the door is open to, who is on the network and is sent nothing | nothing, unless they try the door, and then that it answers | nothing | nothing they were not given by being named at the opening |
| The person's relays, and their vault and the contact's | nothing; not that a share was made, and nothing of it waits there | nothing | nothing |
| Someone in the room who is not on the network | nothing | nothing | nothing; on a radio, when there is one, they are the first row |

No party is handed who. The join key this page removes is the announcement's own: a name, a
port or a field that would be the same at two openings.

## Consequences

- **One concession, with its way back, on the concessions page in this pull request.** A
  device found by announcing tells its network that it runs Kotton and is open: for the minutes
  it is open, or each day on the one network a person named; a name used once, an address and a
  port, and nothing of who. The way back is to close it, asking no one, and to share through
  relays, which announces nothing. The seam is finding a contact through the circuit the two
  already hold, below, which is not built.
- **A door shows less than it did.** A contact learns that a device is on their network only
  where its person named them at the opening or sent them something nearby. A person who opens
  a door between two machines of their own is found by no contact.
- **What a person notices.** A nearby share needs both people to have acted: the sender names
  the path, and the recipient has a device open to the sender. Where the recipient has not, the
  sender is told so and nothing is sent; the share goes through their relays when they say so.
  A door opened for one's own devices no longer carries what is sent to a contact.
- **RFC 0003 gains, in this pull request,** `device receive 10m <contact>...`, the path a share
  is made by, and what `status` says of an open door; each follows the first release, with
  `send` and `device receive`. The threat model gains a section for everyone on a network where
  a door is open.
- **On a radio link,** when a transport for one exists, a door is `10m` only, since `always` is
  kept to one network by its router and a radio has none, and its announcement is held to the
  seven. Nothing else of a radio is decided here.
- **Left open,** each a follow-up and not a reason to wait: between two contacts who each stand
  at a relay, telling each other an address on their own network inside the pair's channel, so
  that the room hears no announcement, which tells each the other's address on a private network
  whether or not they share one and does nothing where no relay is reached; a request the
  sender's device makes that the recipient's person answers at the moment, where a device can
  draw a prompt, in place of a door opened beforehand; a radio transport; a share to more than
  one person, or to a channel, by a named path, and an attachment by one; the value two devices
  derive from the network they are on, and the bytes of an announcement and a knock, which the
  golden encodings fix.

## Reaches

- `kotton-protocol`: the announcement and the knock, as types and golden encodings: two
  openings of one door that share no field, a knock made from fixed keys, and the same knock
  refused under another name, another hour, another network and the other side's key. They are
  a format two implementations share, named and versioned by the service's own name, and no
  relay reads them. In this pull request: `design/threat-model.md` and `design/concessions.md`
  as Consequences says, and RFC 0003. It follows the first tag, in a patch that names this RFC.
- `kotton`: the door held to this page: one announcement for an opening; the door's contact
  side open to the contacts named and to no others; a delivery to a contact by the local path
  only where a share names it or `device direct on` is set; the ceremony's offer held to the
  seven. Done when a recording of two openings shares no field but the network's lease; a
  device that has just started, and a closed door, bind no socket that discovery uses; a nearby
  share arrives with both people's hosts stopped; and `status` says what is open and what it
  shows.
- `kotton-cli`: `device receive off|10m|always [<contact>...]`, `share create --by nearby`, and
  what each says before it opens anything.
- `kotton-relay`, `kotton-vault`, `kotton-gateway`, `kotton-portal`, `kotton-dist`: nothing.
