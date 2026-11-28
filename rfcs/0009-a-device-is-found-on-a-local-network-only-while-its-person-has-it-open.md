# 0009: A device is found on a local network only while its person has it open

## Context

RFC 0002 decided that a person may hand one device's things to another directly, on one
network, and that each later verb between nearby devices is decided by its own RFC. RFC 0003
names the verbs: `send`, and `device receive`, which says whether a device has a listener and an
announcement on the network it is on. RFC 0007 says which machines a device connects to beyond
its own network, and leaves a door on a local network to this page. No page says what a device
puts on a network so that another can find it, to whom the door then answers, or what moves
onto a local path once it is open.

The reference has a door with three answers, closed until told, and a device there announces
nothing when it starts. It announces to a person's own devices and to contacts separately. One
answer opens the door to both, and while it is open what the device sends a contact goes by the
local network as well as by the relays, without being asked to.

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
(RFC 0007): that contact is already shown where the device connects from. The two settings
compose, and each says so before it is set: `device receive always` names each contact it will
answer, `device direct on <contact>`, where a standing door is set, says that the door will
answer them on its network, and `status` names them at the door's line. A share made nearby (RFC
0003) opens the sender's door to the one contact it is for, for ten minutes, after saying what
that shows, which includes that the contact's device, where it is on that network with its own
door open, learns that the sender is there and tried, whether or not it answers; the recipient's
door is open to the sender only by the recipient's own act, at a device of theirs. Naming one
more party while a door is open is the same opening: no new name and no new port, and the
announcement lasts until the last party's time ends, while each party's knock is held for that
party's own ten minutes; so a listener sees nothing but that the opening may last longer. One
person cannot open another's door, and a sender is told only that no device of the contact's is
open to them on this network.

**Nothing moves to a local path unasked between people.** To a contact, a delivery goes by the
local network only where a share names that path, or where `device direct on` is set for that
contact; everything else a person hands a contact goes through the relays the two added, while
a door stands open as while it is closed. Between a person's own devices an open door is used
for what they hand each other, `send` among it. A share made nearby is the share RFC 0003
describes, the same sealed copy and the same receipt, landing in the same place, and no relay
carries it. Nothing of it waits at a vault, so a device of the recipient's is awake and open
when it is made; where none is, nothing is sent, by this path or by another.

**One announcement for an opening.** While a door is open the device announces, on that network,
one thing, whatever the number of devices and contacts the door is open to: a name drawn at
random for that opening, one address the device holds on that network, and a port drawn for that
opening. It announces nothing else, and the announcement is of one length and one shape whatever
the door is open to and whichever answer opened it. Everyone on the network hears it. The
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
that both derive from the network they are on, and the key of the door's own side. A door holds
one knock for each party it is open to, for the hour and the one before. A device sends a knock
only to hand over what its person named for one party by this path, or to `send` to one named
device. It cannot tell from an announcement whose door it is, so to each announcement it hears
it sends the knock for that one party and no other; the number of knocks follows what is being
handed, and never the person's devices or contacts. Opening a door sends no knock. To a datagram
that bears a knock the door holds and is not a first message the door can open, the door answers
nothing. A knock crosses in the clear, and whoever heard one may send it again, for as long as
that door holds it, which is the hour and the one before, as above; what that obtains is what
RFC 0005 gives a first message sent twice. A knock admits nobody. It lets a datagram through to
RFC 0005's handshake, which runs behind it as it runs at a relay: under the keys the pair
derives for the hour at a contact's door, and under the two devices' keys between a person's
own. So what is proved on a local path, and to whom, is what is proved on any.

- *What a knock rests on.* The exchange is between two lasting keys, in their Montgomery forms,
  as the derivation of a pair's keys for the hour already is, and its output goes into the
  derivation and nowhere else, which is what RFC 0005 asks of every such use. A knock is no part
  of an announcement, and is not held to the list below. It is not a hash of anything a listener
  holds: without one of the two private keys no key can be tried against it. It is the same on
  every datagram one party sends one door in one opening and hour, so a listener can tell those
  datagrams are one party's, which their source address already says, and it is not the same at
  the next opening, since the name is drawn again. This page names no pattern of the Noise
  framework: the knock is a derivation, and the handshake behind it is RFC 0005's, unchanged.
- *Not built.* One announcement for every party a door is open to; a door that answers the
  contacts named and no others; a delivery that takes the local path only when asked. The
  reference's door, its three answers, its silence at start and its knock exist, as Context
  says, and are held to this page.

**What an announcement carries, and what it must not.** On a network or on a radio, an
announcement of Kotton's carries:

1. No name anyone gave: no device name, host name, person's name or petname.
2. No hash, prefix or derivation, keyed or not, of anything that lasts or that two devices
   share: not of an identity's key, a device's key, a contact's key, a phone number or an
   address. A hash of a lasting value is a lasting value, and a value that two devices of one
   person, or the two sides of a pair, would both arrive at joins them though no listener can
   invert it.
3. Nothing from an earlier opening: the name and the port are drawn again each time, and each
   day for a standing door.
4. Nothing that keeps counting: no sequence number, no time of opening and no time left. Every
   field that changes, changes at the one moment.
5. No address made from hardware, and on a radio the platform's rotating address or none.
6. Nothing about the device or its person: no version string, no list of what it can do, and
   no count that follows their devices or their contacts.
7. Nothing before the person asks, and no question either: a closed door neither announces nor
   looks.
8. The address changes with the rest. When the address a device announces changes, by the
   platform's doing or the network's, that is a new opening, and the name and the port are
   drawn again at that moment. Where the platform holds a temporary address on that network,
   that is the one announced.
9. Nothing the platform adds. Where an announcement or a look goes through a platform's own
   discovery, what that sends beside it, a host name, other services or answers from its cache,
   is held to this list, or the device announces on a socket of its own.
10. A look is held to the same list: what a device sends to hear announcements carries nothing
    this list forbids an announcement.
11. One form: an announcement is of one length and one shape, whatever the door is open to and
    whichever answer opened it.

The offer a pairing ceremony makes on a local network is held to the same list.

- *Why.* Each item removes a way for someone on the network to join two things. A name a
  person gave says who, to anyone who hears it. A hash or a derivation of a lasting value is
  the same at every opening, so it joins them, and where the value behind it is one of few it
  is found by trying. A field kept from an earlier opening, or one that keeps counting, joins
  two openings whatever else was drawn again; so does a field that changes out of step with the
  rest, the address among them. An address made from hardware is the same on every network.
  What tells of the device, a version or a list of what it can do, narrows whose it is, and a
  count that follows a person's devices or contacts is a fact about them. What a platform's own
  discovery sends beside an announcement, and what a device sends to look, are heard by the
  same listeners, so they are held to the same list. And an announcement of more than one form
  would say which kind of opening it is. Six published works are named here as where following
  of these kinds is reported: Stute and others, "A Billion Open Interfaces for Eve and
  Mallory", USENIX Security 2019; Heinrich and others, "PrivateDrop", USENIX Security 2021;
  *DNS-Based Service Discovery (DNS-SD) Privacy and Security Requirements*, RFC 8882; Martin
  and others, "Handoff All Your Privacy", PoPETs 2019; Becker, Li and Starobinski, "Tracking
  Anonymized Bluetooth Devices", PoPETs 2019; and Vanhoef and others, AsiaCCS 2016. None was
  reached when this page was written, and this page asserts nothing of what any of them found:
  each item stands on the reason given for it here.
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
| Another device whose door is open on that network, when a share is made nearby | a datagram from the sender's address whose first 16 bytes it cannot read; where it is a device of the contact the share is for and has not named the sender, that the sender is on that network and tried | what it keeps | for a stranger's device, nothing but that an address there runs Kotton and sent a datagram; for the contact's, that the sender was on that network then, which the sender is told before the share is made |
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
- **A door shows a contact nothing unasked.** A contact learns that a device is on their network
  only where its person named them at the opening or sent them something nearby. A person who
  opens a door between two machines of their own is found by no contact.
- **What a person notices.** A nearby share needs both people to have acted: the sender names
  the path, and the recipient has a device open to the sender. Where the recipient has not, the
  sender is told so and nothing is sent; the share goes through their relays when they say so. A
  door opened for one's own devices carries nothing that is sent to a contact.
- **RFC 0003 gains, in this pull request,** `device receive 10m <contact>...`, the path a share
  is made by, and what `status` says of an open door; each follows the first release, with
  `send` and `device receive`. The threat model gains a section for everyone on a network where
  a door is open.
- **On a radio link,** when a transport for one exists, a door is `10m` only, since `always` is
  kept to one network by its router and a radio has none, and its announcement is held to the
  list. Nothing else of a radio is decided here.
- **Left open,** each a follow-up and not a reason to wait: between two contacts who each stand
  at a relay, telling each other an address on their own network inside the pair's channel, so
  that the room hears no announcement, which tells each the other's address on a private network
  whether or not they share one and does nothing where no relay is reached; a request the
  sender's device makes that the recipient's person answers at the moment, where a device can
  draw a prompt, in place of a door opened beforehand; a radio transport; the six works named
  under *Why*, read as published, and the list held to what they report; a share to more than
  one person, or to a channel, by a named path, and an attachment by one; the value two devices
  derive from the network they are on, and the bytes of an announcement and a knock, which the
  golden encodings fix.

## Reaches

- `kotton-protocol`: the announcement and the knock, as types and golden encodings: two openings
  of one door that share no field, a knock made from fixed keys, and the same knock refused
  under another name, another hour, another network and the other side's key; an announcement at
  its one length. They are a format two implementations share, named and versioned by the
  service's own name, and no relay reads them. In this pull request: `design/threat-model.md`
  and `design/concessions.md` as Consequences says, and RFC 0003. It follows the first tag, in a
  patch that names this RFC.
- `kotton`: the door held to this page: one announcement for an opening; the door's contact side
  open to the contacts named and to no others; a delivery to a contact by the local path only
  where a share names it or `device direct on` is set; the ceremony's offer held to the list; a
  knock sent only for what is being handed, to one party. Done when a recording of two openings
  shares no field but the network's lease; a device that has just started, and a closed door,
  bind no socket that discovery uses; a nearby share arrives with both people's hosts stopped;
  and `status` says what is open and what it shows.
- `kotton-cli`: `device receive off|10m|always [<contact>...]`, `share create --by nearby`, and
  what each says before it opens anything, the contacts a standing door will answer among it.
- `kotton-relay`, `kotton-vault`, `kotton-gateway`, `kotton-portal`, `kotton-dist`: nothing.
