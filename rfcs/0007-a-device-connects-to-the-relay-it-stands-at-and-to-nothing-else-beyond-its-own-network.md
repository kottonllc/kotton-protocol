# 0007: A device connects to the relay it stands at, and to nothing else beyond its own network

## Context

RFC 0005 decided one handshake for every connection and left the path a connection takes to this
page. RFC 0003's test of the release has two people make first contact at one relay, and says
first contact between people who stand at different relays is not settled. Both are one
question, which machines a device connects to, and this page answers it once.

The reference answers it in three ways.

- **To another person, the device connects to their relay.** Everything one person hands
  another, a message, a channel copy, a share, a grant, a reach note or an acknowledgement, is
  one request at the pair's door for the hour, at a relay the recipient's reach note names. The
  sender's device opens that circuit itself, and the door's holder, the recipient's device or
  the program that holds for them, comes to the same relay from its side. So the relay that
  carries a delivery is the recipient's, and it is shown the address of each device that
  delivers there.
- **To a stranger, both devices connect to one relay.** Pairing by a spoken code meets at a
  relay both devices stand at, so two people who stand at different relays have nowhere to meet
  until one is invited onto the other's.
- **To its own drive, the device connects to the program that keeps it.** It tries a direct
  connection, to the address it holds for that program, before a relay's circuit, so the program
  is shown the address a device connects from.

In each, a machine the person did not choose is shown where their device is, at every
connection, and the person's contacts decide which machines those are. A relay opens a
connection only to carry one open for one its rule lets stand, and no device yet asks for that:
each of the three is a connection the device opens itself. An open at a relay is made in a
channel the relay keys and is sealed to that relay. It presents the caller's label for the hour,
a signature under it over the channel's hash and the door's label, and, where the relay's rule
is narrowed, a tag over that hash and both labels under a key the rule reads to open.

A relay tells a caller who it is by completing that channel under its key, which signs nothing.
The connection beneath is HTTP, plain or under TLS as the relay's address says, and what a
device believes of a relay is the key and not a certificate. A narrowed relay reads a tag under
one of three keys: its operator's devices hold one, the people the operator invites are handed
the second, and with it the third, which a reach note hands a contact and which opens and does
not let its holder stand. An operator reads the relay's rule and sets it by an ask in the
channel, under the operator's key, and the relay reads no header and no clock for it.

A reach note names a list of relays, and a mailbox stands at a set of them. A device stands at
one, which its person sets and may replace. A delivery is made on every path to the person at
once, each relay in their note and the sender's own, with the same sealed bytes on each; the
first acknowledgement from a device of theirs is the answer, and the recipient keeps one copy,
known by the envelope's own key, which is fresh for each envelope.

A person's things on a host are in two places. A mailbox holds what is sent to them while their
devices sleep: a device hands its mailbox what it takes to stand at each contact's door for the
hours ahead, and takes from it what arrived. A storage keeps their drives. Each stands at the
relay its operator told it, and in practice a relay, a mailbox and a storage are rented from one
host, so what this page says of each has to hold of one operator who runs all three.

What does a device connect to, where its person has added one relay or several? What does a
relay do for a device that stands at it, for whom, and under what bounds? What are a mailbox and
a storage handed, how is a device told that something waits, and what does one operator then
hold who runs a person's mailbox, their storage and the relay their device stands at? What does
each party then hold, over months, and which of it is durable?

## Decision

**A device connects to the relay it stands at.** Of the machines that carry or keep people's
things, relays, mailboxes, storages and other people's devices, a device opens a connection to a
relay it stands at and to no other beyond its own network. It reaches a door at another relay, a
contact's or the one its own mailbox or storage stands at, by asking a relay it stands at to
carry a circuit there: one hop, through a relay its person chose. The far relay is shown a
relay's address and no device's. A device resolves no name but that of a relay it stands at.
Three things are outside this sentence and are not changed by it: how a person's own devices
reach each other, doors on a local network, and an operator's device reaching the relay, mailbox
or storage it operates, at the `host` verbs. One thing sets it aside, the person's own setting,
below.

**A person's relays are a set they add to, any number, and one is enough.** A relay is one a
person rents, runs, or was invited to by whoever does, and they add it by its line. A device
stands at the relays its person added: it connects to each, holds every one of its doors at
each, is reached at any, and asks each of them to carry, below. So each relay in a set is handed
the same, and what one relay of a set is handed is not made less by another being added. A
person with one relay is asked nothing more at set-up and makes no exchange more. Only the
person adds a relay or removes one: a relay's line and an operator's invite name that relay and
no other, no note sets or suggests one, and nothing lists relays to choose from. A reach note
names them all. Where this page says the relay a device stands at, it is each of them.

- *Why.* More than one place to be reached, each of them tried, is how a person on the internet
  has long been served: a domain lists several mail exchangers, and a client holds several
  relays for a call. Neither document was reached when this page was written, and each is named
  and not quoted. A note that lists relays is what a reach note already is, and a delivery made
  on every path at once, of which one copy is kept, is what the reference already does. What
  this page takes is the list and every path at once. It takes no order of preference. An order
  would be one more thing for a person to set, and at the relays not asked to carry it would
  change two things only: the times and sizes of what is sent, and the far relays of contacts
  who never answer. Everything else a relay in the set is handed is the same with an order or
  without: it holds every door, and what a person sends by one relay is answered at every relay
  their note names. What it does not take is a list anyone else publishes.
- *Not built.* A device that stands at more than one relay. The reference's device stands at
  one, which is the smallest set, and a reach note and a mailbox already hold several.

**Kotton runs over the network a person chose, and never picks or requires a hop.** Which
network carries a device's connection to a relay is the person's to decide, as it is for
everything else they reach: their provider's, or a tunnel, a proxy or an onion route of their
own beneath. This protocol adds no hop to that and asks for none: the one relay on a path
besides the far one is a relay the person added. The leg from a device to a relay it stands at
is one stream, opened outward, and nothing on it needs the device's own address or a datagram,
so it runs over any network that carries a stream. A relay carries a stream and no datagram: a
circuit is bytes in order, and nothing a relay passes between two connections is a datagram.
What a relay is handed as a device's address is whatever that network presents. A relay carries
only to an address reached from anywhere, below, so a relay that answers only on an onion route
is stood at by the devices of the person who added it and is carried to by no other relay: its
person reaches others through it and is reached by them only at another relay of their set.

- *Not built.* The reference's device opens that stream itself and has no setting that names a
  proxy, so it runs beneath a tunnel that carries the whole machine and not yet through a proxy
  it must be told of. A device set to dial a mailbox or a storage directly reaches it by QUIC,
  which is datagrams, and an onion route carries none; that is conceded, in Consequences.

**A relay answers every ask under its key.** A caller, a device, a mailbox, a storage or a relay
carrying for one, makes each ask of a relay on a connection of its own, inside a channel the
relay keys: the Noise Protocol Framework's NX pattern (revision 34),
`Noise_NX_25519_ChaChaPoly_SHA256`. The caller is the initiator and has no static key. The
relay's static key is the Montgomery form of its Ed25519 key.

```text
caller                                      relay
0. -> the version, one byte
1. -> e
2.                                          <- e, ee, s, es
                                               payload: the highest version the relay speaks
3. -> what is asked, one sealed frame: to stand, to come, an open, to be carried,
      or what an operator says
4.                                          <- the answer, one sealed frame
```

The version is 1, and the prologue is the ASCII bytes `kotton-relay-` followed by that byte.
Each message is one frame, its length first as two bytes, most significant first. The caller
compares the key the second message delivers with the Montgomery form of the key it holds for
that relay and closes if they differ; a caller that holds none, which is first contact, below,
takes the key delivered. Either side closes if an exchange yields all zeros. A relay waits 10
seconds, counted from when it accepts the connection, for the version byte and the first frame,
and 10 more for the ask, and closes on a connection that has not sent them, having written
nothing after its second message. A channel carries one ask and one answer. After an answer that
joins a circuit the channel ends, and the connection carries the circuit's bytes as they are,
sealed by nobody but the circuit's ends; after an answer that lets a holder stand the channel
stays, below; after reached, the channel stays for one open and its answer; after any other
answer the relay closes. The channel's hash, the 32 bytes Noise calls `h` once the second
message is read, covers both fresh values and the relay's key as that message sealed it, so no
two channels share one. The channel admits nobody and names nobody: it shows a caller that the
relay holds its key, and it gives an ask a value to be made over. A relay keeps no address for a
label and answers none: no ask leaves an address at a relay under a label, and none is answered
with an address left there.

- *Not built.* Every channel held to the key its caller holds. The reference's device holds the
  key its relay's line gave in each stand there and in each open it makes through that relay, to
  another of its person's devices, to a mailbox or a storage, or as a delivery to a contact. The
  reference's `kvaultd` tries a sleeping sender's outbox in a channel held to no key. A device
  that opens at a relay it does not stand at, as the reference's still does, holds its channel
  there to no key either, where a note or one of those devices gave it that relay's key.

**A relay answers a version it does not speak, and an ask it does not know.** A caller opens
with the latest version it speaks. A build, a relay's or a caller's, speaks every version from
the lowest it accepts to the highest it speaks, so the one byte, which names a highest version,
finds a common version wherever there is one. A relay that reads a version byte it does not
speak writes one byte, the highest version it speaks, and closes. It writes on the version byte
alone, having read nothing after it, and it writes that byte and nothing else: no frame, no key
and no fresh value. No version is 0. A caller that reads one byte and then the end of the
connection has been answered so. Where the version named is above the one the caller sent, the
caller does not begin again, and says by name that this relay speaks a newer version than this
device speaks. Otherwise it begins again, on a new connection, from the version byte, under the
highest version it speaks that is not above the one named; where there is none at or above the
lowest version its build accepts, it does not begin again, and says by name that this relay
speaks an older version than this device accepts. A byte that is 0, or is the version the caller
sent, or a second such answer on the connection begun again, is a relay that did not answer.

That byte crosses outside any channel, so anyone on the path could have written it, and it is
believed for one thing, which version to try. What the relay itself says of its versions is
inside the channel: the relay's second message carries as its payload one byte, the highest
version the relay speaks, sealed in that message and standing under the relay's key. A caller
that speaks a version later than the one in use, and not above the one so named, closes, and
begins again under the highest such version. So a channel held below what both sides speak is
closed, as RFC 0005 closes one, and since the prologue holds the version, no channel completes
under a version one side did not mean. A caller tells a version's answer from a second message
cut short because no version is 0 and the second message of version 1 is 97 bytes, so its
length begins with a zero byte. A later version's page keeps its second message under 256
bytes, or says how the two are told apart.

A relay that carries is a caller with no choice of version. That is version 1's rule: what a
carry does under a later version, at a far relay that speaks only an earlier one, is that
version's page's to say. It makes the far relay's channel under the version of the channel the
ask was made in, and under no other, since the device makes and seals its open for a channel of
that version. A far relay that answers a version is a far machine that did not complete the
channel, and the answer is not reached, in the one form and at the one time. A relay that
carries acts on nothing the far relay's second message says of versions.

An ask begins with one byte, its kind, written by whoever makes the ask. An open's kind stands
before its seal: the ask is that byte and then the seal's message, below, so the byte is inside
the channel and outside the seal. An ask of a kind a relay does not know, whatever follows that
byte, is answered not admitted, in the one form, below, and the relay closes as it does after
any such answer. So a kind of ask added after the first tag is refused by a relay that does not
know it as anything else is refused; the one who asked is not told whether the relay knows the
kind; and a kind is added as VERSIONING.md has a request added, with no new version of the
channel. A page that adds a kind says what its asker does on not admitted. What a relay sends a
holder that stands, one frame for each open it admits, is not an ask: nothing is sent there
that the holder did not ask for by standing, so a frame of a kind the holder does not know has
no way to arrive, and no rule is set for one.

- *Why.* A caller that is told nothing cannot tell a relay that speaks another version from a
  relay that is down, and its person would be told the wrong one of the two. A list of versions
  from each side before the first message would settle it at an exchange more on every channel,
  for a protocol with one version. RFC 0005's responder says nothing to a version it does not
  speak, because it must not say that the protocol is spoken there. A relay is not held to
  that: it shows its key to anyone who asks who it is, so that it is a relay, and which version
  it speaks, tells no one what it does not already tell. The byte is the path's word and the
  payload is the relay's, which is why there are two: the first lets a caller that speaks no
  common version with what it sent find one, and the second ends a channel that the first, or
  whoever wrote it, held below what both speak. An ask not known takes the answer that already
  exists, because an answer of its own would be one more thing a relay says of itself to a
  caller it has not admitted.
- *What it costs.* One byte in every second message. Where two versions differ, one connection
  more, once for each channel. A device is not told by a relay that carries that a far relay
  speaks another version: it is told not reached, as for any far machine that did not complete
  the channel, and all that a device carries through a relay is carried under the version it
  shares with that relay. A person whose relay is older than their device is told not admitted
  for an ask that relay does not know, and not that the relay is older. A kind of ask added
  later that is meant to be carried is not admitted by a carrying relay that does not know it,
  as at any relay that does not know it.
- *Not built.* The beginning again inside the channel, under a later version both sides speak:
  the reference speaks one version, and that is built with the second.

**A relay's key has one use, and a channel is not continued.** A relay is named, in its line and
in a reach note, by an Ed25519 key, a key by RFC 0006. Under this page that key does one thing:
its Montgomery form is the relay's static key under the Noise framework and one hash, in the
channel and in the seal of an open, below. A relay signs nothing. A caller that asks a relay who
it is completes a channel and reads the key the second message delivered. Every verb that names
a relay proves it so, the `host` verbs and an operator's check of the relay they operate among
them. A channel has no ticket, no early data and no identifier of its own, and nothing of one
channel is presented on another: a device whose network changes, or whose connection drops,
makes a new channel and asks again. The channel runs over whatever carries bytes to the relay's
address, as RFC 0005's handshake does. Where that is TLS, on the port and in the form of
ordinary web traffic, so that a relay is reached from a network that passes little else, the
certificate is the operator's arrangement with that network; what a device believes of a relay
is the key the channel proves, whatever the connection beneath presents.

- *Why.* A hop is sealed, and its far end proved, by a published handshake before anything is
  asked on it; that is the practice of TLS 1.3 and of what is built on it. This page takes the
  framework RFC 0005 took and not a certificate, because a relay is found by a key a person was
  told, and no authority and no name says whose it is. That framework's own rule is that a
  static key "should not be used outside of Noise", and a relay, unlike a device, has nothing
  else to sign, so its key is given one use and not two. The same rule says "It is acceptable to
  use the static key pair with different Noise protocols, provided the same hash algorithm is
  used in all of them", which is why the seal of an open is a pattern of that framework under
  the channel's hash and not a construction of this page's own. Of data sent before a handshake
  completes, TLS 1.3 says it "is not forward secret" and that "there are no guarantees of
  non-replay between connections"; of a ticket, that its reuse "allows passive observers to
  correlate different connections". A channel has neither, so an open is good once and nothing
  joins two of a device's connections.
- *Read in.* *The Noise Protocol Framework*, revision 34, sections 7, 11.2 and 14, in the
  `noiseprotocol/noise_spec` repository. *The Transport Layer Security (TLS) Protocol Version
  1.3*, "0-RTT Data" and "Client Tracking Prevention", in the working group's own copy,
  `draft-ietf-tls-rfc8446bis` in `tlswg/tls13-spec`; the RFC as published could not be reached.
- *What it costs.* One exchange for each ask on each hop, a round trip that a continued
  connection would save. A person does not see it: a circuit, once joined, carries what it
  carries with no further exchange.

**A reservation is made in the channel, and a holder comes in one.** To stand at a door a holder
asks, in a channel, to stand: the ask names the door's label and whether the door is for
strangers, and carries the label's signature over the ASCII bytes `kotton-relay-stand`, the
channel's hash and the label, and, where the relay's rule is narrowed, a tag under a key that
lets its holder stand, HMAC-SHA256 over the ASCII bytes `kotton-relay-stand-tag`, the channel's
hash and the label. A reservation names one label. After the answer the channel stays for as
long as the holder stands, and on it the relay sends one sealed frame for each open it admits to
that door, naming the circuit by a value made for it: 32 bytes the relay draws fresh for that
circuit, sent to that holder and to no one else. The holder comes on a new connection, in a new
channel, whose one ask is to come and carries that value and nothing more, and the answer joins.
The ask to come is neither signed nor tagged: what admits it is the value, which crossed sealed
on the channel the holder stands on. A value is good for one coming, and ends when a holder
comes with it or when the 20 seconds a relay waits for a holder run out. So a reservation
carries no time, a relay reads no clock to admit one, and no label, signature or tag crosses
outside a channel on any leg.

**An open is good for one channel.** An open names the door's label and the caller's label, each
an Ed25519 public key, and carries a signature and, where the relay's rule is narrowed, a tag.
The signature is the caller's label's, over the ASCII bytes `kotton-relay-open`, the channel's
hash and the door's label. The tag is HMAC-SHA256 under an admission key, over the ASCII bytes
`kotton-relay-open-tag`, the channel's hash, the caller's label and the door's label. So what an
open presents is bound to one open, since a channel carries one ask; to one label, the door's;
and to one relay, since the hash covers that relay's key and its fresh value, and no other relay
can complete a channel with that hash. Nothing in it is good on another connection, so an open
carries no time and a relay reads no clock to admit one.

**An open is sealed to the relay that admits it.** Whoever makes an open seals it to the relay
whose channel it is made over, under two values of that relay: its key, and the fresh value it
sent in that channel's second message. The seal is one message of the Noise Protocol Framework
(revision 34), the KN pattern under the framework's `fallback` modifier,
`Noise_KNfallback_25519_ChaChaPoly_SHA256`, with the relay in the initiator's place, where it
sends nothing.

```text
the relay that admits                       the one who opens
   -> e, s      its fresh value in this channel and its key: held already, not sent
   ...
                                            <- e, ee, se     payload: the open
```

The prologue is the ASCII bytes `kotton-relay-open-seal` followed by the channel's hash. The
relay's two values enter the seal's hash in the order written, its fresh value and then its key:
the framework writes a pre-message of both as `e, s` and shows the modifier over no pattern that
already has one, so this page fixes the order and the golden encodings hold it. The one who
opens draws a fresh value for that open and makes the two exchanges with it, and the message is
that value's public half and then the open, sealed, with its tag: 48 bytes more than the open.
Nothing follows the message, and no key the pattern would yield after it is kept. Either side
stops if an exchange yields all zeros. An open is padded to one length before it is sealed, so a
sealed open is one length whether it carries a tag or none.

The relay opens the seal with the private halves of the same two values. For that it keeps the
private half of its fresh value until it has read the channel's one ask, or until its wait for
the ask has run out, and no longer. A seal that does not open is answered not admitted, in the
one form. Every open is sealed so, made at a relay the caller stands at or carried to another,
so a relay is handed one form of open whoever made it and however it came.

So a seal opens at one relay, the one that holds that key and drew that fresh value; on one
channel, the one of that hash; and for as long as that relay still holds the value, which is at
most the 10 seconds it waits for an ask. That is an open's freshness, and still no relay reads a
clock. A relay that carries an open is handed the sealed open, which names no label, and where
the two values sealed to are the far relay's it holds neither private half that opens it. What
that rests on is said below.

- *Why.* The question asked of a relay that carries is the one asked of any surface: does what
  it is handed compose into a record, and whose? A door's label is the same at every open of
  that door for its hour, and the door for the hour of a mailbox or a storage is a label whoever
  holds its line can make. A relay handed the labels of what it carries would hold, beside a
  device's address, which doors at which relay that device opened and how often: a record of
  whom a person reaches, at a party that needs none of it to carry. What a relay needs in order
  to carry is the far relay's address. So the label is taken out of what a carrying relay is
  handed, and no rule is set beside it saying what such a relay must not keep. That is the
  practice read under Prior art, where "The client encrypts the transmission (`SKEY` or `SEND`)
  to the destination router using the shared secret computed from per-command random key and
  router's session key", so that the "proxy does not know how many different queues a connected
  client sends messages and commands to". Why two values and not one: of a payload sealed to a
  recipient's lasting key alone the framework says "If the recipient's static private key is
  compromised, even at a later date, this payload can be decrypted"; sealed to a fresh value
  alone, an open would be read by whoever supplied the value, and a device is told a far relay's
  fresh value by the relay that carries. Under both it is what the framework calls encryption to
  a known recipient with weak forward secrecy, "based on an ephemeral-ephemeral DH and also an
  ephemeral-static DH involving the recipient's static key pair".
- *What the seal rests on.* For an open made at a relay the caller stands at, the fresh value is
  the one the caller's own channel delivered under that relay's key. For an open that is
  carried, the device is told the far relay's fresh value by the relay that carries, and cannot
  check it. A value reported that is not the far relay's makes a seal the far relay does not
  open, so that open is refused; and the carrying relay does not open it either, since the seal
  is also to the far relay's key. The framework states what is left: where the fresh value "may
  have been forged by an active attacker", that party "could later compromise the recipient's
  static private key to decrypt the payload". So what a carried open's seal holds, should the
  far relay's key later be taken, rests for that one value on the word of the relay that
  carried, and that is conceded, in Consequences. At first contact a device names no key and
  seals to the key its relay reports, so there the seal keeps an open's labels from the carrying
  relay on that relay's word alone; both labels are made for the one ceremony and end with it.
- *Where this page leaves the framework.* In two places. First, the framework says "Users are
  recommended to only use the handshake patterns listed below, or other patterns that have been
  vetted by experts to satisfy the above checks", and `KNfallback` is not among those listed;
  the framework shows its `fallback` modifier only where a first handshake was abandoned, and
  here none was. The modifier applies by its own rule, since `KN`'s first message is `e`, and
  the four checks are met so: each side makes exchanges only with keys it holds; no key is sent
  twice, the relay's two being pre-messages and the opener's fresh value sent once; each
  exchange is made once; and the fourth, that a party which has made an exchange with its own
  static key "must not call `ENCRYPT()`" before an exchange with its own fresh value, binds only
  the relay, which encrypts nothing under the seal, while the one who opens encrypts only after
  exchanges between its fresh value and both of the relay's values. No one outside this project
  has vetted the pattern, and the golden encodings hold its bytes. Second, the framework says
  "Every party in a Noise protocol must send a fresh ephemeral public key prior to sending any
  encrypted data. Ephemeral keys must never be reused. Violating these rules is likely to cause
  catastrophic key reuse", and the relay's fresh value serves the channel and then the seal.
  This page reads the rule by the harm it names: the relay sends nothing encrypted under the
  seal; whoever seals sends a fresh value of its own first, made for that open; and the two
  protocols' names and prologues differ, so no key of the channel is derived again in the seal.
  The value is used for one more exchange and then dropped, as RFC 0005's recovery claim already
  has a responder do with its own. A page that takes the seal takes this reading with it.
- *Read in.* *The Noise Protocol Framework*, revision 34, sections 5.3, 7.1, 7.3, 7.7, 10.2 and
  14, as above. *Simplex Messaging Protocol*, "Proxying sender commands", as under Prior art.
- *What it costs.* No exchange more: the fresh value rides the answer reached and the seal rides
  the open. In bytes, 48 on each open and its padding to one length, and 32 on the answer
  reached. In work, a fresh value and two exchanges for the one who opens, and two exchanges for
  the relay that admits, which also keeps one private half for at most 10 seconds on each
  channel. A person does not see it.

**A relay's rule tells one who stands from one who opens.** A relay's rule is one of three, as
it was: only its operator's devices, the people its operator invites, or anyone. To stand at a
relay is to hold reservations there and to ask it to carry. To open is to open a door someone
who stands there holds. A narrowed rule reads a tag under one of three keys. The operator's own
devices hold the first, and it lets them stand and open. A person the operator invites to the
relay is handed the second, which lets their devices stand and open, and with it the third, to
pass on. The third is the key a reach note hands a contact and a mailbox or a storage hands a
tenant: it lets its holder open and nothing else. Which of the keys a relay reads is its rule.
*Only its operator's devices* reads the first alone, to stand and to open, so under it the
second lets no one stand and neither the second nor the third opens. *The people its operator
invites* reads the first and the second to stand, and any of the three to open. The three are
three keys: a relay refuses a rule whose third key is its first or its second, the one before
each included, and a device refuses a key to open that is a key it stands with wherever it reads
the two together, in a mailbox's or a storage's word, in an operator's invite, in what one of
its person's own devices hands it and in what it keeps. Each key says one of those who hold it
and never which. A relay whose rule is anyone reads no tag, so it cannot tell one who stands
from a stranger.

What a device does when its stand is not admitted. Those of a person's own devices that hold
that person's keys hand each other, for the relay each stands at, the key it stands with there
and the key to pass on, as a pair, inside a channel RFC 0005's handshake makes between the two,
so a relay that carries that channel reads neither key. A device refuses a pair whose key to
pass on is the key to stand with, as above. A device that holds no key to stand with at a relay
holds the first pair it is handed for it. A device that holds one keeps it: a pair it is handed
takes that key's place only after the relay has refused the key held and admitted the key
handed. Where a relay answers a stand not admitted, in a channel completed under that relay's
own key, the device makes the stand once more under each other key that one of its person's own
devices last handed it for that relay, each in a channel of its own completed under the same
key, and at no other relay. Beside the pair it holds, which stays until the relay refuses it, a
device keeps of the pairs one device handed only the last, and stands under no earlier one: a
later pair is that device's own word that the earlier is no longer what it stands with. So
beside the pair it holds a device keeps no more than one pair for each device that hands it one,
and no history of a person's keys at a relay. The first key the relay admits the device keeps,
with the key to pass on that was handed with it, in place of the key the relay refused. Where
two of a person's own devices last handed it one key to stand with and different keys to pass
on, the device makes one stand under that key, and the key to pass on it keeps with it is the
one in the pair that reached it later. Where that key is the key it holds, nothing it holds
changes, the key to pass on included, and the pair is still the last that device handed. Only
the relay's own answer, in a channel completed under its key, moves the device from one key to
the next: a stand that fails short of that answer says nothing of the key, so the device makes
no more stands for that refusal. Where the relay admits none, the device keeps what it held and
says that the relay did not admit it. It makes at most one stand for each such key at each
refusal of the key it holds, makes them again at the next refusal, and makes none while that key
is admitted. The key an operator's device keeps for the relay it operates is never replaced so.
So what tells a later key from an earlier is the relay's own answer, and between two pairs
handed it, by one device or by two, it is the order they reached it in, each inside a channel
made with the device that handed it; nothing is carried beside a key to say either: no count and
no time. Between the two keys a relay reads for a place, the current and the one before, nothing
tells them apart, and a device keeps the one it holds until the relay refuses it. A person none
of whose devices holds a key the relay admits stands a device there again with an invite from
the relay's operator.

- *Why.* What a key lets its holder do is one thing. To stand is to be carried outward, and
  what a relay carries outward is seen as coming from the relay's address; to open is to reach a
  door someone who stands there holds. Practice keeps the two apart. A proxy that sends outward
  under its own address serves its own people only, since otherwise traffic is "attributed to"
  the proxy, and such a proxy "ought to restrict its use to authenticated users". At an onion
  service's introduction point, the cell that establishes the point is signed under the
  service's key, and the cell that introduces a client is admitted by what the client knows of
  the point.
- *Where this page leaves practice.* Practice gives each person a credential of their own, so
  that one can be withdrawn and each can be counted. That is a row for each person at a relay,
  and a history under it, which principles III and VII do not allow. Here a key says one of
  those who hold it and never which. What a person notices: an operator who removes one person
  rotates the key that person held and hands the new one to those who remain, and the key
  before it is read until the next rotation. The seam is a token that proves its holder is one
  of those admitted and cannot be linked to another, as Privacy Pass issues, "unlinkable proofs"
  in place of a credential that follows a person.
- *Read in.* *Proxying UDP in HTTP* (RFC 9298), Security Considerations, in the working group's
  own copy, `draft-ietf-masque-connect-udp` in `ietf-wg-masque/draft-ietf-masque-connect-udp`.
  *Tor Rendezvous Specification, Version 3*, sections 3.1.1 and 3.2, `rend-spec-v3.txt` in the
  `torproject/torspec` repository. *The Privacy Pass Architecture* (RFC 9576), Introduction, in
  the working group's own copy, `draft-ietf-privacypass-architecture` in
  `ietf-wg-privacypass/base-drafts`. The RFCs as published could not be reached.
- *Not built.* Unlinkable tokens, which are not designed.

**What an operator says to a relay is an ask, and the relay's answer is the channel's.** A
relay's operator says two things to it: to read its rule, and to set it. Each is an ask, made in
a channel as any ask is, and what the relay answers is that channel's one answer, so what an
operator is told of a relay is told by the machine whose key completed the channel. The
operator's device makes the channel itself, to the relay it operates, whether or not it stands
there, and only under the key it holds for that relay, which the relay's line named when the
operator completed their own key: a device that holds no key for a relay says nothing to it as
its operator. No relay carries an operator's ask. A channel carries one ask, so a read and a set
are two channels, and so are two sets.

The ask names the operator's key, an Ed25519 key, and says which of the two it is. A set names
the rule, one of the three, and has a place for each of the three keys, in the order above, each
holding a key or none. A read has the same places, the rule's among them, each holding none, and
a relay that reads anything else there answers not admitted. The ask carries a signature, the
operator's key's, over the ASCII bytes `kotton-relay-operator-ask`, the channel's hash and the
ask as it is written, from its kind to the last of its places. An operator's ask is one length
whatever it says, a read or a set, naming three keys or none, and the golden encodings hold that
length, with what the bytes of a place that holds none are and that a relay checks them, as they
do for an ask to be carried.

A set gives the relay the rule named. A key in a place, where it is not the key the relay
already reads first for that place, takes the place: the key before it is read until the next
rotation, as above, and the place's count, the number of keys that have taken it, rises by one.
A place that holds none, or the key already read first there, changes nothing, so a set said
twice is a set said once. A set that names the rule held and no key that would take a place is
answered with the rule, as a read is. A relay keeps a set before it answers it, so the rule it
holds after a stop is the rule its operator was told. A reservation held when a set is kept is
asked the rule now held, over the hash and the tag it was made with, and one that rule would not
let stand ends: the relay closes its channel. An operator's ask reaches the rule and nothing
else a relay holds. Who a relay's operators are is said at the relay's own machine and by no
ask, so no key that crosses a channel adds an operator or keeps one from being removed.

The answer to an operator is one of four kinds, each of one length, and each carries the rule
the relay now holds and the three counts: a count and never a key. *The rule* answers a read,
and a set the relay kept. Three answer a set it did not keep, after which nothing has changed:
the rule named reads a key for which the relay would then hold none; the key to open is a key
that stands, as above; the relay could not keep it. No other answer to an operator's ask exists
but not admitted.

A relay admits an operator's ask where the key it names is one of the operators its state names,
read when the ask is read, so a key removed at the relay's machine is not admitted at its next
ask, and where the signature holds under that key by RFC 0006's rule. Any other is answered not
admitted, in the one form: bytes named as the key that are no key by RFC 0006, a key that is no
operator's, a signature that does not hold, an ask of another length, a rule that is none of the
three, and a place whose bytes are neither a key nor none. Of an ask of the one length that
names a key, a relay reads its operators and checks the one signature under the key named,
whether or not that key is an operator's, and only then answers. So between a key that is an
operator's and one that is not, not admitted is one in its form and in the work done before it,
and a caller that is no operator is told nothing of who is. An ask that names no key, or is of
another length, is refused before either, which tells a caller only what it wrote. An operator's
standing reaches these two asks: it lets no one stand, open or be carried, and a tag lets no one
say them.

What an operator says is good for one channel. The signature is over the channel's hash, so it
is bound to one ask, since a channel carries one; to one relay, since the hash covers that
relay's key and its fresh value, and no other relay can complete a channel with that hash; and
to the 10 seconds a relay waits for an ask. That is the whole guard against a request said
twice. An operator's ask carries no time, and a relay reads no clock to admit one and keeps no
time of a set and no count of asks to tell a later one from an earlier: no two channels share a
hash, so there is nothing for a time to tell apart. A relay does what it is asked in the order
it reads the asks, as many in a second as its operators say. One device says one thing at a time
to a relay, as below, so its asks are read in the order it said them. Where two devices of a
relay's operators set the rule within one wait, the last the relay reads stands, each is
answered with the rule as it stood after its own, and the counts in a later read show the other.
With this, no ask at a relay is admitted by a clock.

What a device does with the answer. *The rule* it shows, and after a set it shows that the rule
was kept. An answer that a set was not kept it says by name, which of the three, and that
nothing changed. Not admitted it says as the relay's own word, since it came under the relay's
key, and as what it is: this relay did not admit the request, either because this key is not one
of its operators or because the relay does not know the request, being of a build before it; the
answer does not say which, and the device says both, with what mends each. It does not say the
request by any other route, to that relay or to any. Where a channel ends with no answer, the
device says the relay did not answer, and of a set that it may have been kept. A relay reads an
ask within 10 seconds of its second message or not at all, so the device says nothing more to
that relay as its operator until the answer has come or 10 seconds have passed since it read
that message. Then it reads the rule before it says the set again, which changes nothing where
it was kept. Every `host` verb that says something to a relay as its operator says it so and
reads the answer so: `host relay rule`, `host relay invite` and `host relay forget`, `host
enrol` of a relay's line, and a rotation a device makes for its person. A read answered with the
rule is the relay's word that the key is one of its operators, and is the one check a device has
of that.

- *Why.* An answer is believed for the key it came under. A relay proves its key by completing
  a channel, and a channel is not continued, so what is said on another connection is said
  under nothing the relay proved, and a refusal there is the word of whatever answered at the
  address. Said in the channel, the request reaches the relay that was proved and no other
  machine, and its answer, a refusal included, is that relay's. The guard follows from the same
  place. A request made over a time needs a clock at the relay and a last time kept there, and
  bounds how often an operator may speak by the clock's grain. A request made over the channel's
  hash is already unlike every other, at this relay and at any, and needs neither. The answer to
  one who is not an operator is the one that already exists, because an answer of its own would
  say that an operator's ask is known there and that the caller is not one.
- *What it hands, and to whom.* The relay is handed the operator's key, the address the
  operator's device connects from, when, and which of the two was said. The key it keeps
  already, in the file its operator wrote it in; the rest is what a relay is handed of any
  caller. It is the operator's own relay, so what lasts of this is the operator's own record, as
  the first row of the table below is. An operator's key is made for one relay: `host mint`
  makes a key for each, and a device does not complete a second relay under a key it keeps for
  another, since one key at two relays tells whoever sees both that they are one operator's. A
  relay cannot hold that of a key typed at its own machine; where an operator enrols one key at
  two relays, the two files that operator wrote hold it, and no ask puts it anywhere else. So
  that it stays there, a relay writes down no operator's key, and nothing made from one, beside
  an address or a time: of an operator's ask it writes that one was answered, and with which
  kind, and it counts them as one number and not for each operator. The run that reads
  everything a relay wrote, below, holds this with the rest: no operator's key in any spelling,
  outside the file its operator wrote. That nothing made from a key is written is held by
  review: a run cannot read it. The operator's key, the signature and a rule's keys cross sealed
  in the channel, to the relay whose key completed it and to no listener. The lengths of the two
  frames are an operator's ask's own, so the network between is shown that an operator's ask was
  made, from which address and when, as a frame's length shows it the kind of any ask; it is
  shown no key.
- *What it costs.* One channel for each thing said, so a rule read and then set is two
  exchanges. An operator whose relay is of a build before this ask is told not admitted, with
  both things it may mean, and not that the relay is older.

**An address says its kind, and a key may have more than one.** Every address this protocol
writes for a machine to read is written one way: a relay's, in a relay's line, in a reach note's
entry for that relay, in a mailbox's or a storage's line where it names the relay it stands at,
in an operator's invite and in the ask to be carried; and a mailbox's or a storage's own, in its
line. An address is one byte of kind, two bytes of length, most significant first, and then that
many bytes, which the kind defines. The kinds are one numbering, whatever an address is the
address of. No kind is 0. Version 1 defines two.

Kind 1 is a relay's address, reached by a stream. Its bytes are, in order: one byte that is 0
where the stream beneath is plain and 1 where it is TLS; one byte for the form of the host, 1
for an IPv4 address, 2 for an IPv6 address and 3 for a name; the port, two bytes, most
significant first, and never 0; and the host. An IPv4 address is 4 bytes. An IPv6 address is 16
bytes, carries no zone, and is never an IPv4-mapped address, which would be a second spelling of
an IPv4 address. A name is 1 to 253 bytes: labels of 1 to 63 bytes, each of the letters a to z,
the digits and the hyphen, neither beginning nor ending with a hyphen, joined by single dots,
with no dot first or last; a name in another script is written in its A-label form; and the last
label is not all digits, so no name is the text of an IPv4 address. Kind 2 is the own address of
a mailbox or a storage, reached by QUIC, for a device set to dial that one: the form of the
host, the port and the host, as kind 1 has them, and no byte before them. An address of kind 1
or kind 2 written any other way, with a length that does not fit its fields among the ways, is
no address, and the list that holds it is no list.

Addresses are written as a list: one byte, the number of addresses, 1 to 8, and then each
address. An address's bytes, after its kind and its length, are at most 512. Whoever writes a
list writes its addresses in ascending order of their bytes, kind and length included, and none
twice. A list written otherwise is no list; nor is a list of no address or of more than 8, one
that holds an address of kind 0 or of more than 512 bytes, or one whose lengths run past its
end. Every reader checks. The entry or the line that carries what is no list is refused whole; a
note that holds such an entry still verifies, is handed on as written, and keeps its other
entries; and an ask that carries one is answered not admitted, in the one form, since a tag
cannot be read over a list that has no end. A length of zero is allowed to a kind the reader
does not know, and never to kind 1 or kind 2. The order of a list says nothing: it has no order
of preference, as a person's set of relays has none.

A relay's key carries one list, and a mailbox's or a storage's key one for its own addresses,
where its line gives any. A reach note's signature, and the tag of an ask to be carried, cover
the list as it is written: the count, and each address with its kind and its length. A reader
that does not know an address's kind passes over that address by its length and keeps its bytes:
it connects to no such address, it hands the list on unchanged, and a note that carries one
verifies as any note does. A reader rewrites nothing: it does not sort a list, drop an address
from one or write an address another way. A relay is reached at an address of kind 1 and a
mailbox or a storage at one of kind 2, and an address of the other kind in a list is passed over
and kept as one not known is.

A relay is one relay by its key, and not by its list. Where a holder has two lists under one
key, it uses the one from the note or the line it took last, and the other is not an error. A
list as written is held by each contact the note is handed to, and is read by each relay that
carries to it, the bytes of kinds they cannot read included; a mailbox's or a storage's line is
held by each tenant it was handed to. A relay's line is its operator's word, and `status` shows
each address of it, one of a kind not known as its kind and its length. Whoever holds a list is
told by it that those addresses are one relay, which is what a name that resolves to several
addresses tells.

A device that stands at a relay connects to it at one of its addresses at a time, any of kind 1,
and tries another where that one does not answer. Where the list of a relay its person added
holds no address of a kind the device knows, the device says so by name. A relay that carries
tries each, below. At first contact a person says one address beside the code: `contact pair`
shows the first of the list as written, unless the person names another. A line prints each
address in a text form, which is the CLI's to fix; what is kept, signed and tagged is the bytes.

- *Why.* An address is under two things that do not change once a version is tagged: the
  signature of a reach note and the tag of an ask to be carried. A kind said in a byte from the
  first version is one byte; a kind added afterwards would be a second form of note that every
  device reads beside the first. A kind is not said by a scheme in a string of text, because
  text under a signature has more than one spelling for one address, and two spellings are two
  values. For the same reason a list has one writing: an order or a repeat left to whoever
  writes a line would be a value of the writer's own, signed into a note, handed to every
  contact and read by every relay that carries for one. The bounds are in this page and not
  beside the encodings because a reader of version 1 refuses a list over them, so two builds
  that differed on a bound would differ on whether a person can be reached. The own address of a
  mailbox or a storage is in the one numbering because its line is read by another person's
  build, so its form is fixed with the first version whether a page says so or not.
- *What it costs.* Three bytes on each address and one on each list; an ask to be carried at one
  length, below, whatever it names. A list of version 1 is never longer than 8, under any later
  page that keeps version 1's readers, and under such a page the bytes of kinds 1 and 2 are
  never widened: what is new is a new kind. A person does not see it.
- *Not built.* Every connection to a relay made where the stands went. The reference's device
  tries each address of kind 1, in the list's order, when its person adds the relay, and keeps
  the first that proves the key. Where that one stops answering afterwards, it tries the others
  in that order and stands at the first that proves the key, and an open it makes through that
  relay, to another of its person's devices, to a mailbox or a storage, or as a delivery to a
  contact, goes where its stands are. These do not: where one of those devices, a mailbox or a
  storage names the relay it stands at, the key is proved at the address it named; first
  contact's door is stood at and opened at the address the device kept; an invite's door is
  stood at the address its holder kept and opened at the address its code names; and the
  reference's `kvaultd` tries a sleeping sender's outbox at the address it kept.

**A device asks a relay it stands at to carry one open.** The ask names the far relay by its key
and its addresses, the list a reach note or a mailbox's or a storage's line gives under that
key, as written, and carries a tag under a key that lets the device stand: HMAC-SHA256 over the
ASCII bytes `kotton-relay-carry-tag`, the hash of the channel between the device and that relay,
the far relay's key, or 32 zero bytes where the device holds none, and the list as written. An
ask to be carried is padded to one length before it is sealed in the channel, as an open is,
whatever the number and the size of the addresses it names; with at most 8 addresses of at most
512 bytes that length is fixed, and the golden encodings hold it, with what the padding bytes
are and whether a relay checks them, as they do for an open.

```text
device                     a relay it stands at              the far relay
1. channel, as above
2. -> to be carried: the far relay's
      key and addresses, and the tag
                           3. channel, as above, as the caller
4. <- reached: the key the far relay
      proved, that channel's hash, and
      the far relay's fresh value in it
5. -> an open, made over that hash
      and sealed to the far relay
                           6. -> the sealed open, as it was given
                           7.                                <- its answer
8. <- the far relay's answer
   then, if it joined, the circuit's bytes both ways, as they are
```

The carrying relay connects to each address of the list that is of kind 1 and of the class it
opens to, below, in any order or together, and makes the channel as its caller at each, under
the version of the channel the ask was made in. It keeps the first at which the key delivered is
the key the device named and closes the others; where the device named none it takes the key the
first to complete delivers. It tells the device the key, that channel's hash and the fresh value
the far relay sent in it. The device makes its open over that hash and seals it, as above, to
that fresh value and to the key it holds for the far relay, or, where it holds none, to the key
it was told. What the device then hands its relay is the ask the far relay is to read, whole:
the kind byte of an open, which the device writes, and the sealed open. The carrying relay
passes it on unchanged, that byte included, as the far channel's one ask, and writes no byte of
it. It checks two things first and no more: that the byte is an open's, and that what follows is
of a sealed open's one length. Anything else it answers not admitted, and passes nothing. It
passes the answer back. It is handed no label, no signature and no tag of the open, and what it
passes it opens only where a value sealed to was its own and not the far relay's, which is said
under the seal, above. If the answer joins a circuit, the carrying relay carries the circuit's
bytes between the two connections until either closes, and then closes the other. The device
cannot check what its relay tells it of the far relay, and what that leaves is bounded: an open
made over a hash is good only at the machine that completed that channel; what the circuit then
carries is sealed to the door's key, which no relay holds; and a seal opens only under the two
values the device sealed to, of which the fresh value, and at first contact the key, are that
relay's word. That last is conceded, in Consequences.

**What a relay carries outward, and what it cannot.** Each bound is stated with what makes it
necessary, and where a shape does the work no rule is added.

- *For whom.* For a caller whose tag lets it stand, and for no other. The tag is necessary
  because a relay must be reachable from any network and what it carries outward is seen as
  coming from its address. A relay whose rule is anyone carries outward for nobody, because it
  reads no tag and could not tell whom it carried for; that is the absence of the thing and not
  a check on it.
- *What.* One open, for each ask. What a relay passes to another relay is the one frame of a
  sealed open, and after it joins, a circuit's bytes. It passes no ask to be carried, so no
  relay is asked by a relay to carry, and a path has two relays at most. It is not a tunnel:
  before the far machine has completed a relay's channel under the key named, the carrying relay
  sends it only bytes the carrying relay made, and nothing the device chose but the addresses.
- *To where.* To the addresses the device gave, each once, and to nowhere the far relay then
  names. The proof of the key is necessary because an address is the device's word. A relay
  opens an outward connection only to an address that is reached from anywhere: one the IANA
  special-purpose address registries for IPv4 and IPv6 do not list as other than globally
  reachable, so not loopback, not link-local, not a private or shared range and not unspecified;
  and, as rules of this page's own, not a multicast address and not an address of the relay
  itself. An IPv6 address that embeds an IPv4 address in a form this page names is read as that
  IPv4 address would be, by the IPv4 registry and by this page's own rules, as well as by its
  own row, and is reached from anywhere only where both readings say so. The forms are these and
  no other. One is in a row that is globally reachable, the translation prefix `64:ff9b::/96`,
  whose last four bytes are the IPv4 address. Four are not reached from anywhere by their own
  rows, whatever they embed: the local-use translation prefix `64:ff9b:1::/48`, 6to4,
  `2002::/16`, Teredo, `2001::/32`, and the IPv4-mapped form, `::ffff:0:0/96`. Three ranges are
  not reached from anywhere, as rules of this page's own, whatever a registry lists and whatever
  they embed: the IPv4-compatible form, `::/96`, the IPv4-translated form, `::ffff:0:0:0/96`,
  and site-local, `fec0::/10`. An address that carries an IPv4 address in any other place, under
  a translation prefix a network chose or in an interface identifier, is read by its own row
  alone: nothing in the address says so, and a relay cannot know it. What such a network does
  with the address is its operator's to bound, and not this page's. Where an address is a name,
  the relay tries it at one of the addresses the name resolves to, and the bound is read on that
  one. The bound is read on each address of a list,
  and an address of a kind the relay does not know is one it opens nothing to. The bound is
  necessary because a relay stands on a network of its own as well as on the internet, and a
  carry is for the second: a relay carries between relays that anyone can reach, and a relay on
  an operator's own network is reached by the devices on that network. A relay's operator may
  name addresses outside the class that the relay carries to, which is how two relays on one
  machine or one network meet: in the relay's own configuration, on its machine, by address and
  port; no ask and no `host` verb sets it; and it is empty until named. To any other address the
  relay opens nothing, and where it opens to no address of a list it answers not reached. The
  registries are those RFC 6890 set up; that RFC could not be reached when this page was written
  and is cited by its name.
- *How many.* One outward connection for each address of an ask, of which one is kept, each
  opened by that ask and closed with it, so none outlives the connection that asked, and no ask
  opens more than 8, since a name is tried at one of the addresses it resolves to. In all, as
  many at once as its operator set; this bound is necessary because a tag says one of those who
  stand and never which, so a relay has no smaller thing to count by.
- *For how long.* A carrying relay waits 10 seconds for the far relay's second message and 30
  for its answer to an open, and a relay waits 20 for a door's holder to come. The wait for a
  second message is one wait, counted from the ask, whatever the number of addresses. The answer
  not reached is given at one time, 10 seconds after the ask, whatever happened at any address
  and whenever it happened, so that the answer is one in its timing as it is in its form. This
  page sets no limit on the life or the size of a joined circuit: a relay cannot tell a message
  from a drive's sync, and an operator who bounds what it carries bounds all of it alike.
- *What a refusal looks like.* An answer is one of: joined; nobody holds that door, which is the
  answer too where a holder was told and did not come within the wait; not admitted, in one form
  whatever the caller lacked, a seal that does not open, an ask of a kind not known and an ask
  that carries what is no list included; full, which says to try again; from a carrying relay,
  reached, or not reached, in one form whether the far machine did not answer, did not complete
  the channel or proved another key; and, to an operator, the rule, or one of three that say a
  set was not kept, above. A carrying relay marks the far relay's answer as the far relay's. No
  answer carries a reason beyond its kind. Only not reached is held to one time: not admitted is
  one in its form, and its timing is held to nothing but what is said of an operator's ask,
  above.

The values of the waits are written beside the golden encodings.

The class is written there too, as a list with a date. It has one row for each entry of the two
registries as they stood on that date and one for each rule of this page's own, an address of
the relay itself excepted, which no list can hold. A row is a range, an address inside it and
the answer; where one range lies inside another, the narrower answers; and a range read both
ways has a row for each answer. The list holds nothing that the registries of its date and this
page do not say. A relay reads the class from the list and not from the registries as they stand
when it runs, and an implementation holds every row in a test, so two builds that hold the list
of one date give one answer for one address. A registry that changes changes no relay's answer
until the list does. The list is changed by a pull request where it is written, under a new
date; that changes no byte of an ask or an answer, so it changes no version of the channel.

- *Not built.* An embedded address read both ways, the three ranges of this page's own, and the
  list with the case that holds it row by row. A carry to an address whose stream is TLS: the
  reference's relay opens nothing to one.

**The far relay admits the open as it admits any.** It opens the seal and reads the signature
and, where its rule is narrowed, the tag, on its own channel, and tells the door's holder to
come, as it does for an open a device makes. A device that opens a door at the relay it stands
at makes the same ask on the same route, sealed in the same way, so the far relay is shown
nothing that says the caller is a relay, gives the carrier no standing, keeps no list of relays,
and is not asked to know. No relay proves a key of its own to the relay it carries to, and no
relay decides which relays it speaks with by a key: that would put a durable, proved key on a
route and need a list of relays, and a list of relays is an asset in whoever holds it and an
authority over who can meet whom.

**A door for strangers admits an open that carries no tag.** A holder may make a reservation for
strangers: the relay admits an open that names it without a tag, whatever the relay's rule.
There are two kinds. A ceremony's, first contact's or the invite's of a mailbox or a storage, is
under a label a spoken code derives, admits one open and ends. The door for the hour of a
mailbox or a storage, below, admits any number, within the reservation's own bound of places. To
an open without a tag at any other door, and at no door, a narrowed relay answers not admitted,
so the answer does not say whether a door stands.

- *Why.* A place to meet lets one who has not been met knock, and what stands behind the door
  proves itself and admits. That is the practice of a rendezvous: at an onion service's
  introduction point a client needs to know the point and its key and nothing more, and the
  service, not the point, decides whom it answers. Here the one who knocks must make the door's
  label, which takes the code or the line, and what answers is the ceremony or RFC 0005's
  handshake, which a relay cannot stand in for. Were a narrowed relay to ask a tag at such a
  door, a person recovering from a phrase would need a relay's key they have no device left to
  hold, and recovery would ask more of them than a phrase and a line. The relay's rule is not
  set aside by a stranger: the door is made by a holder the rule let stand.
- *Read in.* *Tor Rendezvous Specification, Version 3*, sections 3.1.1 and 3.2, as above.
- *Not built.* The door for the hour of a mailbox or a storage. The reference's relay admits a
  door for strangers of either kind, and a ceremony's is stood at; no holder stands at a door
  for the hour. A label for that door that only its holder can stand under is not designed.
  Practice has an answer, a key blinded for each period: "Any client that knows the hidden
  service's public identity key can derive these blinded signing keys for a given period", and
  only the service can sign under them. It is read in the same specification's Appendix A and in
  *Key Blinding for Signature Schemes*, `draft-irtf-cfrg-signature-key-blinding` in the `cfrg`
  organisation's repository of that name, which is a draft and no RFC. It would be a second way
  to make an Ed25519 key, and RFC 0006 is read against it before it is taken.

**What the ends prove is not changed by a relay that carries.** Read against RFC 0005, rule by
rule.

- *A transport carries bytes, and a process that holds no key answers nothing.* Each relay is
  such a process for the door's key. After the answer that joins, neither frames, seals nor
  reads what it carries, so the frames the ends exchange are the frames one relay carries.
- *The initiator holds the responder's key before it begins.* At a contact's door that key is
  the pair's derivation for the hour, and at a mailbox's or a storage's it is that program's,
  from enrolment or the line. No relay supplies it, and the first message is bound to it, so
  neither relay can answer as the door.
- *One who holds the responder's key can tell that the responder answers there, and no more.* A
  door's label is the public form of the key it answers under, so the relay that admits an open
  is such a one, and a relay that carries it is not: it is handed no label. What the relay that
  admits can tell, that the door answers, the answer to the open already told it. It is admitted
  to nothing: a contact's door admits the key the pair derives for the initiator, which at a
  door a mailbox holds is the key made for that door; the own door of a mailbox or a storage
  admits by the log; the door a mailbox holds for a key to ask admits that key, which is in no
  log; and no relay holds any of them.
- *No durable key crosses outside the channel.* The two labels are the public forms of the
  hour's keys and are shown, in the open, to the relay that admits it and to no relay that
  carries it; neither outlasts its hour. No device's key, no identity and no log crosses to
  either relay, on either leg.
- *A key stolen later opens no recorded connection, and nothing is resumed.* A relay that
  records what it carries holds what a listener holds, and neither relay keeps anything a later
  connection could continue from. An open it carried is sealed under a fresh value the far relay
  has dropped; what that rests on, for an open that is carried, is said under the seal, above.
- *The first frame's wait.* It is the door's holder's, counted from when it accepts the circuit,
  and the delay of a relay that carries falls inside it.

The ceremony of pairing keeps its own frames and its own version, as RFC 0005 left them, and
they cross two relays as they cross one.

**What crosses in the clear.** Between a device, a mailbox or a storage and its relay, standing,
coming, opening or asking to be carried, between an operator's device and the relay it operates,
and between the two relays, on the relay's channel: the version byte, each side's fresh value,
each frame's length, and sealed bytes with their tags; and, from a relay that does not speak the
version sent, one byte that names a version. The highest version a relay speaks crosses sealed,
in its second message. The relay's key crosses sealed, to whoever completed the exchange and to
no listener, and a relay shows it to anyone who asks who it is. The tags that let a caller
stand, the far relay's key and addresses, its fresh value as a carrying relay reports it, an
operator's key and its signature, the keys of a rule, and the answers cross sealed in the
channel. An open crosses sealed twice on each leg, under its own seal and inside the channel
that carries it, so its labels, its signature and its tag are read by the relay that admits it
and are handed to no relay that carries it, on what the seal rests on, above; the fresh value of
a seal crosses inside the channel, and a relay that carries reads it. Then the circuit's own
bytes, which are RFC 0005's: a version byte, two fresh values, lengths and sealed bytes. No
durable key is among what crosses in the clear on either leg, and no signature. This is the row
of a relay's operator for what each relay opens and reads, and the row of the network a device
is on, and of a listener between two relays, for the rest; the threat model gains the last two
with this page. The transport beneath shows what it shows to whoever reaches it, before any
frame: that something at the address accepts the route.

**A relay keeps nothing of what it carries outward.** Principle X's zero lifetime and "holds
nothing past delivery" are the outward leg's as they are the inward one's: a relay holds the
bytes of a circuit only while it passes them, and what it knows of a carried circuit, the far
relay and the address that asked, lives in the memory of the two connections and goes when they
close. Principle VII holds it to more than not buffering: a relay writes down no far relay's key
or address, no label, and no line that sets a far relay beside the address that asked or the
time it asked. What its configuration holds of addresses outside the class it opens to, its
operator wrote there and no ask did. It counts how many circuits it has carried outward and
keeps no count for each far relay. What is to hold this is a conformance run over the
reference's relay after it has carried outward and has answered an operator's read and set: its
state directory and everything it wrote, read whole afterwards, hold no far relay's address or
key and no label, but what its operator named in its configuration, and no operator's key in any
spelling outside the file its operator wrote. A second run holds what the shape decides, of a
relay whoever runs it: everything a relay is handed while it carries an open, on both
connections, is recorded, and neither label of that open, its signature nor its tag is among it.
Principle VII stays labelled, held by review.

What this rule holds, and what it does not. It is a rule for a relay, and a relay a person rents
is run by someone else. One who stands at a relay cannot check it: nothing a relay sends says
what it wrote. A conformance run would hold it of the reference's relay, as built and as that
run configured it, and of no other. An operator who runs other software, or keeps what crosses
their own network, keeps what they choose. So no row below and no claim of this page rests on
it. The rows say what a relay is handed, which the shape decides, and what a rented relay is
handed stays a concession, in Consequences. So principle VII, at a relay a person rents, is held
by nothing in the shape: it rests on that relay's operator, and on the person's own choices of
which relays to add and which network to put beneath. The rule is here for two reasons that need
no trust in an operator: the reference's relay is the project's software and is held to the
principles as its apps are; and an operator who means to keep nothing is given a relay that
keeps nothing.

**A delivery is made on every path at once, and one copy is kept.** A path is a relay the
recipient's note names, reached through a relay the device stands at: where the note's relay is
one the device stands at, the device opens the pair's door there; where it is another, the
device asks a relay it stands at to carry it there, and makes its open with the tag under the
key the note hands for that relay. A device makes a delivery on every such path at once, through
each relay it stands at to each relay the note names, with the same sealed bytes on each. On
each path it opens the label the recipient's devices stand under, and where the answer is that
nobody holds that door, the label made for their mailbox, below. A join is not a delivery: where
what answers a door is the recipient's mailbox, the delivery is carried and not yet
acknowledged. A delivery leaves the outbox when an acknowledgement comes back under a seal that
opens as the recipient's, below, and the first that holds is the answer. Until then the sender's
device tries it again, whether or not a mailbox carried it, so a delivery a mailbox holds is
also still with its sender. An envelope's own key, a public value made fresh for each seal,
names that one seal: a mailbox, and a device that has not yet opened it, know a copy of a seal
by that key and take no second. A message is known by its id, which is inside the seal and is
kept through every seal of it, below: a recipient that has filed a message under that id files
no second, and acknowledges it again. A channel copy goes the same way to each member. An open
for a circuit, to a mailbox or a storage or at first contact, is asked of each relay the device
stands at, at once; the first that joins is kept and the others are closed.

No relay's answer keeps a device from the rest of its set: each path is asked whatever another
answered, and what one relay says of a far relay is said of that path only. What a device says
when a delivery does not go, each by name, naming the relay that said it and since when: a relay
it stands at is not answering, or is not the relay it knows; the far relay was not reached; the
far relay refused the open; nobody holds the door there; a relay it stands at declined to carry,
or is full. `status` shows the same for what is waiting. What is waiting stays in the outbox and
is tried again. A person none of whose relays answers sends nothing beyond their network until
one returns or they add another, which is `host relay add` and a reach note their devices sign
again, asking no one. Nothing falls back to a direct dial by itself.

- *Not built.* A delivery by the carry. The reference's relay carries one open for one its rule
  lets stand, and its device can make that open; no delivery, first contact or path to a mailbox
  or a storage yet asks for one. The reference makes a delivery on every path at once, each
  relay in the note and the device's own, by opening each itself; it keeps one copy by the
  envelope's key and takes the first acknowledgement that holds, as this page keeps; and nothing
  a person reads there names the path that worked, which this page changes.
- *What it costs.* A person who stands at S relays, sending to a person whose note names R,
  makes S times R paths, with the same sealed bytes on each; the reference, whose device stands
  at one relay, makes R. As the reference does it, the paths are raced: as soon as one door's
  answer settles the delivery, the paths still out are dropped, and a copy of theirs that lands
  anyway is dropped by its id and acknowledged again. A range of a share is delivered as a
  message is, so a large share sent by a person with several relays is sent on each of them
  until one path settles each range. With one relay on each side it is one path. With several, a
  person notices a large share taking more of their own line out, by up to as many times as the
  paths, for as long as the race for each range lasts. What bounds it is the size of the two
  sets, which are the two people's own, the size of a range, and that a race ends at the first
  answer that settles.

**What a relay says of a far relay is its own word, in one form, and changes nothing a device
holds.** Everything a device is told of a far relay, but for a circuit that joined and then
proved itself by RFC 0005's handshake, it is told by the relay that carried: that the far relay
was reached or was not, and the far relay's answer to an open. Not reached is one answer,
whether the far machine did not answer, did not complete the channel or proved another key. What
that relay reports of the channel, its hash and the far relay's fresh value, the device uses to
make and seal one open and for nothing else, and a report that is not the channel's makes an
open the far relay refuses. The device says each as that relay's word, naming it as the one that
says it. It acts on none of them but to try again: the note stays as its signer left it, what
waits stays in the outbox, the next try is made as the first was, and no key, no relay and no
path is added or dropped on a relay's word. One thing is read against it: at first contact,
where the device named no key, the key its relay says was reached is compared, inside the
ceremony, with the issuer's record, and a difference ends the ceremony. The key the device then
keeps for that relay is the one the issuer's record names, and never the one its relay reported.

- *Why.* An intermediary that cannot reach the next hop says so, and the one it serves shows
  that to its person: HTTP has a status for an intermediary that "received an invalid response
  from an inbound server" and one for an intermediary that "did not receive a timely response
  from an upstream server", and the field that carries such a report is defined with the
  warning that "the field's content is not verified". This page takes that as it is: a report,
  believed for what to show and for nothing else. It does not take the detail practice allows.
  The same document asks for care in "what information to include". With one answer a relay
  tells whoever stands at it one thing of an address: whether a relay of the key named answered
  there.
- *What a person notices.* The message says which of their relays did not reach which far relay,
  and since when; each such answer comes 10 seconds after its try, and the paths are tried
  together, so the wait is 10 seconds and not 10 for each. It does not say whether the far relay
  is down or another machine now answers at its address. A device set to dial directly sees for
  itself and says which.
- *Read in.* *HTTP Semantics* (RFC 9110), sections 15.6.3 and 15.6.5, and *The Proxy-Status
  HTTP Response Header Field* (RFC 9209), sections 2 and 4, each as published, in the HTTP
  working group's own copy of its specifications, the `httpwg/httpwg.github.io` repository.
- *Not built.* What a device does with that word. The reference's relay gives it: reached, or
  not reached in the one form and at the one time, and the far relay's answer marked as the far
  relay's. No delivery, first contact or path to a mailbox or a storage is yet carried, so
  nothing a person reads names a relay as the one that said it, and no ceremony compares the key
  a relay says was reached with the issuer's record.

**First contact is one case of this.** `contact pair` makes a code and waits at each relay its
device stands at, at a door for strangers under a label the code derives, and shows the code and
one relay's address for the person to say, the one added first unless the person names another.
`contact join <code> --relay <address>` asks each relay the joiner's device stands at to carry
one open to that address, naming no key, under a label made for that dial; with no relay named
it opens at the relays the joiner's device stands at. The named relay admits the open by the
door and is handed no key by the joiner, and the joiner is handed none by it. The joiner holds
no key for the named relay, so its open is sealed to the key its own relay reports, and for that
one open its relay is believed for the key: the door's label is the ceremony's, the caller's was
made for the dial, and neither is used again. Inside the circuit the ceremony runs as it does,
and proves the two people to each other by the code and the digits they compare; it is the
ceremony and not the relay's key that the two rely on, so a machine standing in at the address
can deny the meeting and cannot join it. The record each side sends names the relays that person
stands at, by key, and a joiner whose relay reached a key that is not among the issuer's ends
the ceremony and says so. The named relay is shown the address of the relay that carried, and
that relay the named relay's, as each will be at every delivery after.

A code and a relay's address are not a handle. The code is made for one ceremony and ends with
it or with its time; nothing is reached by it afterwards. A relay's address is durable, and
where the relay is one person's it stands for them, but it reaches nobody: a door is opened by a
label only the pair derives, and a relay tells a caller who holds no label nothing of who stands
there. What a contact keeps that is stable is the identity's key and the signed note that hangs
off it. Pairing by invitation onto one relay stays, for people who mean to share a relay.

**What a device signs for its person outside the log, and who is shown its key.** No key stands
for a person (RFC 0005). Whatever is signed for one outside their log is signed by one of their
devices, by its own key, in the form RFC 0005 gives a signature outside the log, and is checked
by the log as an event's is. What is signed so: the record a person sends at a contact's
pairing; a reach note; a host record, below; a grant handed to another person; the sealed
recovery copy a storage
keeps, when it is replaced; and the act that asks a storage to remove, with its cancel, below.
Each is an everyday act, which one device makes alone whatever the counts in the log say, but
for the one this page holds to the counts, the act that asks a storage to remove. So enrolling a
mailbox or a storage, moving the mailbox and signing a reach note or a host record are each one
device's: a
person leaves a host from whichever device they have in hand, and a note one device signed is
put right by a later note from another. Replacing the sealed recovery copy is one device's too,
as RFC 0005 has it. A message, a channel copy, a share, an acknowledgement and an answer that
asks for a seal again are not on this list. None is signed: each shows who sent it by the seal
it arrives in, to the one it is sent to and to nobody else, below. What is on the list is what
someone other than the one it is handed to checks, or what the rest is checked by: a grant is
checked by whoever holds what it grants, a storage acts on what it is asked, and a note carries
the keys by which what is not signed is known. A share hands what its recipient keeps and nobody
else checks. Where a share hands a right that a holder other than its recipient honours, that
part is a grant and is signed.

A device's key is shown, beside its signature, to the contact the signature is made toward and
to the person's own devices, inside a seal or a channel that only they open, and to a storage
with the act that asks it to remove, which holds that key already. It is shown to nobody else. A
relay and a mailbox carry and hold sealed bytes and are shown no signature. An app is shown
none: an app asks the daemon of the device it runs on, which checks for it and gives the app no
key of a device's. A contact holds the key of each device that signed toward it and of no other,
which RFC 0005 concedes for the log's first form.

- *Changeable with a new version.* A thing a person signs because they chose to, a message, a
  document or a receipt among them. Nothing on this page makes one, and none is designed. It
  arrives with a version, as a kind of receiving key a contact lists once its build reads such a
  thing, below, so a contact on an earlier version is sent none, nothing handed before it
  changes, and nothing is asked of a person. - *Chosen here.* That a share goes as a message
  does and is not signed. That an app is shown no device's key and checks nothing under one. The
  first release has no verb by which an app is handed a grant (RFC 0003), and a page that adds
  one says who checks it.
- *Not built.* All of it. In the reference each of these is signed under one key that stands for
  the identity, but a host record, which it does not make.

**A reach note is one device's word, is made for one contact, and names no device.** A reach
note is what a person tells one contact of where they are reached and what to seal to. It holds
the person's identifier; a number, eight bytes, most significant first, kept for that contact
alone and raised with each note to that contact; the hour after which it is not used; the list
of relays, each with its key, its addresses and the key it hands for that relay, as above; the
person's door keys for that contact, below; and the list of receiving keys, below. It names no
device and lists no device's key: the one key of a device that a note shows is its signer's,
beside the signature. It does not name the contact it is made for, so a note in a third party's
hands says nothing of whom its person knows. It is signed by one device of the person's, and its
signature names the latest event of the log that device holds. It is handed to its contact as
anything is handed, sealed, and at pairing inside the ceremony's channel, with the events of the
person's log that the contact lacks, as roots alone (RFC 0005). A note, and nothing else, is
also handed inside a channel at the pair's door, to a device of the contact's, signed as any
note and sealed to no receiving key there. So two people whose keys for each other have both
passed their spans, or one who recovers that late, reach each other again without pairing again,
once a device of each is on.

A contact takes a note whose signature it takes by RFC 0005's rule, so one made under a root its
copy of the log has seen replaced is refused. The set a note was made under is the last event,
at or before the one its signature names, that carries a signers' root of its own: the
inception, a recovery rotation or a device event. Of two notes a contact has taken, the one made
under the later set stands, and of two made under one set the one with the higher number; where
the numbers are equal, the one whose signed message has the lower SHA-256, as bytes. The relays
a contact reaches a person at are those of the note that stands. A note past its hour is not
used, and one that names an hour more than 90 days ahead is refused.

A person's door key for a contact is what that pair's doors are made from, below. A note carries
a list of door keys, at most one of a kind: a count, one byte, and for each entry one byte for
its kind, its length, two bytes, most significant first, and the key. The kinds are an open list
as a receiving key's are, kind 255 carried the same way, and this page names one, kind 1, an
X25519 key of 32 bytes. A pair's doors are made from the highest kind both people's standing
notes list. A contact passes over an entry of a kind it does not know, and does not take a note
in which it knows none.

The list of receiving keys is a count, one byte, and that many entries. A reader takes any count
its byte can say and holds at most 32, below. An entry is its kind, one byte; the key's length,
two bytes, most significant first, and the key; and its span, which is the number of its first
hour, four bytes, and how many hours it lasts, two bytes, each most significant first, the hours
being those a door's label is made for. A kind is one byte of an open list: 255 is kept back to
say that a number goes on in the bytes after it, and a number once given is given to nothing
else. An entry of kind 255 carries two more bytes of its number before its length, so a reader
passes over it as over any. This page names one, kind 1, below. A reader that meets an entry of
a kind it does not know refuses that entry: it passes over it by its length, seals nothing to it
and never reads it as another kind. The note still verifies, since its signature covers the
entries as they are written, and it keeps its other entries. An entry whose span is of no hours
or of more than 168, and a list that is longer than its count says or runs past its end, is
refused, the entry or the list as it may be.

The receiving keys a contact holds for a person are a set, and not one key. Taking a note made
under the set of the notes it holds, a contact adds that note's entries to those it holds;
taking one made under a later set, it drops every entry of an earlier set. It keeps an entry
until its span has ended, and at most 32 for one person, those whose spans end soonest dropped
first; what a kind keeps longer, to open by, is that kind's to say, below. To send, it seals to
the entry of a kind it knows whose span holds the present hour, and of several the one whose
span began last. A sender that holds no such entry does not send, but for a note, which it hands
in the channel, above: what it would hand waits in its outbox, is shown as waiting on that
person's next note, and is sealed to no key out of its span and to no other key.

- *Fixed once released.* The entry: a kind in one byte, a length, a key and a span, in that
  order; the numbers once given to kinds; kind 1's meaning; that an entry of a kind not known is
  refused and is never read as another; how kind 255 is carried; that a span is at most 168
  hours; that a note names no hour more than 90 days ahead; that a reader takes any count and
  holds at most 32; the list of door keys, at most one of a kind, its entry and its kind 1; that
  a pair's doors are made from the highest kind both standing notes list, and that an entry of a
  kind not known is passed over; that a note is taken in a channel at the pair's door; that a
  set drops the entries of an earlier set of devices; and that a sender with no key in span does
  not send. A contact's build reads each of these, and a person cannot change the build a
  contact runs.
- *Changeable with a new version.* A kind of receiving key, added as a number, with what it is
  sealed to by, a key for each device or one that rests on another algorithm among them; a
  contact on an earlier version refuses that entry and seals to one it knows, so a person who
  moves to a new kind lists both for as long as a contact of theirs does not know it. A kind of
  door key, added the same way and listed beside the old for as long as a contact does not know
  it. How many entries a note carries, how long a span is within the bound, how long a note
  lasts within its bound, and how often a note is sent. The rest of a note, by its next tag (RFC
  0010).
- *Chosen here.* The bounds of 168 hours, 32 held and 90 days; that the entry is refused and not
  the note; that the set is read from the event the note's signature names and is not written in
  each entry; the number and how equal numbers are settled; that a note lists no device and does
  not name its contact; and that the log's events travel with it.
- *Not built.* The reference's note is one for all of a person's contacts, lists every device's
  key, at most 64, is signed under the key that stands for the identity, stands by its number
  alone, and carries no receiving key.

**A message to a person is sealed to a receiving key that is one contact's alone and lasts a
day.** Whatever one person hands another is sealed to a receiving key of the recipient's, and by
a sending key of the sender's: each is made for one contact, for a span of hours. Neither is a
device's key or a key that signs. The public half of each is handed to that contact by the note
and to nobody else, and no two contacts are handed a key in common. So neither key says anything
of a device, of how many there are, of which sealed or of which will open, and nothing a second
contact or a host holds is joined by it.

Kind 1 is two X25519 keys, 32 bytes each, 64 bytes in the entry: the first is the receiving key,
which that contact seals to, and the second is the sending key, which its person's devices seal
by toward that contact. Both are for that entry's span. A seal is made by HPKE in the mode that
authenticates its sender by an asymmetric key, which is mode 0x02, in one call (RFC 9180,
section 5.1.3), with DHKEM(X25519, HKDF-SHA256), which is 0x0020, HKDF-SHA256, 0x0001, and
ChaCha20-Poly1305, 0x0003. It is made to the receiving key of an entry of the recipient's,
chosen as above, and by the secret half of the sending key of the sender's own entry of kind 1
for that recipient whose span holds the present hour, of several the one whose span began last,
in a note of the sender's that the recipient has acknowledged. A sender whose recipient has
acknowledged no such note hands its note first, in the channel at the pair's door, above, where
a note is sealed to no receiving key and by no sending key. A note taken at pairing or in the
channel at the pair's door is acknowledged there, in that channel. The info is the ASCII bytes
`kotton-receive`, the kind's byte, the sender's identifier and the recipient's, 33 bytes each
(RFC 0005), and nothing is the associated data. The value that mode sends beside the sealed
bytes is the envelope's own key, a public value made fresh for each seal. That mode makes its
key from two exchanges with the receiving key, the envelope's key's and the sending key's, so a
seal opens under the receiving key it was made to with the sending key it was made by, and under
no other two, and which two opened it is a fact; and a side refuses an exchange that yields all
zeros, as that document requires. A device opens a seal by trying each receiving secret it holds
for that contact with each sending key it holds of theirs. A contact keeps the sending key of an
entry, to open by and for nothing else, for 168 hours after its span has ended, which is the
week a mailbox holds what arrives, and at most 32 such keys for one person. A contact drops the
sending keys it kept with the entries of an earlier set of devices. What is sealed is what is
handed, with its id, below, and, where what is handed is signed, the signature with what shows
its signer.

How a person's devices come by these keys is theirs alone: no contact, relay, mailbox or storage
reads any of it, and it changes with a new version. In this version they share a seed. It is
kept in each device's sealed copy as that device's own key is kept (RFC 0005), sealed under a
key that also needs a secret the device keeps in its own store, since a person's sending keys
are made from it as their receiving keys are. It is read only while that person's unlock is
open, and is in no recovery copy. A seal is made by a sending key, and opened by a receiving
secret, where a device's signature is made; neither the seed nor a secret made from it is handed
to another process. From the seed a secret steps once a day by a one-way function, and for each
contact and day a device makes that contact's two keys, the receiving and the sending, from the
day's secret and the pair, each under a name of its own, so no key yields another. A note
carries the two keys of the present day and of the seven after, each entry with a span of 24
hours. A device deletes a day's secret, and the keys made from it, when the day has ended, seven
days more have passed, which is the week a mailbox holds what arrives, and the device has since
taken what waited. So on a device that has been on and has taken what waited, the secret half of
a receiving key, and of a sending key, is gone no later than fifteen days after the note that
first carried it: seven days handed ahead, the day itself, and seven days held.

The seed is replaced at once when a device is withdrawn and at a recovery, and each week
besides. A new seed is sealed to each device that stands, to an opening key that is that
device's own, made for this, which steps and is deleted as a day's secret is; never to a
device's key, since a key that signs opens nothing. It is signed by a device the log admits and
names the latest event that device holds, and a device takes one only once it holds the log that
far and the log admits its signer. Every seed carries the set of devices it was made under. A
withdrawal ends every seed made before it, whoever made it: none is handed out after, and each
is deleted when the spans already handed, and the days they are held, have passed. A device that
joins is given the seed in force by the join, with the data keys. A weekly replacement ends what
a copy of the seed alone opens and seals by once the keys already handed have passed, fifteen
days at most. It does not end what a device opens: a device opens each new seed for as long as
the log admits it. A withdrawal reaches each contact with the next note that contact takes, and
no later than the end of the spans it held, a week. A contact is sent a note about weekly, each
contact on a schedule of its own, and at once after a withdrawal or a recovery.

- *Fixed once released.* Kind 1: that it is two X25519 keys, which is sealed to and which is
  sealed by, the mode, the suite and the info a seal is made with. A contact's build seals and a
  contact's build opens, so a change to any of these is another kind.
- *Changeable with a new version.* Everything in the last two paragraphs, which only a person's
  own devices read: the seed, the step, the day, the days handed ahead and held, how often a
  seed is replaced and how it reaches the person's devices. Sealing to each device, should it be
  wanted, is a kind of receiving key and what is sealed to it, with a new version, and changes
  no note already taken. How long a contact keeps a sending key to open by, and how many. That a
  seal is made by a key of a note its recipient has acknowledged, which is the sender's rule
  alone and which no recipient checks.
- *Chosen here.* That mode of HPKE with that suite. Two keys to an entry, one to seal to and one
  to seal by, where one key could have done both. That the info names the two people, as RFC
  9180 asks of this mode where a seal is bound to more than a key. That a seal is made only by a
  key of a note already acknowledged. That a sending key is kept 168 hours to open by.
- *Why a key for each contact and not one for each device.* A key for each device shows every
  sender how many devices a person has and which of them took a thing. A key that is one
  contact's alone shows a contact nothing of a device, and no two contacts anything in common.
  What it costs is that a person's devices share a seed, which the concessions page says with
  its way back.
- *Read in.* *Hybrid Public Key Encryption* (RFC 9180), sections 4.1, 5.1.3, 6.1, 7.1.4, 9.1.1
  and 9.1.3, as published by the RFC Editor.
- *Not built.* All of it. The reference seals to one key for all of a person's contacts, made
  from the key that stands for the identity.

**Who sent a thing is shown by its seal, to the one it is sent to and to nobody else.** A
recipient knows who sent what it is handed by the seal it arrived in. A seal of kind 1 opens
only where it was made by one who held the secret half of the sending key or of the receiving
key: RFC 9180, section 5.1.3, says of this mode that at most two could have made the secret a
seal is opened by. The sending key is the sender's, listed in a note that a device of the
sender's signed and the sender's log checked. The receiving secret is held by the recipient's
own devices. So a recipient is sure that what opened was sealed by a device of the sender's or
by a device of its own person's, and by nobody else. It is sure of no more: it is not shown
which device of the sender's sealed, and a device does not tell what another device of its own
person sealed from what the sender sealed. One who holds a receiving secret can make a seal that
secret's devices take as the contact's, for as long as the secret is held, fifteen days at most.

The recipient holds nothing by which it can show another who sent a thing. No signature is made
over a message, a channel copy, a share, an acknowledgement or an answer that asks for a seal
again, and the bytes of a seal are bytes the recipient's own devices could have made, from the
receiving secret and the sender's sending key, which is public to them. RFC 9180, section 9.1.1,
says of this mode that the sender is not authenticated toward one who holds the recipient's
secret key, and that this "enables repudiability". This page rests on that statement and on how
the seal is made. It knows of no published proof of the property for this mode, and claims none.
What the page says is this much and no more: nobody is handed a proof of who said what. It does
not say that nobody learns that two people exchanged something, which the rows for a relay and a
mailbox say, or that a recipient cannot say what they were sent.

A thing that is signed, a grant or a note, carries its signature inside the seal with what shows
its signer (RFC 0005), and is taken only where the seal opens as its sender's and the log takes
the signature. So a grant is proof of who made it, to its recipient and to whoever the recipient
shows it, and a note is proof that a device of its person's listed those keys and those relays,
for a contact it does not name.

An acknowledgement and an answer that asks for a seal again are known in the same way and in no
other: each is sealed to the contact it answers, by a sending key of the person who answers, and
is taken where its seal opens as that contact's. Neither is signed, so nobody holds a proof that
a person took what they were sent.

A channel copy is sealed for each member, to that member's receiving key and by the sender's
sending key for that member. Each member is sure, of the copy it was handed, what a recipient of
a message is sure of, and holds nothing by which it can show another member, or anyone, who sent
it. Nothing in this version shows the members of a channel that each was handed the same.

What a person is told: where they pair a contact, that what they say to that contact is known to
the contact as theirs and is proof to nobody else, and that a grant is signed and is proof of
who made it; and of a grant they hold, that it is signed.

- *Fixed once released.* That under kind 1 a message, a channel copy, a share, an
  acknowledgement and an answer carry no signature and are taken by their seal; and that a grant
  and a note carry one inside the seal and are not taken without it. A contact's build takes or
  refuses by these.
- *Changeable with a new version.* A thing its person chose to sign, and how its recipient is
  shown that it is signed: a kind of receiving key, listed beside kind 1, under which what is
  sealed says so. A contact that does not list the kind is sent nothing under it, and what was
  sent under kind 1 is as it was. A kind that rests on another algorithm says how its sender is
  shown, since RFC 9180 gives this mode only where its key encapsulation supports it (sections 4
  and 9.1.3). A way for the members of a channel to see that each was handed the same. What a
  person is told, and where.
- *Chosen here.* That a recipient is told "the sender's devices or your own" and not "the
  sender"; that nothing lets a recipient ask that a message be signed; that a channel copy goes
  as a message does; and that what is handed is not padded to hide whether it holds a signature,
  which the concessions page says with the rest of what a length shows.
- *Read in.* RFC 9180, sections 5.1.3 and 9.1.1, as published by the RFC Editor.
- *Not built.* All of it. The reference signs each message under the key that stands for the
  identity, and its acknowledgement is signed.

**A sender whose seal is not taken is asked to seal again.** A device that takes what arrived at
a contact's door and cannot take it answers that contact, in one form, in two cases: no
receiving secret it holds for that contact, with any sending key it holds of theirs, opens the
seal; or the seal opens and a signature inside, of a grant or a note, was made under a root the
device's copy of the sender's log has seen replaced. The answer is handed as anything is handed,
sealed to the sender, and is not signed: it is known as the contact's by its seal, above. It
names the seal it answers by the envelope's own key and by nothing inside it, and it carries the
note that stands. A device gives it only once it has taken every seed sealed to it that its
store holds and has tried every receiving secret it holds for that contact, and gives it once
for a seal. A device gives at most 8 such answers to one contact in a day, and keeps the
envelope keys it has answered until that day's receiving keys are deleted. An acknowledgement
and an answer are neither acknowledged nor answered. What an acknowledgement or an answer holds
names no person: the id, or the envelope's key, and nothing of who sent or who is answered.

A sender acts on such an answer only where its outbox still holds a message whose last seal bore
that envelope's key, which no acknowledgement has yet answered. It takes the note the answer
carries as it takes any note, and seals the message again, with the same id, to a key in span of
a note it has taken; the answer itself names no key, and the keys are the note's, which the
sender takes or refuses as it does any note. It does so at most three times for one message.
After that the message stays in the outbox, is shown as not taken with the reason, and goes
again when its person says.

- *Fixed once released.* That the answer exists as a kind of thing handed; that it names a seal
  by the envelope's own key and carries a note; that it is sealed as anything handed is and is
  not signed; and that a sender acts on it only for what still waits in its outbox and seals
  only to a key of a note it has taken. And that an acknowledgement and an answer are neither
  acknowledged nor answered, and that what either holds names no person. A contact's build makes
  the answer and a contact's build acts on it.
- *Changeable with a new version.* How many times a sender seals again, how many answers a
  device gives in a day, when a device gives the answer, and what a person is shown.
- *Chosen here.* Three times; eight answers in a day; and that the answer is a thing handed and
  not an answer in the channel.
- *Not built.* The reference asks a sender for nothing again.

**A message has an id inside its seal, and what is filed is sealed again under the data keys,
with a signature only where one was made.** A message's id is 32 bytes from the system's
randomness, made by its sender for that message and kept through every seal of it. It is inside
the seal, in the bytes the seal shows its sender by, and under the signature too where what is
handed is signed, and nowhere outside: no envelope, no open and nothing a relay or a mailbox
holds carries it, so no host joins two seals of one message. It is the sender's: a recipient
knows a message by its sender and its id together. A channel copy has one id, the same toward
every member, each of whom is handed it under a seal of their own. A recipient that has filed a
message under that sender and id files no second, whatever seal it came in, and acknowledges it
again. An acknowledgement names the message by its id, inside its own seal, and is not signed. A
mailbox, and a device before it has opened a seal, know one seal by the envelope's own key and
take no second copy of it, as above.

What a device files of what its person was handed, it files as a record of that person's, sealed
as every record of theirs is, under the data keys (RFC 0002), and the seal it arrived in is not
kept: not the sealed bytes, not the envelope's key and no receiving secret. So no receiving key
is kept to read what was filed, and what opens a person's history is what opens their records.
That is so of a message received, of a grant received, and of the sender's own copy of what they
handed another, each alike.

A filed record holds its form, one byte, which is 1; what it is, one byte, 1 for a thing
received and 2 for the sender's own copy of a thing handed; the other person's identifier; the
id; what was handed, as the bytes that were sealed; and one byte that says whether a signature
follows, 0 or 1, with the signature and what showed its signer, as it arrived, where it is 1. A
filed message, channel copy or share holds 0 there, and nothing in a signature's place: no seal,
no code made under a key, and no key. A filed grant holds 1 and keeps its signature, so it can
be checked again by the log for as long as the record is kept.

A device files nothing it has not checked: a thing received is filed once its seal has opened as
its sender's, and a grant once the log has also taken its signature. What is filed with no
signature is held as every other record of that person's is held, on the word of the device that
filed it. A person's other devices, and a device that recovers, read it from the drive that
keeps their person's contacts, which RFC 0002 leaves open, as they read any record of theirs, and check nothing more of who sent it, since nothing is kept that it
could be checked by. A record once filed is read by its form for as long as it is kept. A reader
leaves a record whose form, whose "what it is" or whose byte for a signature it does not know
unread and unchanged: it does not delete it, rewrite it or read it as another.

- *Fixed once released.* That an id is inside the seal and nowhere outside, is its sender's, and
  is kept through every seal; that an acknowledgement names it; and that what is filed holds no
  transport seal and no receiving secret. Of the filed record: form 1 as written here, which
  every later version still reads, since what a person filed is theirs for as long as they keep
  it; and that a record of a form or a value not known is left unread and unchanged.
- *Changeable with a new version.* A later form of the filed record, under the next number,
  written beside form 1 and never in place of a record already filed; a thing its person chose
  to sign is filed under form 1 with its signature, or under a later form, as the version that
  adds it says. What else a device keeps beside a record, whether it was read and when it
  arrived among it, which is the device's.
- *Chosen here.* An id of 32 bytes; the fields of form 1; that a filed message holds nothing in
  a signature's place; that a filed grant keeps its signature; and that a channel copy has one
  id toward every member, who hold the copy in common already, and not one for each.
- *Not built.* The reference knows a message by the envelope's key, and files a received message
  in the seal it arrived in, with its sender's signature. The schema a filed record is
  registered under (RFC 0004) takes its revision with the change that builds this.

**A host keeps a person's things in two roles, a mailbox and a storage, and a relay is the front
door to both.** There are three roles. A relay carries and wakes, and holds nothing. A mailbox
holds what was sent to a person, sealed and as it came, until a device of theirs collects it. A
storage keeps the person's drives. A mailbox and a storage are two programs, each with its own
key, its own line, its own set of operators and its own tenants, and a line says which of the
two it is, in a byte the golden encodings fix with version 1. Each is addressed and hosted apart
from the other: a person may keep their mailbox with one host and each drive with another, or
run either themselves. A host may run any of the three. The default is all three together, from
the lines `host mint` prints, each of them optional, and a host's one line holds the line of
each program it runs. This page states each rule of a mailbox, of a storage, or of both by name.

A device keeps two places for a person: the one mailbox where what is sent to them waits, and
for each drive the storage that keeps it. The two may be at one host. A person has one mailbox,
and while they move from one to another, two. A device hands the new one a key to ask, its hours
from then on, and each set it had handed the old, unchanged, and signs its person's reach note
again where the new one stands at another relay. The hours already handed, at most a week of
them, are not taken back: the mailbox that is left holds what it takes to stand under those
labels and to answer there until two hours after the last of them. A relay tells every holder of
a label of an open and joins the first that comes, so for those hours either mailbox may answer,
and the one that is left is shown each arrival it answers. The device asks both and takes from
both until the last of those hours has passed, and then leaves the old one. Until then the
mailbox that is left is a mailbox of theirs in every other way too: each device still asks it
and still waits under a label for it, so its host is shown all that any mailbox's host is shown.
What a mailbox accepted and no device took is not delivered by it and is not lost: it stays with
its sender, whose device tries it again, below, and a device of the person's that is on answers
its own label first. Neither role is handed where the other is: a mailbox is handed no storage's
line and nothing of a drive, and a storage is handed no mailbox's line, no label, no key to ask
and no relay of its tenant's. A device learns its person's mailbox as it learns where their
drives are kept: from another of the person's devices when it joins them, and, where it recovers
from a phrase, from what it recovers, in which the mailbox's line is kept sealed with the
person's own things, so a storage that keeps it cannot open it. A storage enrolled after a
device joined, and one whose address has changed, the device learns from a host record, below.
A person who keeps no storage
has no sealed copy anywhere, and so nothing a phrase recovers from (RFC 0005), unless they enrol
a storage for the recovery copy alone (RFC 0002): a new device of theirs learns the mailbox from
another of their devices, and where none is left and no copy is kept the person enrols a mailbox
again. Each of the two admits a device by the identity's log, as RFC 0005 has it, so each holds
what a holder of the log holds: the identity's identifier, each device's key, the counts, the
form and the key each recovery authority shows. The two hold no other value in common. Where a
person puts the two with two hosts, those hosts can tell that they serve one person; that is
conceded, in the row for a host. An identity of its own at each host is decided for the first
release and is designed on no page: it multiplies the keys a device holds and the steps to add,
remove and recover a device, and it is owed by a page of its own. RFC 0005 states the rules such
a log keeps: that the person's devices sign it, each by a key of its own for that host, that no
key stands for it, and that it carries the same counts by the same rule as the identity's. Until
that page is written, this page is written for a host that admits by the one identity. A mailbox
or a storage uses the identity it admits by, and the log under it, to admit a device, to make
the doors this page names and, a storage, to answer a claim (RFC 0005), and for nothing else: it
looks nothing up by either and hands neither to any other party. So an identity made for one
host is admitted there as any is, with no change at the host, and a host enrolled today is not
left behind by it.

- *Why three.* It is the standard shape: a front door that holds connections and passes small
  frames, a mailbox behind it that holds what arrived for a device that was away, and storage
  behind that. Kotton does not reinvent what has a standard model, and differs where ownership
  and leaving require it: each of the three is a party the person chose and can leave, and none
  is this project's.
- *Why two roles behind the door and not one.* What waits for a person and what a person keeps
  are shown to a host differently, and a person who can move one alone holds a way back that one
  program does not give. A mailbox's host is shown arrivals and when a device comes on; a
  storage's host is shown how much is kept and when it moves. Apart, neither is shown the
  other's half.
- *What one host of all three is shown.* What each of the three is shown, set side by side by
  who the tenant is: the sum of the concessions page's rows for a host and for one operator, and
  nothing those rows do not say. Most people will rent all three from one host, so nothing below
  rests on the three being run apart, and the person is told, below.
- *Leaving.* A drive leaves a storage by a move, which needs the first host to serve while it
  runs; the tree left behind is removed by that storage as any removal a tenant asks is, by the
  rule below. The storage itself is left by its person's word, afterwards (RFC 0002). A mailbox
  is left without its help, and not at once. Nothing is needed from it: what it held is still in
  its senders' outboxes, since a delivery leaves an outbox only when a device of the recipient's
  acknowledges it, and a sender's device tries again what was carried and not acknowledged. What
  it costs is time: for the hours already handed, at most a week, the host that is left can
  still answer at the person's doors, is shown what arrives there and whatever else a mailbox's
  host is shown, since each device still asks it, and may hold what arrives, so what is sent
  while every device of the person's is off can wait with its sender until one is on. The person
  is told so at the move, with the hour it ends, and `status` says it until then.
- *Not built.* The two roles. The reference has one program, `kvaultd`, that plays both under
  one key and one line.

**A host record is one device's word for where a storage of its person's is reached, and names
no drive.** A host record is what a person's devices tell each other of one storage: that the
storage under this key is one of their person's, and where it is reached. It holds two things: a
number, eight bytes, most significant first, kept for that storage's key alone and raised with
each record made for that key; and the storage's line, as a line is written, which holds the
storage's key, its own addresses where it gives any and the relay it stands at. It names no
drive, no device and nothing a person named: which drives a storage keeps stays what its listing
says, by each drive's id (RFC 0002), and the one key of a device that a record shows is its
signer's, beside the signature. It carries no hour, so no clock ends one: a record stands until
a later one for the same key. A person has one record for each storage they have, any number,
each under that storage's key, and nothing in a record or in how one is kept says that a storage
is the only one or the first.

A record is signed by one device of the person's, in the form RFC 0005 gives a signature outside
the log: the message is the tag `kotton-host-record-v1` (RFC 0010), a zero byte, the digest of
the latest event of the log that device holds, and the record's bytes, which the golden
encodings fix. A device writes one when it enrols a storage, when it moves a drive to one, and
when its person gives it a line that names, by its key, a storage the device already holds, at
another address.

A device takes a record whose signature it takes by RFC 0005's rule under its own person's log:
so one signed under another log, by a key the log does not admit, or made under a root the
device's copy of the log has seen replaced, a withdrawn device's among them, is not taken. Of
the records it has taken for one key it holds one: the one made under the later set, as a reach
note's set is read, above; of two made under one set the one with the higher number; and where
the numbers are equal, the one whose signed message has the lower SHA-256, as bytes; a record
that does not stand over the one held changes nothing. A record whose line is no line is refused
whole. Taking a record does one of two things. Where the device holds no storage under that key,
it adds the storage, as one that another of its person's devices enrolled: it holds the key and
the line, the storage admits it by the log (RFC 0005), and no code is carried and nothing is
asked of its person. Where it holds a storage under that key, it keeps the record's line in
place of the one it held and dials the storage there. It does nothing else. A record moves no
drive, removes no storage and changes no setting: a storage added by one is reached through the
relay the device stands at until its person sets that device otherwise, above. A record a device
took stays taken. When an event gives the log another signers' root, a device that still stands
writes again, under that root and with its number as it was, each record it holds that it signed
itself or took from a device that still stands, so that a device which first reads one
afterwards can take it. A record whose signer that event withdrew is written again by no device.

A record is kept in three places. It is kept with what is the system's own, sealed under the
person's key, where every device of theirs reads it (RFC 0002). It is kept at every storage the
person has, one enrolled for the recovery copy alone among them: the records a device holds, one
for each storage, sealed together as one set under the person's key and padded as the golden
encodings fix, which the storage keeps beside the log and the recovery copy, hands to a device
it admits by the log, and replaces whole when such a device hands it another. And it is kept in
a host file, below. A device that writes a record hands the set to each storage it reaches, and
a device that finds a storage's set without a record it holds hands that storage the set at its
next pass; it reads a storage's set when it reads that storage's listing, and takes each record
in it by the rule above and not by where it was kept. A storage a drive was moved away from is
not left by the move (RFC 0002) and keeps the set as it keeps the log, so a device that was off
while a drive moved finds at the storage it knew where the storage that now keeps the drive is.
The storage lets go of the set when its person leaves it, by the rule it removes anything by,
below.

A storage that keeps a set holds bytes it cannot open. The set is sealed again for each storage,
so no two storages hold the same bytes for one person. A storage is shown that a set was handed
to it, by which of its tenant's devices and when, and its length, which bounds how many storages
the set names and says no more. It is shown nothing the set holds: no key, no address, no line
of another storage, nothing of a drive, and not what changed. It reads nothing from the set,
looks nothing up by it and hands it to no one but a device it admits by that tenant's log: a
recovery claim is answered with the log and the recovery copy, as RFC 0005 has it, and no set. A
mailbox is handed no set and no record.

- *Why a record and not the storage's word.* Where a storage is reached is said by its line,
  which is its operator's word. That a storage is a person's own is that person's to say, so a
  device of theirs signs it and their log checks it, and no host and no third party is asked.
- *Changeable with a new version.* What a record holds beside the line, by its next tag (RFC
  0010); how a set is sealed and padded; how often a set is handed.
- *Chosen here.* That a record is for one storage, by its key, and names no drive; that it has
  no hour; that it is kept at every storage a person has and not only at one a drive left; and
  that the set is one sealed thing and not a record each.
- *What is left out.* Whether a machine that recovers takes a record made under a root its own
  rotation replaced. By RFC 0005's rule it does not, and it then learns a storage it holds no
  line for from another of its person's devices or from a line its person gives. Left open with
  it, and no rule: whether, after a recovery, which sets the devices anew, a recovered machine
  may show the lines of a set it opened and take one on its person's word. And what becomes of a
  record when its person leaves the storage it names: until that is said, a device may take a
  record for a storage left elsewhere.
- *Not built.* All of it. In the reference a device learns a storage that another enrolled from
  a record of the person's own that is not signed and holds no address, is handed addresses at
  its join alone, and takes a new address for a storage it holds, by its key, only from the
  answer of a host at home, below.

**A host file is a storage's line, and beside it that storage's record, sealed.** A host file is
what a person keeps of where a storage of theirs is reached. It is text, in a file named
`<name>.kotton-host` where the name is the person's to give, and it holds two things: the
storage's line, in the clear, as a line is written; and, where a device of the person's wrote
the file, that storage's host record, sealed under the person's key. How the two are set apart
is the golden encodings'. The line admits to nothing: what answers at it is the storage, under
its own key, which admits a device by the log and answers a recovery claim as RFC 0005 has it. A
machine that holds only words reads the line and makes its claim there. A device of the person's
opens the record and takes it by the rule above, with no code and no digits. A file whose sealed
part does not open, or holds a record for another key than its line's, is read as its line
alone. An invite may be kept in a file of the same ending; it says in its first word that it is
an invite, as an invite does, and holds no record. Whoever holds a host file holds what its line
says, that storage's key and where it is reached, and is shown no person, no drive and no device
by it.

A person keeps a host file apart from their recovery words. The words are written once and no
change of storage changes them (RFC 0003); a host file is written again when a storage's line
changes or a drive moves to another storage. On the home network of a host the words are enough,
below. Away from it, a person who holds only words needs a storage's line as well, and a host
file is where it is kept.

- *Not built.* All of it. The reference's recovery at a terminal takes a line typed or read from
  a path its person names.

**Where a storage rests what it keeps is its host's setting, and no wire names it.** A storage
keeps its tenants' sealed trees on a disk of its host's own or with another party the host rents
from, an object store among them. Which it is, is a setting each host picks and may change, and
this protocol says nothing of which: no request, line or answer differs by it. The storage stays
in front of whatever holds the bytes, and it alone admits a device, answers a recovery claim,
keeps the count and holds the lease. A host says in its invite, and a storage in each listing,
whether it rents its disks: one bit, the host's own word. A person is told so at `drive enrol`
and in `status`, and told that nothing proves it. A device speaks to no such party: it holds no
credential of one and connects to none.

- *Why the storage stays in front.* An object store admits whoever presents an account's key.
  Were a device to hold that key, who reaches a person's data would be decided by an account at
  a provider, and recovered by that provider's means, and not by the identity's log: an
  authority over identity, which this design does not have.
- *What the party a host rents from is shown.* The sealed bytes, how many objects there are and
  of what size, when each is written and read, and the storage's address: no device's address,
  no key of a person's, and nothing of the protocol's that says whose. It is what the row for a
  host concedes of a storage's host, less who, at a party the person did not choose, and that
  party can be asked for what it holds without the host hearing of it. It is conceded, in that
  row.
- *What a person can do.* Choose a host that keeps its own disks; or run a storage themselves,
  over a disk, or over a bucket they rent, which puts the bytes in an account of their own. A
  storage a person stands up keeps its bytes on its own disk unless they say otherwise, so
  running one asks for an account with nobody.
- *Not taken.* A device that speaks to a bucket itself, for the reason above.
- *Not built.* The bit in an invite and in a listing, and the telling. The reference's storage
  rests on a disk or on an S3-shaped store by a setting of its host's.

**A mailbox and a storage write down the least that serving needs.** What the rule above is to
the reference's relay, this is to its mailbox and its storage. Each keeps what this page says it
holds for a tenant, the log it admits by, its landlord's name for the tenant and its operators'
acts, and writes down nothing else of a tenant: no address a device connected from, in any
spelling, and nothing made from one; no line and no row for a connection, a handshake, a refusal
or a request; nothing that says which of a tenant's devices did a thing; and in what it logs, no
tenant's name and no key, label or digest. A storage keeps no time of a tenant's: none in a row,
and where it rests on a disk it sets the time of each file it writes for a tenant to one value,
the same for all; the end of a lease it holds is kept to the hour and goes with the lease, and
so is the end of a wait before a removal, below, which goes when the removal is made or
cancelled. A mailbox keeps, of each thing that waits, the hour it arrived, since the week it may
wait is counted from that, and of a try it must make again after a restart the time of the next,
which goes with its row; no other time of a tenant's. An operator's act is kept with its day. A
count is kept for all tenants together and by the day, and the meter holds what a tenant keeps
now and no earlier value. When a tenant is dropped, everything of theirs goes at once, their
name in the record of acts with it, which keeps that a drop was made and its day; and a row
deleted is overwritten, and stays in no free page and no journal. A mailbox drops a tenant who
has handed it no hour for thirty days, since what it held for them is still with its senders and
no door of theirs is held past the week already handed; a storage drops nobody unasked, since
that would be a loss. Nor is a storage left on one device's word where leaving would be a loss:
a device refuses to leave a storage that holds the only whole copy of one of its person's
drives, and offers the move first. The person may override the refusal by an act that names what
will be destroyed, signed by as many as the count in force in their log asks of an act that
changes the identity (RFC 0005). The storage is the party that holds this. At a tenant's asking
it removes a drive of theirs, or the tenant, only on such an act, which it checks against the
count in force in the log it already holds; the check hands it no key and shows it nothing it
was not shown, and an ask that carries too few signatures is refused by the storage, whatever
device made it. The act is no event of the log. It is a signature under a tag of its own (RFC
0010) by keys the log admits, shown to the one storage it is addressed to and to the person's
own devices, so no other holder of the log is shown that a drive was destroyed, and it adds
nothing to what the first release fixes (`design/fixed.md`). Where the counts stand at two, that
is two of their devices, or one device and the phrase, and one device alone cannot; a device
that signs second is shown, in words, what will be destroyed. Where the counts stand at one, one
device acts for the identity in this as in everything, and may make the act alone, once the
person has been told at that device what will be destroyed; and what it asks takes effect only
after a wait, in which it can be cancelled. The storage holds the wait. On an act one signer
made, where the count in force is one, it removes nothing for 72 hours from the hour it took the
act: the drive stays whole, is read and written as before, and nothing of it goes until the wait
ends, when the storage removes what the act named, and only if the act still meets the log it
then holds: its signer still admitted and the count in force still one. Otherwise the act lapses
as if cancelled, so withdrawing the device that asked ends what it asked, and so does saving the
words. The length is the storage's rule and is in no ask: an act carries no period, no device
and no setting of an operator's shortens it, since a wait the asking device could shorten would
be no wait, and a second act for the same thing does not start it again or end it sooner. It is
72 hours because that is long enough for a person who did not mean it, or whose device was in
another's hands, to come back to a device over a weekend, and short enough that leaving a host
is not held for the week this page uses elsewhere. Any device the log admits cancels, the one
that asked among them, by one signature under a tag of its own, which like the act is no event
of the log and is shown to that storage alone; a cancel takes one signer because it destroys
nothing. A storage that holds a wait says so, with the hour it ends, in the listing each of the
tenant's devices reads there at each coming to stand inside an unlock and at each unlock, so
each device tells its person at its next read, with what will be destroyed, until when, and how
to cancel, and `status` says it until the wait ends or is cancelled. The telling rests on the
storage's listing and not on a note from the device that asked. A device that is off for the
whole wait is not told, and a person with one device is told at the asking and in `status`
alone. Where the counts stand at two there is no wait: the second signer, who is shown in words
what will be destroyed, is the second look that a wait gives one device, and one device alone
starts nothing there. So a person at counts of two who has one device and has lost their words
(RFC 0005) removes nothing from any storage again: no drive is deleted there, no storage is
left, and the tree a move leaves behind stays; they are told so in the warning RFC 0005 gives
before that state can be entered. The wait holds at every removal a tenant asks of a storage at
counts of one, the tree a move leaves behind among them, since a storage cannot tell one from
another; there it costs nothing but the old tree kept for 72 hours more. The rule is of a drive
removed and a tenant dropped, and of nothing less: whether a storage letting go of a drive's
older versions at one device's asking comes under it is left open, to the page that decides what
a drive retains (RFC 0002). What the wait rests on is the storage. It is trusted to keep the
delay and to heed a cancel, and nothing a device does can make it; it is handed no key and no
value by either but the hour the wait ends, and it could at any time remove what it keeps, so
the wait gives it no power it did not have. The wait does not keep out one who holds a device at
counts of one for longer than the person can cancel and ask again: that is what counts of one
give up, and saving the words ends it, for an act already waiting as for any after. What is to
hold this is a conformance run over each program, after it has enrolled two tenants, admitted
and removed a device, carried in both directions, answered a listing at an unlock, kept a
recovery copy and answered a claim, answered an operator's read and set, refused a stranger and
dropped one tenant: its state directory, its database with its journals, the times of its files
and everything it wrote at the most talkative level it ships with, read whole afterwards, hold
no address a device of the run connected from; no 32-byte value the run made in any line, as
hex, as base64 or as a `did:key`; no column that is not on the list the run carries, which holds
the hour a wait ends, and no time finer than that list gives its column; and nothing the dropped
tenant's state held, in any row, page, journal, file or name, while the other tenant's is whole.
The same run made with twice the connections writes the same number of lines. Principle VII
stays labelled, held by review.

What this rule holds, and what it does not. As the relay's, it is a rule for the reference's
programs: it says what a program writes, as that run configured it, and not what the machine it
runs on keeps, nor the party its host rents from, at whose store the times of objects are that
party's. A host that runs other software, turns on a record of its own, or copies its disk,
keeps what it chooses, so no row and no claim of this page rests on this rule, and the
concessions page's last row stands of every host. What a reference program still holds that
composes at that one host: the order in which its tenants were enrolled; at a storage, how many
packs a tenant keeps and that the number rose, though not when; at a mailbox, the hour of each
arrival for as long as it waits; and an operator's acts by day. None of it is common to two
hosts. Not built: the rule, in either program, and the run; the refusal to leave a storage and
its override, which wait on the counts RFC 0005 gives the identity's log, themselves not built.
Not designed: the bytes the act and the cancel cover and their tags, which RFC 0010 gains in the
change that builds them; how a listing carries a wait; and the verbs, since RFC 0003 names none
for destroying a drive at a storage or for cancelling. Not built: the storage's check of the
act, the wait and the cancel.

**A mailbox and a storage are each reached at the relay they stand at, and by no other path.**
Each stands at the relay its operator told it, and its line names that relay by key and
addresses. A mailbox holds a door there for each key to ask that a tenant's device handed it,
below. That door's label for the hour is made as a pair's label is made, from the exchange
between the key to ask and the mailbox's key, under a name of its own which the golden encodings
fix, with the mailbox as the one that stands: so the device and the mailbox can each make it,
and nobody who holds only public keys can. A storage holds a door for each device its tenants'
logs name, under the label made the same way from the exchange between that device's key and the
storage's key. A device opens either door through a relay it stands at where the relay is
another, and runs RFC 0005's handshake inside. The caller's label of its open is made for that
open, from the system's randomness, and used once. A device takes no other path to a mailbox or
to a storage: no direct connection, no hole punch and no TURN relay, and it publishes its
address under no label either derives. So a mailbox and a storage each learn who and never
where, and a relay learns where and never who.

**A mailbox knocks and does not dial.** It opens one door a device stands under, the wake label
below, and the device never comes to that open. It is handed no address of a device and connects
to none, so no circuit joins a mailbox to a device but one the device opened. A storage neither
knocks nor dials: it opens no door at any relay, asks no relay to carry, and is reached only in
a circuit a device opened.

- *The first knock.* A device enrolling a mailbox or a storage by its invite meets it as first
  contact meets, at a door the invite's code derives, at the relay the invite names. A host on
  the device's own network is enrolled there with no relay, below. An invite from a host that
  runs both may hold both, and the device enrols each in turn. A device that a
  mailbox or a storage has not met otherwise, one recovering from a phrase, one admitted by an
  event that program does not hold yet or one that has handed a mailbox no key to ask, opens
  that program's door for the hour: a door for strangers under a label made from the program's
  key, the relay's key and the hour, by HKDF-SHA256 with the program's public key as its input,
  the relay's as its salt, and the ASCII bytes `kotton-mailbox-door` for a mailbox or
  `kotton-storage-door` for a storage, and the hour as eight bytes, as its info, the output the
  seed of the label's key. A mailbox and a storage each have one, under their own keys. Whoever
  holds the line can make the label, and it tells them what the line already says, that this
  mailbox or storage stands at this relay. The relay cannot make it unless it holds the line. A
  relay that carries a knock is handed no label, so one that holds the line is not shown that
  the device it carries for knocks there; it is shown the relay the mailbox or storage stands
  at, which the line names. What answers at the door is that program, under its own key, by RFC
  0005's handshake, which sends one who is not admitted nothing but the ask for its events.
- *Who names the relay.* The operator of a mailbox or a storage names the relay it stands at,
  and the person names the relay their device stands at. A landlord who runs a mailbox or a
  storage and the relay it stands at is shown the address of the person's relay and no device's,
  so whether one party holds both who and where is decided by where the person stands and not by
  the landlord. Most people who rent will stand at the relay their mailbox stands at, so nothing
  below rests on the two being run apart.
- *A mailbox or a storage the person runs themselves* is reached the same way, unless the person
  names it in the setting below or it is a host at home on the device's own network, below.
- *What the relay then sees.* The relay a mailbox or a storage stands at carries every byte to
  and from it: volume and timing for each label for each hour. It can link the hours of either
  by the one endpoint that holds them, and can tell that a node holding many doors at the end of
  many busy circuits is likely one of the two, and by the count of its doors and the size of
  what crosses, likely which. It cannot learn whose. A relay that holds the line knows which
  door is that program's.
- *What it costs.* A reservation is a connection, and names one label. A mailbox holds, for the
  hour and the one before, a reservation for each key to ask and one for each door of each
  tenant's set, below, which is never fewer than 8, and one more for its own door. A storage
  holds one for each device of each tenant and one for its own door. Neither holds a circuit but
  while a device asks or carries. A relay's operator sizes the relay for the mailboxes and
  storages it lets stand. A relay that is down takes the path to every one that stands only
  there.
- *Not built.* The door for a key to ask. The reference's `kvaultd` holds a door for each device
  its tenants' logs name, which is the storage's door here, and its device dials that program's
  address before it tries a relay's circuit.

**A mailbox is handed nothing a relay is shown, and neither is a storage.** That is the rule the
rest of what this page says of each is held to, and it is kept by that name. Nothing a mailbox
or a storage holds, is handed or can make is a label a tenant's device stands under, a caller's
label a tenant's device presents, or a key or a tag a tenant's device presents to a relay, but
for one label, named here and below: the wake label a device stands under so that its mailbox
can knock. Nothing a mailbox or a storage holds for one tenant equals, or is made from, anything
it holds for another, until a message passes between the two through that mailbox. Neither is
handed an address of a device, with the setting below off. Three values are in both views by
what a relay and a mailbox are, and are stated and not removed: the label of a door the mailbox
itself stands under, which whoever opens that door names to the relay that admits the open; the
value a relay makes for a circuit it joins, which it sends the mailbox so that the mailbox can
come; and the wake label of a stand, which the device stands under at its relay and the mailbox
opens there. A storage has the first two and not the third. By the wake label an operator who
runs a person's mailbox and the relay their device stands at sets who the person is beside the
address their device stands from, for as long as it stands; by the other two, each ask and each
carry beside the address it came from. That is conceded, in Consequences. The paragraphs below,
as far as the setting, are what the rule takes, and each is held to one test: it stays where it
removes something a host could hold or join, a person's contacts, how many they are or a lasting
identifier, at small cost; and it is left out where it would only blur a moment that one host of
a mailbox and a relay is shown anyway.

- *Why.* The question is the one asked of any surface: which values and addresses are in both
  views, and whose record do they make? A mailbox and a storage each know whose they are, by the
  log, and a relay is handed an address. Each value in both is a join between the two, at the
  one party most people will rent both from. The values are taken out; what cannot be taken out
  is written down, with its way back, and the person is told.
- *Why the wake label is let in.* It is none of what the rule keeps from a host. It is made from
  no key of the person's, names no contact and says nothing of how many there are, and it is no
  lasting identifier: it is one stand's, at one relay. What it joins, who beside an address, one
  host of a mailbox and a relay holds in any shape that tells a device at once.
- *What is left out.* Knocks made to cover a knock; a moment drawn for each ask; an ask held
  back to a turn of the clock; a first ask delayed after a start; one answer in one time to a
  knock, whether or not a device stood. Each would blur when, at a host that is shown when. Each
  stays possible later as a person's option, and no line of this page rests on one.
- *Not built.* The rule, and each of the paragraphs it takes, below.

**A contact's door has two labels for an hour, and a key made for the second.** For each pair of
people, each direction and each hour, the pair derives three keys where it derived one. The
first is the label the person's own devices stand under: it is made on a device and handed to
nobody. The second is the label made to be handed to the person's mailbox, with what it takes to
stand under it and to answer there, and no device stands under it. The third is the key the
second door admits: it is the initiator's key in RFC 0005's handshake at that door, it is made
for that door and that hour, and it is no label: nobody stands under it and no open names it.
Each of the three is made as the pair's label for the hour is made, from the exchange between
the two people's door keys for each other, under a name of its own, so none is made from another
and whoever is handed one holds nothing toward the other two without the secret half of one of
those two keys. The golden encodings fix the three names.

A door key is a person's key for one contact, and no key stands for a person (RFC 0005). It is
an X25519 key that the person's devices make, for each contact, from a door secret and that
contact, under a name of its own: no two contacts are given one key, it signs nothing, and it is
no device's. Its public half is given to the contact at pairing and in each note. The door
secret is kept with the data keys, in each device's sealed copy, and in the recovery copy a
storage keeps, so a person who recovers stands at the doors their contacts already open, and a
device that joins is given it as it is given the data keys; each needs the person's contacts
for it, and where those are kept RFC 0002 leaves open. It is replaced when a device is
withdrawn: the person's devices make a new secret, and each contact is handed the new door key
by a note. Toward a contact, a person's devices stand under the doors made from the old key and
from the new until that contact has acknowledged that note, and hand their mailbox doors made
from the new key from the first hour not yet handed. It is not replaced on a schedule. A
recovery finds it in the recovery copy, and then replaces it as a withdrawal does.

- *Fixed once released.* The list of door keys in a note, its entry and its kind 1, an X25519
  key; that a pair's doors are made from the highest kind both list; and how a pair's three keys
  for an hour are made from the exchange between two door keys, under the names the golden
  encodings fix. A contact's build makes the doors.
- *Changeable with a new version.* How a person's devices make a door key, where they keep the
  door secret, and when they replace it, which no contact reads; and a kind of door key, added
  as a number.
- *Chosen here.* That a recovery replaces the door secret after standing at the old doors; that
  the old doors are stood under until the contact has acknowledged the note, with no end by the
  clock; and that it is not replaced on a schedule.
- *Not built.* The reference makes a pair's keys for the hour from the two keys that stand for
  the two identities.

A sender opens the first label, and where the answer is that nobody holds that door, the second:
on each path, for the hour and then for the one before. What answers the first is a device of
the recipient's, and the delivery is acknowledged. What answers the second is their mailbox,
under the key the device gave it for that door, and the delivery is carried and not yet
acknowledged. The caller's label of a sender's open is one the sender's own devices stand under
for that pair, or one made for that open, and never a label that was handed to a mailbox. A
sender is not told, and cannot tell from the note, the label or the handshake, which machine
stands under the second label: a sender addresses a relay and a label, and never a mailbox.

- *Why.* A mailbox that held the label its tenant's device stands under would hold a value a
  relay is shown, and a door that admitted the contact's own label would put in one tenant's row
  a value of another's. Two labels and a key for the second door leave a mailbox holding only
  what was made for it, so nothing it holds says who a tenant's contacts are, to it or to a
  relay. The device's label is opened first because a device that answers acknowledges, and a
  mailbox that answers does not. A sender already reads *delivered* apart from *sent*, so the
  order tells a contact nothing they are not already told.
- *What it leaves.* A relay that admits a sender's two opens, one after the other, reads both
  labels and can set them side by side, for that pair and that hour.
- *What it costs.* One more open, on each path, on a delivery to a person whose every device
  sleeps. A person does not see it.

**A mailbox is handed its tenant's doors as a set for each hour.** For each hour a device hands
its person's mailbox one set. The set holds, for each person the tenant takes deliveries from, a
contact or a member of a channel they share, the second label of that pair's door for that hour,
with what it takes to stand under it and to answer there, and the key that door admits. It holds
one more door, the person's own: a label and the key it admits, made from the person's door
secret under names of their own which the golden encodings fix, at which a device of theirs
leaves a sealed note for the others. No device stands under it, and a mailbox cannot tell it
from a contact's. A set is filled to a step of a fixed ladder, 8, 16, 32 and so on, each twice
the one before: the smallest step that holds every such door and leaves at least 4 places spare.
The device keeps the step as a plain number, raises it only for hours it has not yet handed, and
never lowers it by itself. A spare place holds a door made from the system's randomness, a label
and a key to admit as any door has; a mailbox cannot tell it from a contact's. A set is written
in ascending order of its labels' bytes, so its order says nothing, and no set names another
hour's. A device hands a week of hours ahead, and then a day's hours at a time, at a carry,
below, when fewer than six days are handed. A set once handed is not handed again changed. A
mailbox keeps a set until two hours after its hour. What arrives at a door it keeps sealed and
as it came, under that door's label, until a device of the tenant's takes it.

A contact made after hours were handed is given a spare place of each of them. At pairing,
inside the pair's own channel, the device gives the new contact, for each hour already handed,
the label of one spare place and the key that place admits, and says which hour is the last so
given. For those hours the contact opens that place where it would open the second label, and
from the first hour handed afterwards it opens the pair's own. The mailbox is handed nothing and
shown nothing new: the place was a door of the set already. A place given is given to one
contact. Where an hour has no spare place left, the new contact has no held door for that hour,
and both people are told, below.

So what a mailbox holds of a tenant's contacts is a count that is the ladder's and sets that
share nothing. It cannot follow one contact from one hour to the next, and how many doors it
holds is not how many people its tenant knows. What it is handed is at which door of which hour
something arrived, when and how much; that a step was raised, once for each raise; and when a
device last handed it hours. A storage is handed none of it.

- *Why each part.* A set in one order with nothing kept between hours gives a host no mark that
  follows one contact across hours and days. The ladder keeps from it how many people a person
  knows. A set that is never changed keeps from it when a person came to know someone, and which
  door is theirs in every hour already handed. None of the three is a matter of when. They keep
  these from a mailbox's host always. From a host that also runs the relay a device stands at
  they keep the mark and the door always, and the number only once a device's own doors keep one
  shape: until then that relay is shown a count of doors that follows a person's contacts, as
  its row on the concessions page says. A week ahead is not for hiding: it is what holds a
  person's doors while every device of theirs is off for days.
- *What it costs.* A mailbox holds at least 8 doors for each tenant for each hour, and so at
  least 16 reservations for each at its relay, where its tenant may know fewer people than that.
  It is the cost of holding a door for each contact while a device is off, and no part of how a
  device is told. At pairing a contact is handed a label and a key for each hour already handed,
  about a week of them. A person who makes more than 4 contacts inside one week, and a member of
  a channel who was never paired with, has no held door until the first hour handed afterwards:
  what they send while every device of the other's is off waits with them, and reads as waiting.
- *Not built.* The set and the spare place. The reference's device hands one label and the key
  it admits for each contact and hour.

**A device that is on is told at its relay, at once, that something waits.** A device that is on
keeps its connections to one place, the relay it stands at, and none toward a mailbox or a
storage. For each person of the device who keeps a mailbox, it stands at its relay under one
wake label, from its daemon's start, whoever is unlocked. A wake label is made for one stand.
Each time a device comes to stand, at its daemon's start, when the machine wakes, when its
network returns or its address changes, and whenever its stand had to be made again, it draws a
value of 32 bytes from the system's randomness. The label is made as the door for a key to ask
is made, from the exchange between that person's key to ask, below, and the mailbox's key, with
that value and the key of the relay it is stood under at, under a name of its own which the
golden encodings fix, with the device as the one that stands. So the device, and its mailbox
once it is handed the value, can each make the label, and nobody else can. It is used for that
stand and for no other, and it has no hour: a device holds one at a relay, not two. A relay is
shown one stand under one label, and nothing in a later stand, from the same address or from
another, is made from an earlier one's. What a relay can still tell of two stands is what their
addresses and their moments tell. While a person is unlocked the doors their contacts reach them
at keep their labels for an hour, and by those a relay can tell one device at two addresses
inside that hour; that is the matter of *a device's reservations keep one shape*, which is not
in this page yet, and the wake label adds nothing to it.

When something comes to wait for a tenant where nothing waited, their mailbox knocks: for each
key to ask it holds for that tenant it makes, at each relay it knocks at, one open at the wake
label made from the value that key last handed it for that relay, and knocks at no other. The
open carries nothing of what waits: no content, no count and no name of a door. Its caller's
label is made for that open, from the system's randomness, and used once, as a device's is, so a
relay is shown nothing of a knock that recurs but the label knocked at. A stand under a wake
label names one place, so a relay tells its holder of one knock at a time and answers another
full until that one has ended. The relay does what it does for any open it admits, and sends the
holder one sealed frame. The device does not come, and the open ends, answered that nobody holds
that door, when the relay's wait for a holder runs out. That frame is the wake. A device whose
person is unlocked then makes a carry, below, and takes what waits. A device whose person is not
cannot check a wake by itself, so it asks, as it does at coming to stand, below, and shows that
something waits, and nothing more, only where the mailbox's answer says so; a wake the ask does
not bear out shows the person nothing. A mailbox knocks once when something comes to wait and
not again for a further arrival while something still waits, so what a device is told before an
unlock is that something waits and never how much. That something no longer waits is never said:
a device goes on showing that something waits, after another of the person's devices took it,
until its own carry or its next ask.

Something is what arrived at a door the mailbox holds for the tenant, or, when that is built, a
request another person left there for the tenant: one knock for all of it. A change one of the
person's devices made to a drive is among it, and comes the same way: the device that made the
change, once its carry to the storage is done, leaves a note at the person's own door for the
hour, in the set, at the relay their mailbox stands at. The note is sealed to the person's own
devices and names the drive. The mailbox holds it as it holds anything and knocks for each of
the tenant's devices, the one that left it among them, since it cannot tell which that was or
that the arrival is a note. The device tries the note again, as a delivery is tried, until the
mailbox has it. A note is taken by the first device that carries, which may be the one that left
it, so a note is a prompt and not the record. The record is the storage's listing, and every
device reads it, at each storage its person has enrolled, whenever it comes to stand
inside an unlock and at each unlock. So a note that is missed is a delay and never a lost
change. A storage tells nobody anything they did not ask: it begins no connection, sends no
frame that is not an answer, and answers the device that asked and nobody else. One answer it
may give late, to a device that holds a channel open to it for that, below. A person who keeps
storage and no mailbox, and whose device holds no such channel, is told of a change by nothing,
and finds it by that reading. No
note is sent for a drive of one device's own (RFC 0002). A device-only folder (RFC 0002), a
drive several of a person's devices keep and no storage does, is told of as a drive a storage
keeps is: the note
names the drive by its id, and a device that is woken passes with another of the person's
devices where it would read a listing. Where one host runs the mailbox and the storage, it is
shown an arrival close after its tenant's bytes moved, and so which arrivals are notes; it is
shown when the bytes moved already.

A device asks once each time it comes to stand, and in the ask it hands its mailbox the value of
that stand. It stands first and asks second, so nothing falls between. To ask, it opens the door
the mailbox holds for that person's key to ask, through its relay, and runs RFC 0005's handshake
under that key, with the value in its payload: one for each relay it stands at, in the order of
the relays it last handed at a carry, the mailbox's own relay first where it stands there, and
at most 8. The mailbox keeps, for each key to ask and each relay, the value of the latest ask
and no earlier one, and knocks only at a relay its tenant handed it at a carry or at its own.
Its first frame says that the key is admitted, names no event, says whether something waits for
that tenant, and says whether the values it held until this ask were the ones now handed; then
the channel closes. The device makes no request in it.

A device asks again, with the same values, on two more occasions: every 3600 seconds for as
long as it stands, to confirm its label; and once on a wake, where its person is not unlocked,
above. It makes no ask at an unlock: it goes by what its last ask or wake said. So a device and
its mailbox that have fallen out of step, the mailbox having lost a value, an ask not having
arrived, or the value held not being this stand's, are in step again at the next confirmation,
and the longest a device that stands can go untold of something that waits is 3600 seconds,
whether or not anyone unlocks in that time. What arrived while a device was off, asleep or
without a network is told at its next coming to stand, and what is sent meanwhile waits sealed
at the mailbox. Where a frame says the values held were not the ones handed and the device had
not come to stand since its last ask, the device counts it, and `status` says so.

Where the mailbox stands at a relay the device does not stand at, the knock is carried, as any
open is. At a carry the device hands its mailbox what a reach note hands a contact for each
relay it stands at that is not the mailbox's: the relay's line, which holds the key a label is
made with, and the key that opens there. The mailbox knocks at the relay it stands at, and asks
that relay to carry the same open to each relay so handed. This is the one thing a mailbox asks
a relay to carry. Where a rule forbids it, the device's relay admitting no such open or the
mailbox's relay carrying for nobody, the device asks on the clock, and `status` says so.

The stand, the knock and the ask are the same whoever is unlocked and whether or not anyone is:
one label for a stand, one key, the same frames. This is the one wake signal Kotton has: the
one thing that reaches a device that did not ask. A
device whose person is not unlocked is woken by it, a person who keeps something for another is
told by it that they are asked, and there is no second. A storage's late answer, below, is not
one: it answers a request an unlocked device made, on a connection that device opened, passes
through no relay and reaches no device that did not ask. It rests on no platform's push service
and on no party this page does not already have. At once means within the transport's delay, for
as long as the stand holds. Noticing that it no longer holds is the device's: its leg to its
relay is a stream whose transport shows, with no frame of this protocol's, that it still stands,
and a device whose leg has not been shown to stand within the wait for an idle leg, or whose
reservation the relay ended, closes it, stands again and asks. The wait for an idle leg is a
named value beside the golden encodings with the other waits; it is not fixed yet, and the
reference's issue under this page fixes it, with how soon a device stands again, before the
stand is built.

Where a stand cannot be kept, a device asks on the clock. A device whose platform ends a
connection it does not use, or whose relay answers full to the stand, and a device whose person
set it so, stands under no wake label and makes the same ask, with no value in it, every 300
seconds. The setting is the person's, for each device: `device ask on`, or `device ask on
<mailbox>` for one mailbox where a person has two, and `device ask off`. It is off until they
set it. `status` says which a device does: told as things arrive, or asking every five minutes.

- *Why this shape.* It is the standard one: a client keeps a connection to a front door and to
  nothing behind it; a mailbox behind it holds what arrived; and the mailbox does not hold a
  connection to the client: it hands the front door a handle the client registered, and the
  front door sends a small wake. Here it differs in four places. The mailbox is at a host the
  person chose and can leave, and the front door is a relay they chose and can leave, neither a
  service of a platform's nor of this project's. The handle is made by the device for each stand
  and handed to its mailbox and to nobody else. The key under it does a single thing, so a
  locked device and an unlocked one look alike. And what crosses before an unlock is one bit.
- *Why the mailbox and not the relay holds what waits.* A relay that held mail would hold whose
  mail beside the address that collects it, by itself and at every relay, and a person could no
  longer leave a relay by adding another: principle X says a relay that carries is not a buffer.
- *What it asks of a relay.* Nothing new. A holder stands under a label it can sign for; an
  admitted open is told to the holder; an open nobody comes to ends. That is what a relay does
  for a contact's door.
- *What it shows.* A mailbox's host is shown each ask of each device of its tenant's: when it
  came on, woke, found its network again or changed its address; and once an hour for as long
  as it stands, and so, within the hour, when it stopped. An unlock makes no ask, so no ask says
  whether anyone is unlocked. When it knocks it is shown whether
  a device stood then, by the answer to the knock and, of a device nobody has unlocked, by the
  ask that follows. It is shown when something arrives, which it held already, and, where
  something waits, the moment the person unlocks, by the carry. A storage's host is shown none
  of these; what a channel a device holds open to it shows is said with that channel, below. A
  relay the device stands at, and the network the device is on, are shown one more
  reservation for each of the device's people who keeps a mailbox; the relay is shown an open at
  it when something comes to wait, from its own side or from the relay the mailbox stands at.
  Where the mailbox's host and the relay's are two, the two hold one value in common for the
  life of a stand, the wake label, and the mailbox's host is handed which relay its tenant
  stands at: that is the stated cost of being told at once across two hosts, and a device set to
  ask on the clock does not pay it. Each is conceded, in Consequences, and said in the row for a
  host.
- *Who can wake.* Whoever can make the label, which is the device and whoever holds the key to
  ask with the value handed, and the relay, which sends the frame. Only the mailbox's answer, to
  an ask or in a carry, makes a device show anything, so a wake that nothing bears out costs an
  ask and shows nothing. A device counts them, and `status` says so after a number the reference
  fixes.
- *What it costs.* For a device, one idle reservation for each person who keeps a mailbox, an
  ask at each coming to stand and one an hour. For a mailbox's host, more than a label that kept
  an hour would show it: an ask an hour from each device that stands. The confirmation is what
  bounds a device's wait where the two are out of step, and it is what a label for each stand
  costs. For a relay, those reservations and a short open at each knock; where the mailbox
  stands at another relay, one open carried outward for each, within the number its operator
  set, and no circuit held. For a mailbox, a value kept for each key to ask and relay; one that
  restarts without them knocks for nobody until each device next asks, within the hour.
- *Not built.* The wake label, the knock, the ask and the setting. The reference's device
  connects to `kvaultd` on a timer of its own and only inside an unlock.

**A device keeps, for each person, a key that asks their mailbox whether something waits, and
makes the label it is woken at.** The key to ask is an Ed25519 key, a key by RFC 0006, made on
the device from the system's randomness: one for each person of the device and each mailbox that
person has. It is used with that mailbox and with no other mailbox, no storage and no other
person. It is made from no key of the person's, and two things are made from it and nothing
else: the label of the door its mailbox holds for it, and, with a value drawn for each stand,
the wake label the device stands under, which a relay is shown. The device hands the public half
to that mailbox inside a channel RFC 0005's handshake made under the person's device key, so a
mailbox holds a key to ask only from a device its tenant's log admits. A mailbox drops it when
the log withdraws that device, when that device hands another in its place, and when the tenant
is dropped. The device keeps the private half in its own store, where it reads with no unlock,
and in no store of a platform's. What reads there with no unlock, of where a person's things
are, is a copy of their mailbox's line and of their relays; the line of each storage is kept
where it reads only inside that person's unlock. That copy serves the stand and the ask and
nothing else. A carry is made to the mailbox, and at the relays, named in what reads only inside
the person's unlock; where the copy differs from it, the device carries by what the unlock
reads, writes the copy again from it, and tells the person.

Under it a device runs RFC 0005's handshake at the door its mailbox holds for that key, naming
no identity, and the mailbox, which knows the key, admits it to one channel, on which the device
makes no request and is told, in the frame that admits, whether something waits for that tenant
and whether the values it handed are the ones the mailbox held. That frame is of one length and
says nothing of what waits, how much, at which door or since when. Any request made under that
key a mailbox answers not known, as RFC 0005 has it, and it sends such a channel nothing else:
no event of a log, nothing it holds and nothing of a drive. Nothing else comes to a device
before an unlock.

Two people who share a device share no key to ask. Each has their own, for their own mailbox,
and where one mailbox keeps for both it holds two keys and two doors and knocks at two labels,
so two people on one machine share no key and no label a mailbox or a relay sees, as RFC 0005
has it of the device key.

- *Why a key that reads with no unlock.* A stand that is the same whoever is unlocked has to be
  made with something that reads when nobody is. A person's device key reads only inside their
  unlock. So the key is one that does a single thing with a single party.
- *Why one key and not two.* A second key for the wake label would be a second thing kept where
  it reads with no unlock, and whoever read one would read the other.
- *What a copy does.* Whoever reads the device's store holds the key, and with it the line of
  that person's mailbox. A holder is told when something comes to wait for that person, by
  asking or by standing under a label of its own making. They can take nothing, open nothing of
  the person's and sign nothing as them, and the store does not say where the person's drives
  are kept. The key ends when the person leaves the device or the mailbox, and when the device
  is wiped. That is conceded, in Consequences, in a row of its own.
- *Not built.* The key, the door a mailbox holds for it, the one channel it is admitted to and
  the label made from it.

**A person's keys are used toward a mailbox only when something is carried, and toward a storage
when something is carried or a listing is read.** A carry is a circuit in which RFC 0005's
handshake is made under the person's device key: to a mailbox, at the door it holds for that
device's key to ask; to a storage, at the door it holds for that device. A device makes one only
inside that person's unlock and only when there is something to carry. To the mailbox: a wake or
an ask said that something waits, or had said so when the unlock opened; hours are due, above;
or a relay the device stands at changed. It takes what waited and hands the hours and the
relays. To a storage: the person changed a drive kept there; a note from another of their
devices says a drive changed there; or the device came to stand inside the unlock or the unlock
opened, when it reads the listing, above. It moves the drive and reads the listing. Each is made
at once. No carry is made otherwise, but the one channel a device holds open to a storage to
be told of a change, below. So what a mailbox is shown under a person's keys is the
moment its tenant takes what waited, and nothing of an unlock in which nothing waited. A
storage is shown when its tenant's bytes move, which a host that keeps bytes
is shown already, and it is shown each unlock, by the listing read then: that is what it costs
for a missed note to be a delay and no more. A storage a device holds a channel open to is
shown more, below. Three things a person begins are outside this:
enrolling a mailbox or a storage by its invite, the first knock and a recovery.

- *Why.* A device that connected under a person's keys whenever that person unlocked would show
  the party that knows who they are each time they sat down. Toward a mailbox a carry shows it
  only when something of theirs moved. Toward a storage the listing is read at each unlock all
  the same, because a storage wakes nobody and a note can be missed; a storage's host is shown
  that and is not shown which relay a person stands at, and holds nothing by which to wake a
  device.
- *What two roles change.* A carry that takes what waited and then moves a drive touches two
  programs close together. Where two hosts run them, each holds the identity already, by the
  log, and the nearness adds nothing either did not hold.

**A device holds one channel open to a storage it connects to itself, and the storage answers
one request on it late.** A storage begins no connection and sends no frame that was not asked
for, as RFC 0005 has it of every channel; this changes neither. It adds one request whose answer
may wait. Where a device reaches a storage by a connection it opens itself, a host at home or a
storage it is set to dial directly, below, it holds one channel to that storage for as long as
its person is unlocked: a carry's channel, under that person's device key, at the door the
storage holds for that device, opened when the unlock opens and closed when it ends. On it the
device makes one request, to be told, which carries nothing but its kind, and makes no other
while that one waits. The storage answers when something it keeps for that person changes after
the request arrived: a carry changed a drive there, or its listing changed. The answer says one
of two things, changed or not changed, and nothing else: no drive, no object and no count. On
changed the device makes the request again and then passes with that storage as it does on a
note, in that order, so nothing falls between. A device answered changed whose pass finds
nothing changed waits before it asks again as it does when a channel closes. A request is not
answered by a change its own device carried. So changed tells a device that another of its
person's devices carried, which that person's devices may know.

Nothing of this goes through a relay. A device makes the request on no circuit, a storage
answers not known one that came by a circuit, and the note and the wake above stay the way a
device that reaches its storage through a relay is told. A device whose person is not unlocked
holds no such
channel. Whether one ever may is not decided here, and no line of this page rests on its
absence.

A storage holds one waiting request on a channel and closes on a second. It answers a waiting
request not changed when 240 seconds have passed, and the device asks again. The transport's
keep-alive, 20 seconds in the reference, already shows each end that the path is gone, and the
240 seconds are not for that: they are long beside the keep-alive so that the request is no
poll, and they end so that a storage reads the device's standing again at each round and a
device finds a storage that lost its request. A device not answered within 300 seconds closes
the channel. A storage answers a waiting
request only while the log it holds admits that device, and closes the channel when the log
withdraws the device or the tenant is dropped. It holds as many waiting requests as its operator
set, for one tenant and in all, and may close a channel that holds one at any time. A device
whose channel closes, or will not open, tries again after 1 second, doubling to 300, and loses
nothing but speed: every reading above is made as it was, so a telling missed is a delay and
never a lost change. A storage that does not know the request answers not known (RFC 0005), and
the device makes it of that storage no more until its person next unlocks. A device that does
not know it never asks. It is a request added as VERSIONING.md has one added, and no version of
the handshake or of any record moves.

The setting is the person's, for each device: `device hold off`, or `device hold off <storage>`
for one storage, and `device hold on`. It is on until they set it off, wherever the device
already connects to that storage itself, and `status` says which storages a device holds a
channel to. A device that holds none, and a storage that answers every such request not known,
conform.

- *Why.* A person who keeps a host at home and no mailbox was told of a change by nothing until
  its device next read the listing, and a note needs a mailbox and a relay. With the channel a
  change made on one
  unlocked device shows on another in seconds, with no party added.
- *Why it is not a second wake.* The storage still dials nothing, knocks nowhere and holds
  nothing by which to reach a device. What it holds is a question, on a connection the asker
  opened and can close, and it holds it for 240 seconds.
- *What it shows.* A storage a device holds a channel to is shown that the device is connected
  and its person unlocked from the second the unlock opens to the second it ends, the lock
  itself among them, and the address the device connects from for all of that time. Without the
  channel it is shown that an unlock opened, by the listing read then, never when it ended, and
  an address at each carry. At a host the person keeps, the record is their own: they hold it,
  and nobody else can be asked for it. At a host someone else keeps it is that keeper's, held
  under who the tenant is, and it composes: kept, it is when a person sat at each device, for
  how long and from where. Three things bound it. The host is one the person chose, can leave,
  and that this device connected to itself already. It is shown no content, no name and nothing of
  a change that it did not hold already. And the person can set the device to hold no channel
  and lose only speed. The network the device is on, and the host's, are shown one connection
  held for as long as the unlock lasts. It is conceded, in Consequences.
- *Not built.* All of it. The reference's device holds no channel: inside an unlock it passes
  with `kvaultd` every 300 seconds and hands and takes every 60, so its host hears from an
  unlocked device about once a minute, and dials `kvaultd` directly with no setting. Its
  `kvaultd` answers a request it does not know with an error of its own and not yet with not
  known.

**Two people who share a device, and one host of both their mailboxes.** Each person's stand is
its own, under its own label, made from its own key, and each asks at its own door; no value is
common to the two. Both ask each time the device comes to stand, so a host that keeps a mailbox
for each can tell, after the device has come on a few times, that they share a machine, and
needs no relay for it: it is so where the device stands at a relay someone else runs. Nothing a
device does removes it. Where that host also runs the relay the device stands at, the two stands
are at one address as well. A host that keeps only storage for the two is shown nothing by which
to tell, unless their devices connect to it themselves, when it is shown one address under both.
It is conceded, in Consequences, in a row of its own. The way back is the two people's
own: a mailbox each at a different host.

**A mailbox and a storage are infrastructure and not devices, and neither delivers anything for
a sender.** A mailbox and a storage each connect to the relay they stand at and hold their doors
there. A storage asks no relay to carry. A mailbox asks its relay to carry one thing, its knock,
to a relay its tenant handed it, above; that names nobody but the tenant. Neither is handed a
recipient's relays: each knows whose it is, by the identity's log, and a list of the relays its
tenant's messages go to would set who beside whom at one landlord. Neither is handed what its
tenant has not yet sent, and neither opens a door for them. An unsent message waits on the
person's own devices and goes out when one of them is next awake, at whichever relay the
recipient stands. To deliver for a tenant a mailbox would have to be handed labels of the pair
that a relay is shown, which the rule above refuses, and could try them only at the relay it
stands at. Receiving is not changed: what arrives for a person whose every device sleeps is held
at their mailbox's doors, as above. A person reads a message that no device of theirs has yet
handed on as waiting, and never as sent, and `status` says that it waits on their own devices.

- *What it costs.* A message from a person whose every device sleeps waits until one wakes,
  where a mailbox would have tried it. Principle X is kept as it is written: offline delivery is
  the node's, a relay that carries is not a buffer, and what a mailbox holds for its tenant is
  what was sent to them.
- *Not built.* The reference's `kvaultd` is handed a sleeping sender's outbox and tries it at
  the relay it stands at.

**Dialling directly is the person's setting, for each device, and it is off until they say so.**
`device direct on` lets this device open a door at a relay it does not stand at by connecting to
that relay itself, with the same open; `device direct on <mailbox|storage>` lets it connect to
that one mailbox or storage at its own address and to nothing else; `device direct off` ends
either. With it on, the device connects itself to every relay it does not stand at and asks its
own to carry nothing. The person is told what it shows before it is set: each relay this device
reaches, or that mailbox or storage, sees the address the device connects from. `status` says it
at every showing while it is on. A device that stands at no relay reaches nobody beyond its
network without it, and says so, naming `host relay add` and the setting, when a person asks it
to. With it on and no relay, a device sends, and is reached only on a local network.

A relay's circuit and a connection a device opens itself are two methods, and a method is not a
property of what is connected to: a relay, a mailbox, a storage and a person's own device may
each be reached by either, where the method reaches them. What differs from one destination to
another is the policy, and the policy is this page's until the person sets another: through a
relay the device stands at. A device set to dial its mailbox directly makes its asks and its
carries that way and waits at its relay all the same, as above; that mailbox is shown the
device's address at each ask and each carry and not between. A storage it holds a channel open
to, above, is shown the address for as long as the channel is held.

**A host a person keeps at home needs no relay, and being on its network admits nothing.** A
mailbox or a storage on a machine of the person's own is reached, by a device on the network
that machine is on, at the address the device holds for it and by a connection the device opens
itself. That is inside a device's own network, which the first sentence of this Decision leaves
alone, and no relay is in it: such a host need stand at none, its person need add none, and a
device enrols it with no relay to meet at, by the code, the six digits and its person's yes on
that network or, where the host is one the device started on its own machine, as RFC 0005 has
it. Neither a device nor a host asks a router to open or to change anything: no port is mapped,
by UPnP, NAT-PMP, PCP or any other means, and nothing is asked to pass a connection inward. A
device may ask the network for its router's hardware address, as any machine on it does. Reach
from beyond that network is a separate choice of the person's, and it is a relay they add, as
above.

A host on a person's own machine is there by that person's act. A device makes one when its
person asks for it, at `host here` (RFC 0003), and never because the device started; asked
again, it makes no second. The host is made for an operator's key that the device mints and
keeps, and it is handed the public half of that key and nothing else of it.

A network is home because its person said so, once. A device cannot prove what network it is on,
so nothing else makes one home. When a host is set up, the device that sets it up asks its
person whether the network it is on is their home network, and on their yes keeps a mark of it:
what that network shows a machine on it, which in the reference is a hash of the hardware
address of its router. The mark is kept on that device, is sent nowhere and handed to nobody,
the host included, and is changed only by that person's saying so again. "The same network"
means this and no more: the device reads now the mark it kept then. A network that shows the
same mark is taken for the one named, so the mark decides when a host is up and never who is
admitted. While the device reads that mark, the host is up: it listens at the one address its
machine holds on that network, never at every address of the machine, and answers a connection
only from an address on that link. While the device reads another mark or none, the host is
down and not merely quiet: no program of it runs and nothing of it listens, and its person is
asked nothing about that network. A person who answered no has a host all the same, and it stays
down until they say which network is home, at `host home` (RFC 0003). A network whose mark
cannot be read is not home, and a device that can read no mark of its network keeps no host up.
A home network's address is a private one: where the address the device holds on the network is
neither private nor link-local, the device cannot tell that the network is home, and keeps no
host up.

Being on that network admits to nothing. What answers there is the host, under its own key, by
RFC 0005's handshake: it admits a device by the identity's log and an operator by its key, as
it does anywhere, and sends one who is not admitted nothing but the ask for its events.

- *Why.* A relay is for a party that must not be shown where a device is, and for a path a
  network will not carry inward. At home the host is the person's own and the network carries
  the path. What a router lets in stays its person's to say.
- *Not built.* The reference makes and keeps a host by these rules on Windows and on Linux. It does
  not yet enrol a host with no relay to meet at, by a carried code or as RFC 0005 has it for one a
  device started on its own machine; nor keep a host on a Mac, or keep a host up while Kotton is
  closed.

**A device asks the network it is on where its host is, and a host answers only an ask made for
a key it admits.** Two askers have a host at home and no address for it that answers: a device
whose host no longer answers at the address the device holds, and a machine that holds a
person's recovery words and nothing else of theirs. Each may ask the network it is on, for less
than a minute at each ask and no oftener than is said below, and a host that is up there, above,
answers it. No host announces
itself, on any network: a host puts up no beacon, asks the network for nothing, and sends
nothing to anyone but the maker of an ask it recognises.

An ask is one beacon: a service announced on the link by multicast DNS, `_kotton-door._udp`,
which carries a name of 16 bytes written as 32 hexadecimal digits, the address the asker holds
on that network, and a port at which the asker listens for answers to this ask and for nothing
else. The host name the announcement must carry is the beacon's name again, and it carries
nothing more. That is the form a door on a local network is announced in, which this page does
not yet state. A beacon is announced on the one interface that holds the address it carries, as
a device's own door is, and on no other. The first 8 bytes of the name are random and drawn for
this ask. The last 8 are
its knock: the first 8 of the 24 bytes HKDF-SHA256 yields with those 8 random bytes as its salt.
The info is a label and then the hour, which is the count of whole hours since the start of 1970
in UTC by the maker's clock, as 8 bytes, most significant first. The info ends with the address
and port the beacon carries, as carried: the address's own bytes, which are 4, or 16 for an
address of that length, either being one the home rules above allow where it is private or
link-local, and then the port's 2 bytes, most significant first. A device that seeks a host
whose key it holds makes them from the exchange between the Montgomery forms of its own key and
of that host's, under the ASCII bytes `kotton-find-device` as the label, and makes no ask where
the exchange yields all zeros. Only that device and that host can make them. A machine that
holds only words makes them from the 32 bytes of the key its phrase's authority shows at its
first rung (RFC 0005), under the ASCII bytes `kotton-find-authority`. That key is in the
identity's log, so
whoever holds the log can make them too, which is said below. The other 16 bytes front the
answer.

A device asks only on the network where it last reached that host, by a mark of it kept as the
home mark is and sent nowhere, or when its person asks. It makes one ask for each host it seeks
in each unlock of its person, when a dial finds that host not answering, and the one is spent
only where an ask was made. It makes one more where it has since missed that host on another
network and is again on the network where it last reached it. No clock makes it ask again.
A machine that holds words keeps no such mark and cannot tell whether the network it is on is
its person's home, so it never asks by itself: it makes the ask only on its person's own act,
saying that this network is their home, and otherwise makes no ask and dials the line its person
gives. An asker makes an ask only where the address it holds on the network is private or
link-local. The beacon stays up no longer than 30 seconds and comes down sooner once an answer
has served. Nothing of the words is in the ask but the knock made from the key they show. The
words, and the keys made from them to make the knock and to answer under, stay in the process
that took the words, and those keys are dropped when the beacon comes down; the claim that
follows is made from the words as any recovery's is.

A host answers on its home network and nowhere else, since it is up nowhere else. While it is up
it hears what is announced on that link and sends no query for it. It takes exactly one beacon
from a packet, and only from a sender on its link: a beacon that shares its packet with another
is not heard. For each beacon it hears it
makes the 24 bytes, for the hour its own clock reads and no other, from each key it admits
there: each device's key that a log it holds admits, by the exchange with its own key, and each
key a recovery authority shows to which it would answer a claim. A beacon whose knock is none of
these is no ask of its people's, and the host sends nothing to it or about it. So an ask made by
a clock an hour off, or heard across the turn of an hour, is not answered. A host keeps each
name it has answered in an hour until that hour ends, and answers no name twice. It weighs no
more than a set number of beacons in a second, 32 in the reference, and one past that number is
not weighed. Where a knock matches
and the beacon's address is on the host's link, the host opens one connection to it, from the
address it listens at, and each datagram of that connection begins with the other 16 bytes; the
asker drops, unread and unanswered, a datagram that does not. On that connection the host begins
RFC 0005's handshake as its initiator, to the key the knock was made from as the responder's.
Its payload names no identity and no event, and carries the address and port the host listens at
on that network and the host's own Ed25519 key: a first byte that marks an answer, the length of
the address, which is 4 or 16, 16 bytes that are the address and then zeros, the port's 2 bytes,
most significant first, the key's 32 bytes, and zeros to the length every third message's
payload has, as the golden encodings hold it. The asker closes on an answer where the Montgomery
form of that key is not the key the pattern delivered. A key and its negative share that form
and that holder. After the third message neither side sends anything, and both close. So the
host's key crosses sealed to the asker's key and is read by nobody else on the link.

What the asker does with an answer is decided by what it already holds. A device closes on an
answer whose initiator is not the host it seeks, by the key it holds for that host: it takes
only the very key it seeks, and not that key's negative. From that
host it takes the address, where that is an address on its own link, keeps it in place of the
one that did not answer, and dials the host there as it always has: the answer admits nothing
and carries nothing else. A machine that holds words holds no host's key, so it hears every
answer until the beacon comes down or it has made its claim to 16 hosts, a key and its negative
being one host. To each host that answered, at the address the answer gave where that is on its
own link, it then opens RFC 0005's handshake under the key the answer delivered, held before
anything else is sent, and makes its recovery claim as it would to a host whose line was typed,
but from the first rung of its phrase's authority alone, on one connection to each host. For
that connection
its own static key is one made for it alone, used once. Each claim ends within 10 seconds of its
beginning, so one begun as the beacon comes down ends within 10 seconds of that. It takes what a
host serves only as RFC 0005 has it: the sealed copy its phrase opens,
under a log that commits the phrase's authority. Where one host's copy opens, that host is the
one it keeps, by the key and the address the answer gave, as it would keep a line; its own
device's key is first shown there, with its rotation. Where the copies of more than one open,
or one opens and the ask made its claim to all 16, its person is asked which host to keep, and
none is kept unasked. A host whose answer serves
nothing the phrase opens is dropped, and nothing of it is kept. The find shows a host no further
than a line does: the words decide what is taken, and any host that serves what they open is a
host that keeps that person's copy.

Where nothing has answered when the beacon comes down, a device goes on as it does when its
host does not answer, and a machine that holds words asks its person for the host's line, as
it does now. A line is taken whenever a person gives one, found host or none. Off the home
network nothing here applies and the line is the whole of it: a host answers no ask from beyond
its link, and no address typed without a key is dialled.

What each party is shown. One on the link who holds no key of the person's is shown that a
machine put up a beacon, when, and at which address, and where the link lets it hear what passes
between two others, that a second machine connected to the first, its address, and what RFC 0005
says crosses in the clear. It is not shown whose either is. A beacon of its own making is
answered by no host. Two asks share nothing: the random bytes are new each time and the knock
changes with them, the host's key and the device's cross only sealed, and nothing is on the
network when nobody asks. The link shows the hardware address of whatever sends on it, an ask
included, and this page adds nothing beside it that lasts. So no join key is made here, and what
a bystander holds is that something asked once. A device's ask is recognised by its host alone.
A recovery's is recognised by whoever holds the key the phrase's authority shows, which is every
holder of the log, a contact among them (RFC 0005 gives that key to every holder). Such a holder
on the link can tell that an ask was made for that person's words. A beacon it puts up with that
knock is answered by a host there, which shows it that a host at that address would answer a
claim for that person, and no key of the host's, since it cannot open the first message. Where
it answers an ask as a host does, it is shown that the holder of those words asked, when and
from which address, the claim RFC 0005 states, and a key made for that one connection. It is
shown no word and no device's key, and what it serves is taken only where the phrase opens it.
The host is shown what it is shown at any dial, and that an ask was made.

- *Why.* A host at home is given its address by a network that changes it, and a person who
  holds their words should need nothing else in their own home. The asker speaks first and the
  host stays silent, so a home shows no host to one who merely looks. The handshake already
  delivers its initiator's key sealed, so the host calls and no new exchange is made. A device
  and its host share an exchange, and the knock is made from it; words share nothing with a
  host but a key the log holds, which is the limit above.
- *What is left out.* A host that answers beyond its link; a short address typed with no key,
  on the home network or off it; a host found by a name. Each waits for its own page.
- *Not built.* The reference's hosts answer, its device that is set up asks, and its recovery
  asks where its person says they are at home. It does not yet read on a Mac which network the
  Mac is on, so a Mac makes no ask; nor have a device ask when its person asks, have `recover`
  at a terminal ask (RFC 0003), or ask or answer at an address of 16 bytes.

**What the person is told, and what they can do.** A person is told, at enrolling, which of the
roles each host they use plays for them, and `status` names each: the relays they stand at, the
mailbox where what is sent to them waits, and the storage that keeps each drive. Where one host
plays more than one, they are told what that one host is handed, before it is so and while it
is. Before: at enrolling a mailbox or a storage, at adding a relay and at accepting an invite to
stand, where the relay is the one the mailbox's line names, in one sentence, that one operator
will hold what is sent to them sealed and also carry their device's connections, and so is
handed who they are beside the address their device connects from, when it stands there and
which relays it reaches; and where that host keeps their drives too, that it is also shown how
much they keep and when it moves. While it is so: `status` says it at every showing, as it does
for a device set to dial directly, and names the relay, the mailbox and the storage. It says
what that operator is handed, and never that the operator keeps it. It says what Kotton cannot
tell: two operators who are one under two keys. A device compares the relay it stands at with
the relay each line names, and the hosts of two lines where one host's line gave both, by key,
and tells only what the lines show.

Of every relay a person rents, and of every mailbox and storage, they are told, at adding or
enrolling it, that whoever runs it may keep whatever it is shown for as long as they choose,
that nothing it sends says what it kept, and that leaving it takes back nothing it was shown;
and again when they leave one. Of a mailbox they are told too, at enrolling it, after how many
days with no hour handed it a reference mailbox drops them, and that what they lose then is
their place there and nothing that was sent to them.

Of any mailbox a person is told, at enrolling it, that its host is shown when each of their
devices comes on and, within the hour, when it goes off, and when something arrives for them,
and nothing of what it is or who sent it; of any storage, that its host is shown how much they
keep, when it moves and when they unlock, and nothing of what it is; of a storage a device
holds a channel open to, before the first is held, that its host is shown for how long they are
unlocked on that device and its address for all of that time; and where a storage's host
says that it rents its disks, that another party holds their sealed bytes too, that this is the
host's word, and that nothing proves it either way. Where the two are with two hosts, that those
hosts can tell they serve one person. `status` says, for each device, whether it is told as
things arrive or asks every five minutes, and that a device that sleeps is told at its next
wake. Where a device has more than one person, each is told that a host which holds for two
people of one device can tell that they share it, and is told nothing of where another person's
mailbox or storage is. Of a message not yet sent they are told that it waits, on their own
devices, and never that it was sent. Of a device whose person is not unlocked, that something
waits at their mailbox, and nothing more. At moving a mailbox, that the host they leave can
still answer at their doors for the hours already handed it, that until the last of those hours
it is shown what arrives there and everything else a mailbox's host is shown, since each device
still asks it and waits to be woken by it, until which hour, and that what it holds back waits
with its sender; `status` says it until that hour. Where their mailbox and their relay are with
two hosts, that the mailbox's host is told which relay they stand at so that it can knock there.
Before the last drive leaves a storage, before a drive is set device-only and before a storage
is left, what ends with it: that the devices then hold the only copies and meet only while two
of them are on, unlocked and on one network; that a phrase then recovers nothing, where no
storage keeps the recovery copy; and which device, by name, keeps each such drive whole (RFC
0002). Where the storage to be left holds the only whole copy of a drive, they are told that the
device refuses, that the move is offered first, and what an override takes and will destroy; and
at counts of one, that nothing is removed for 72 hours and that any of their devices can cancel
until then. Where the storage left kept the recovery copy, they are told which storage keeps
it now, or that none does, and that their words are as they were (RFC 0003). Where a drive has
moved to another storage they are told once, where the move is done, that a host file for that
storage is theirs to save, apart from their words. A device that adds or re-addresses a storage
by a host record tells its person so once, naming the storage and the device that signed.
At pairing, where an hour already handed has no spare place left for the new contact, each of
the two is told by their own device that what the contact sends while every device of the
person's is off will wait with the contact, and until when. A member of a channel who was never
paired with has no pairing to be told at: one who joins a channel is told the same at joining,
by their own device, of the members they never paired with, and `status` says of each channel
until when its copies from such members are not held at the mailbox.

What they can do is named with the command that does it. Asking no one: stand at a relay someone
other than the mailbox's operator runs, and remove this one; run a relay and stand at it; put a
network of their own choosing beneath, which changes the address that operator is handed and
nothing else; set a device to ask on the clock, `device ask on`, so that it stands under no wake
label and a host is shown a moment in each five minutes; set a device to hold no channel to a
storage, `device hold off`, so that its host is shown when an unlock opens and not how long it
lasts; or move the mailbox alone to another
host or to a machine of their own, which needs nothing from the host they leave, and is done
when the hours already handed it have passed, at most a week, as above. Asking another: move a
drive to a storage at another host, which holds only where another host is open to them, and
needs the first host to serve while the move runs; and, for two people of one device, a mailbox
each at a different host. A mailbox or a storage at a relay the device does not stand at changes
nothing else a person is told: what this page says of each holds of every one all the same. The
words are the surface's, and what they say is this page's.

- *Not built.* Each of these readouts.

**What each party holds, what it could become, and whose.** Over months, under this page, with
the setting to dial directly off. The question of each row is the one this project asks of any
surface: does what is held there compose into a record, and whose would it be?

| Party | Is handed | Of that, what lasts | What it could compose, and whose |
|---|---|---|---|
| A relay the person runs, that their device stands at | the address the device connects from; the doors it holds, by label and hour; of what arrives, the address of the relay that carried it and the two labels of each open it admits, for their hour; of what the device sends to a door at another relay, that relay's key and addresses, when and how much, a sealed open and the kind of its answer, and nothing that names a door there | addresses and relays' keys | the person's own record of where they reach and are reached from. They hold it; they can be asked for it, and nobody else can be asked instead |
| A relay the person rents, that their device stands at; each such relay in a set | what the row above is handed, and which of the relay's keys made each tag. An open at a label the device waits under to be woken, that nobody comes to, when something comes to wait for one of its people, and the address of the relay it came by. No content, no identity and no key of the person's arrives, and nothing that names a door at another relay | the device's address for as long as its network keeps it; the far relays' addresses and keys; nothing else outlasts its hour | if its operator keeps what passes: one address beside the relays it reaches and is reached from, over time, and how often and how much to each, at a party the person chose and leaves asking no one. It is handed nothing that names a door at a far relay; what is left to tell doors by is times, sizes, the kind of each answer and which far relays are opened together, since a delivery opens every relay of a note at once. That no label is handed rests, for an open it carries, on its own word for the far relay's fresh value, and at first contact for the key too (concession 7). Whether it is kept is the operator's doing and not this page's. An identity only where one landlord runs the person's mailbox too |
| A contact's relay; each relay a contact stands at | the address of each relay that carried for the sender, which is every relay the sender stands at, within one hour's labels; the two labels for their hour, when and how much; the address the door's holder connects from | those relays' addresses, and that they are one set: they arrive together, within one hour's labels | the sender's set of relays, seen together each hour. Where every relay in it carries many, a crowd; where any one of them carries that person alone, or no one else stands at the same set, that person, the same at every relay their contacts stand at. Nothing of where a device is |
| A contact's mailbox | at a door it holds, the key made for that door and hour, and sealed bytes | the sealed bytes, until a device of its tenant's takes them | nothing; it is handed no address of the sender or of any relay of the sender's, and nothing it holds for the sender, where the sender is its tenant too, equals or makes what it holds for the contact, until a message passes |
| The person's own mailbox | who, by the log; a key to ask for each device of each tenant; for each hour a set of doors at the ladder's count; an ask from each device of a tenant's each time it comes to stand and once an hour while it stands, and in it the value its label is made from; each carry, and how much; at which door of which hour something arrived, when and how much; when it knocks, whether a device stood; where it stands at a relay its tenant does not, the line of each relay the tenant's device stands at and the key that opens there | the log; when each device asked; when something arrived and when it was taken; the tenant's relays, where handed | no address: it is handed no device's. Not how many people its tenant knows, not one contact from hour to hour, nothing of an unlock in which nothing was carried, and nothing of a drive or of where one is kept. When each device came on and, within the hour, when it went off (the row for a host). Which relay its tenant stands at, where the two hosts differ. Where two tenants share a device, that they do (concession 9) |
| The person's own storage | who, by the log; a door for each device of each tenant; each carry, and how much; how many trees it keeps and the size of each; a listing read at each unlock of a tenant's and each time a device comes to stand inside one; a sealed set of host records, each time a device hands it another, and its length; from a device that holds a channel open to it, which is one that connects to it itself, that the device is connected for as long as its person is unlocked, and its address for that time | the log; the sealed trees; the sealed set, which it cannot open, and when it was replaced; when its tenant's bytes moved and when they unlocked; where a channel is held, when each unlock on that device began and ended, to the second, and the address | no address, and no relay of its tenant's, but from a device that connects to it itself. Nothing of what arrives for them, of when a device is on, of their contacts or of where their mailbox or another storage of theirs is. How much they keep, when it moves and when they unlock (the row for a host); where a channel is held, when they sat at that device, for how long and from where, which is the person's own at a host they keep and that keeper's at one they do not (concession 11). Where its host rents its disks, the party it rents from holds the sealed trees and when they moved, and not whose they are |
| The relay a mailbox or a storage stands at | every byte to and from it, by label and hour; the address of each relay that carries to it | those relays' addresses; that program's endpoint | a node of a mailbox's or a storage's shape beside the relays that reach it; its key, where the relay holds its line; not a person, unless one landlord runs that program too |
| One who holds the line of a mailbox or a storage and stands at the relay it stands at | when a first knock is made there | that program's key | that mailbox or storage; no person and no address |
| One landlord running a relay a person stands at and their mailbox | the second row and the person's own mailbox's, joined by the label the device waits under to be woken, for as long as that stand lasts, and at each ask and each carry by the door the mailbox stands under and the value of the circuit; no other value the mailbox holds is among what the relay is shown. Where it keeps their storage too, that row beside these, by who the tenant is | the identity, the address the device connects from, and the relays it reaches | who the person is beside the address their device connects from, which relays they reach and are reached from, and when (concession 8) |
| The network a device is on | one remote address at a time for each relay the device stands at, one of those the relay's line names; when and how much, and how many connections the device holds there, one for each door it stands at, a number that follows its contacts, and one more for each of the device's people who keeps a mailbox, with a sealed frame on it when something comes to wait | those addresses | nothing of whom the person reaches |
| A listener between two relays | the two relays' addresses, when and how much | both addresses | where each relay carries one person, that those two people's relays speak |

Each party holds something lasting only as an address or a relay's key. The join keys the design
removes are two: the device's address at every relay the person did not choose, and, at a relay
that carries, the door's label, which is the same at every open of a door for its hour. What it
leaves is at relays the person did choose: a relay a device stands at is handed both the
device's address and the far relays it carries to, and that relay's address is handed to every
relay a contact stands at, which the contact chose. A person who runs the relay holds both
themselves. A person who rents it has chosen who is handed them, and changes that by removing
the relay, running one, or choosing the network beneath, asking no one. Each is stated in
Consequences.

What an operator says to the relay they operate adds no party and no row. That relay is handed
the operator's key, which it keeps already where its operator wrote it, the address the
operator's device connects from, and when; it answers with its rule and three counts, and with
no key. What lasts is the operator's own, at their own relay, and what a relay writes of it is
said where the ask is, above. The network the operator's device is on is shown the relay's
address, whether or not the device stands there, and by the lengths of the two frames that an
operator's ask was made and whether it was answered as one, and when: that this address operates
that relay. It is shown no key. That is one more thing a frame's length shows, as Left open has
it, and the threat model's line for it is that page's to gain.

**The threat model says of each party what this table says.** For each party that carries, keeps
or stands on the path of a person's things, the threat model states three things: what it is
handed, which of that lasts, and what it could compose and whose. It has a row for every party
in the table, the network a device is on and a listener between two relays among them, and it
says that a relay's operator can tell a mailbox or a storage by its shape. A row states what
holds by this page, and, until the reference holds it, what is true today, in the idiom the page
already has for a design not yet built.

- *Why.* What this page keeps apart is identity from address: a mailbox and a storage each hold
  who and are handed no address, a relay is handed an address and holds no identity, and that
  ends where one landlord runs both. There the two are joined by the label a device waits under
  to be woken, and at each ask and each carry, and by nothing else a mailbox holds, which is the
  eighth concession. It does not keep where a device is apart from where it reaches: a relay a
  device stands at is handed both. A design is stated by what each party is handed, and by what
  it does not remove. "Privacy partitioning aims to separate *who* someone is from *what* they
  do", and of the timing and size of what a party carries, the same document says: "Although
  privacy partitioning does not obviate such attacks, it does increase the cost necessary to
  carry them out in practice." A row that left out a party on the path, or what a party can tell
  from shape and timing, would state the design as stronger than it is, and a person choosing
  where to stand would choose on it.
- *Read in.* *Partitioning as an Architecture for Privacy* (RFC 9614), "Privacy Partitioning"
  and "Limits of Privacy Partitioning", in the Internet Architecture Board's own copy,
  `draft-iab-privacy-partitioning` in `intarchboard/draft-obliviousness`; the RFC as published
  could not be reached.
- *Not built.* What the rows say by design. Each row's clause for today leaves when the
  reference holds this page.

**What a relay may refuse, and why the design does not settle into a few relays.** A relay can
tell apart, and so can refuse: a caller by which of its keys made the tag, and by the address it
connects from; a far relay, when it carries, by key and address; a carrying relay, when it is
the far one, by address; a door at which it admits opens, by its label, for an hour. It cannot
tell apart a person, a pair beyond the hour, a door at a relay it carries to by anything that
names it, a message from a share from a drive's sync, or anything of what it carries, so it can
bound all of it and single out none. A relay need give no reason, and its answer is one of the
kinds above. A relay that declines to carry to another, or refuses what comes from one, stops
every person at it alike, each is told which relay refused, and each leaves by adding another
relay and signing their note again.

What keeps this from settling into a few operators is what it does not have. No relay has
standing with another, so a relay stood up this morning is carried to and from as one that has
run for years, and no operator's judgment of another relay admits or refuses a person: admission
at a relay is the tag under a key the person there handed out. Nothing names a person by their
relay, so moving changes no contact's card but for a note the person signs. No relay is found
without being told, by a default or a directory. A relay is stood up from the lines `host mint`
prints, and the test of the release is two people who each run one. And a relay that serves
anyone carries outward for nobody, so there is no open carrier for small relays to be judged by.
One force pulls the other way and is stated: a relay one person runs alone is that person's
address at every relay their contacts stand at, so standing in a crowd is worth something. The
answer this page gives is a relay a few people share, run by one of them.

## Consequences

- **What each party is handed that it was not, and no longer is.** A contact's relay is no
  longer handed the address of a device that delivers there; it is handed the address of the
  relay that carried for it. A landlord of a mailbox or a storage is no longer handed the
  address a device connects from. A relay a device stands at is handed what it was not: each
  relay that device reaches, when and how much, and of each open it carries there a sealed frame
  that names no door; and in place of the devices that deliver to its person, the relays that
  carry for them. A landlord who runs that relay and the person's mailbox holds which relays an
  identity reaches and is reached from, beside the address its device connects from, joined by
  the label the device waits under and by each ask and each carry. A mailbox and a storage are
  two programs, and neither is handed where the other is. Each is handed nothing a relay is
  shown, but that a mailbox can make the label its tenant's device is woken at. A mailbox holds
  its tenant's doors as a set for each hour at the ladder's count, is shown each ask of each
  device of its tenant's, and of an unlock no ask at all, knocks and does not dial, and
  delivers nothing for a sender. A storage is shown when its tenant's bytes move and when its
  tenant unlocks, and neither knocks nor dials. A relay's operator can tell a mailbox or a
  storage by its shape. The threat model's rows are corrected in this pull request.
- **Where a record of a person's reach can form is the person's to decide, and a relay they run
  makes it theirs.** A person adds the relays they use. At a relay they run, the record of where
  they reach is on their own machine: they can be asked for it, and nobody else can be asked
  instead. At a relay they rent, content and identity never arrive; what passes is routing, at a
  party they chose and leave asking no one. What a person's own relays are handed then turns on
  that person's choices. What is handed about a relay they stand at, its address, goes to the
  relays their contacts chose.
- **Eleven concessions, each with its way back, on the concessions page in this pull request.** (1)
  A relay a person rents and stands at is handed which relays that person's device reaches, with
  times and sizes, beside the address the device connects from: no content and no identity. What
  lasts of it is the device's address and the far relays' addresses and keys. If its operator
  keeps it, it is a record at that operator, and principle VII is held there by that operator
  and by the person's choices, and by nothing in the shape. The ways back ask no one, and each
  changes a cell of the table: remove the relay from the set, having added another, and that
  relay is handed nothing more; run a relay and stand at it alone, and the row is the first and
  not the second; put a network of their own choosing beneath, and the address the relay is
  handed is that network's. Adding a relay is not by itself a way back: the relay added is
  handed the second row too. What it is not handed is anything that names a door: an open it
  carries is sealed to the far relay, on what (7) concedes. Times, sizes, the kind of each
  answer and which far relays are opened together stay, and a relay may judge from them how many
  doors a device reaches; padding and timing across relays are not designed. A relay cannot
  carry to a relay it is not told of, so the way back for the far relays' addresses is not in
  the carry: it is to run the relay, or to set the device to dial directly over a network of the
  person's own choosing beneath, so that no relay they rent is handed where they reach and each
  far relay is handed that network's address. This protocol builds no hop of its own for it;
  what it leaves open is the setting that names a proxy for a device's connections. This is what
  a person has with one rented relay and no more said, and `status` says it. (2) A relay one
  person alone stands at is that person's address at every relay their contacts stand at: one
  lasting address, the relay's and no device's, and where the relay is kept at home, the home's.
  The way back is to stand at a relay others stand at too, which asks whoever runs it, and to
  remove the relay they stand at alone: a delivery goes by every relay a person stands at, so a
  relay kept is a relay still handed on. (3) Those admitted to a relay share a key, so one
  person is removed by a key rotated for all; the seam is a token of admission that cannot be
  linked, which is not designed. (4) The door for the hour of a mailbox or a storage is a label
  whoever holds its line can make, so a relay admits to it any such holder its rule lets stand;
  the seam is a label only that program can stand under, a key blinded for each hour, which is
  not designed. (5) A device set to dial a mailbox or a storage directly reaches it by
  datagrams, which an onion route does not carry, so that setting and such a route are not used
  together; the seam is the stream RFC 0005 already names for one that cannot accept QUIC. And a
  relay that answers only on an onion route is carried to by no other relay; no seam is sought,
  since its person adds another relay to be reached at. (6) The network a device is on is shown
  how many doors the device holds, a count that follows its contacts; the seam is a reservation
  that carries many labels on one connection, which is not built. It is shown too one more
  reservation for each of the device's people who keeps a mailbox, and a sealed frame on it when
  something comes to wait. (7) A carried open is sealed under a fresh value of the far relay
  that the relay carrying it reports. Reported truly, nothing a carrying relay kept is opened by
  the far relay's key, should that key later be taken. Reported otherwise, the far relay refused
  that open, and the relay that reported would read that open's two labels with that key; and at
  first contact, where a device holds no key for the far relay, it seals to the key its relay
  reports. The seam is a channel of the device's own to the far relay, made through the relay
  that carries, in which the far relay proves its fresh value to the device; it costs an
  exchange more on every open and is not built. (8) One operator who runs a person's mailbox and
  the relay their device stands at is handed who the person is beside the address their device
  connects from, for as long as the device stands there, and so beside what the rows for that
  relay hand it: (1), the count of doors a device holds, and, while that row stands, when a
  person's own doors open and close. So until a device's doors keep one shape, a host of both
  can still tell from the relay's side when the person is unlocked and roughly how many people
  they know. The label a device is woken at, the door the mailbox stands under and the value of
  each circuit are in both views, and nothing else a mailbox holds is. One host of all three
  roles holds this beside what the row for a host says of a storage, by who the tenant is, and
  nothing more. That is what this row concedes: no line of this page rests on its absence, and
  until the reference holds the rule, what its `kvaultd` is handed beyond this is not conceded
  and is owed. The ways back that ask no one: stand at a relay someone other than the mailbox's
  operator runs, and remove this one; run a relay and stand at it; put a network of the person's
  own choosing beneath, which changes the address and nothing else that (1) hands that relay; or
  move the mailbox alone, which needs nothing from the host that is left, and leaves that host
  able to answer at the doors already handed it, and shown what arrives there, for at most a
  week. At a relay of another's or of the person's own, the mailbox's operator is handed that
  relay's line and shown its address and no device's, and the two hosts hold the label a device
  is woken at in common, for the life of a stand; a device set to ask on the clock stands under
  none. One asks another: move a drive to a storage at another host, which holds only where
  another host is open to the person. This protocol builds no hop of its own. (9) A host that
  holds a mailbox for each of two people of one device can tell that they share it, whoever runs
  their relay: both ask each time the device comes to stand, and each hour after. Nothing a
  device does removes it. A host that keeps only their storage cannot tell, unless their devices
  connect to it themselves, when it is shown one address under both. The way back is a
  mailbox each at a different host, and Kotton cannot tell two hosts that are one. (10) A device
  keeps, for each person and their mailbox, a key that reads with no unlock, and stands under a
  label made from it, for one stand, whoever is unlocked. Whoever reads the device's store is
  told with it when something comes to wait for that person, and reads which mailbox each person
  of the device has and which relays the device stands at, and not where a drive is kept; they
  take nothing, open nothing and sign nothing. The seam is a key that is made again at each
  carry, and a mailbox that tells its tenant how often their key asked; neither is designed.
  (11) A storage a device holds a channel open to can tell when that device is unlocked and
  connected, to the second, the moment it locks among them, and is shown its address for all of
  that time; with no channel a storage is shown that an unlock opened and not how long it
  lasted. At a host the person keeps the record is theirs. At a host someone else keeps it is
  that keeper's, and it composes over time into when a person sat at each device, for how long
  and from where. It is held only by a device already set to connect to that storage itself, so
  only at a host the person chose to show an address to; the host is shown no content and no
  name; and `device hold off` ends it and costs only speed. The seam is to be told through a
  relay and a mailbox, by the wake, which shows a storage none of it.
  With these, the page's row for a host says what each host is shown: a mailbox's, each ask of
  each device, when something arrives and when it is taken; a storage's, how much is kept, when
  a tenant's bytes move and when they unlock, and (11); and
  whoever a storage's host rents its disks from,
  the sealed bytes and when they move, with nothing that says whose. The page's last row says
  what holds of every host: it may keep what it is shown. Knocks that cover a knock, which would
  keep an arrival from a relay another runs and from the network, are left out, and stay
  possible as a person's option.
- **`status` names each relay a person has, what is held there, and which relay said what.** Of
  a relay the person operates it says the record of where they reach is on their own machine. Of
  a relay they rent it says that where the device is and which relays it reaches are handed to
  it, and that no content and no identity are. Of what is waiting it says which relay said what
  of which far relay, and since when; of a delivery, which path was acknowledged.
- **A relay is the address seen at the far end,** so its operator is the party asked about what
  came from it, and is handed nothing to answer with but that it carried, and for which address.
- **A person with one relay stops sending while it is down,** as well as being reached, and a
  relay that declines to carry stops its tenant reaching a relay until they add another. A
  person with several is reached at any that answers and is carried by any that answers. A
  rented relay gains that refusal; it gains no key, proves nothing to another relay and is
  believed by one for nothing.
- **What a device says of a far relay is the word of the relay that carried.** Whether the far
  relay was reached, and what it answered, is told to the device by that relay and is shown as
  that. Every relay of a person's set is asked, so one relay's word is read beside the others';
  a person who doubts them all sets the device to dial directly.
- **A person at a relay that serves anyone** reaches only doors at that relay, unless they set
  their device to dial directly.
- **A far relay that bounds by address bounds a whole relay at once.**
- **A relay's key is named in its Ed25519 form and used in its Montgomery form, and signs
  nothing.** A key and its negative share a Montgomery form, as RFC 0006 says, so a caller
  that compares forms takes either for the relay; only one who holds the relay's private key
  completes the channel under either.
- **What a person notices.** With one relay, nothing at set-up, and a send that crosses two
  relays makes one exchange more on each hop than a continued connection would, which is not
  seen. A drive kept on a host syncs through one relay or two and not along the shortest path
  between a device and its storage, so a large drive moves at the speed of the slowest relay on
  the way; the way back is the person's setting. A message that does not go says which relay did
  not reach the far one and not why. A person removed from a relay is removed by a key rotated
  for everyone there. A message sent while every device of its sender's sleeps waits until one
  wakes, and reads as waiting. A device that is on shows that something waits when it comes to
  wait, and what waited is taken at once at an unlock. A device that sleeps is told at its next
  wake. Nothing else differs from a product that connects to its provider.
- **A second pattern, beside RFC 0005's.** The relay's channel is not the handshake that admits
  a device: it has no static key on the caller's side and admits nobody. It exists so that a
  relay's key is proved without a signature and what is asked of a relay crosses sealed, on a
  hop whose transport adds no confidentiality of its own. The seal of an open is a third, one
  message of the same framework under the same hash; it admits nobody either, and exists so that
  a relay that carries an open is handed no label.
- **The door for the hour of a mailbox or a storage is a label whoever holds its line can
  make,** and a relay admits to it any holder its rule lets stand. What answers a knock is
  proved by that program's key and nothing else, so a knock not answered under that key is made
  again. A label only that program can stand under is the seam, above.
- **A hosted mailbox or storage that cannot hold a connection open to a relay** cannot stand at
  one, and is then reached only by a device its person set to dial it. What such a one does
  instead is the adapter's RFC's to say.
- **RFC 0003 is amended in this pull request:** `host relay add|remove` in place of `set|clear`,
  with its row in the table of renamed verbs, `contact pair` and `contact join`, `device
  direct`, `device ask`, `device hold`, `identity mailbox`, `host mailbox`
  and `host storage` in place of `host
  vault`, what `host mint` prints, what `host relay invite` hands, `status`, the test of the
  release, in which each person stays at their own relay, and the tag's conditions, which gain
  this page. RFC 0005's sentences on the path, RFC 0002's on which transport reaches a drive and
  on a drive as a tenancy on a storage, with its paragraph on a device-only folder, and RFC
  0001's rows for the relay and for the mailbox and the storage are corrected.
- **An address says its kind and a relay answers what it does not know, from the first tag.** A
  kind of address, a second address under a relay's key and a kind of ask can each be added
  after the tag without a second form of note or a new version of the channel: a reader that
  does not know a kind keeps it and passes it on, and a relay that does not know an ask refuses
  it as it refuses anything. A version of the channel after the first is met by a caller that is
  told which to try, and a channel held below what both sides speak is closed. The own address
  of a mailbox or a storage is written as a relay's is, in a kind of its own. RFC 0005 gains, in
  this pull request, what a side answers inside a channel its handshake makes to a request of a
  kind it does not know, and RFC 0003 its line for a relay's addresses.
- **An operator's request is an ask of version 1, and no route of a relay reads a header.** The
  kind is among those the first tag carries, so it takes no version of the channel after the
  first and no relay of a tagged version lacks it; a kind added after that tag is added as
  VERSIONING.md has a request added. A relay is asked everything on one route, the channel's,
  and reads no key, no time and no signature from a header on any. It reads no clock to admit
  anything and keeps no time. The request the reference's operator said before this ask, on a
  connection of its own, was never a request of this repository, so no version shipped it and
  VERSIONING.md keeps nothing of it: it left the reference in the change that built this ask,
  and no relay answers it beside the ask. An operator runs both ends and brings both to
  that build. Between the two, a device of the later build is told not admitted by a relay of
  the earlier and says what that may mean, and a device of the earlier finds no route at a relay
  of the later.
- **Built in what order.** The wire carries the whole of this page from the first tag: a list of
  relays in a note, each with its list of addresses, an address that says its kind, the answer
  to a version, the carry, the seal of an open, an operator's ask, and a delivery's id. The
  reference may build the smallest set first, one relay stood at. A device at a rented relay
  reaches across relays by the carry as a device at its person's own does.
- **An open is sealed from the first tag.** The seal is how an open is made, so it is the first
  version's shape: the channel's version is 1 with it, no open is made unsealed under any
  version, and no relay reads one. A relay that carries is handed which relay and nothing that
  names a door. On that surface this page does what the design read under Prior art does, which
  seals a sender's command to the destination router, short of what (7) concedes; on which
  relays are handed which addresses the two were already the same. What stays conceded is in the
  ten above: a relay a device stands at is handed the far relays it carries to, with times and
  sizes; the relay that admits an open is handed its two labels and the address of the relay
  that carried it; and a relay one person alone stands at is that person's address at every
  relay their contacts stand at.
- **A device signs for its person, and what is sent to a person is sealed to a key that is one
  contact's.** A device that joined does everything the first device does: it pairs a contact,
  signs a note, sends, acknowledges what it takes, and leaves a host. What it sends in
  conversation is signed by nothing: its recipient knows it by its seal and holds no proof of
  it, and a grant is signed. No sender is shown how many devices a person has or which of them
  took a thing, and no host joins two seals of one message. A contact holds the key of each
  device that signed toward it, which RFC 0005 concedes, and a message shows it none. What it
  costs: a signature, where one is made, carries a key, a blind and a path beside it, about 360
  bytes; a recipient is sure of a sender's devices or its own person's and not of the sender
  alone, and a person's other devices hold a filed message on the word of the device that filed
  it; each contact is sent a note about weekly; a person's devices share a seed; and a sender
  with no key in span waits for a note. The concessions page says each: the note a contact is
  sent, the seed a person's devices share, that a recipient of a message holds no proof of it,
  that a signature is not proof that lasts through a change of its signer's devices, and what a
  seal's length shows.
- **Four forms are fixed by the first release beside the log:** a note's list of receiving keys,
  the answer that asks a sender to seal again, a message's id, and the filed record's form. Each
  says above what of it is fixed once released and what changes with a new version, and
  `design/fixed.md` lists them with why and with what a person can still do. Everything else of
  this, a thing its person chose to sign and a later move to sealing for each device among it,
  changes with a new version.
- **Owed before the first tag,** and not a follow-up: what a member of a channel who is no
  contact of a person seals to, which is a receiving key made for that channel alone and stepped
  each day, or it is not built. Until that is written, a member who holds no key in span for
  another does not send to them, as any sender does not.
- **Left open,** each a follow-up and not a reason to wait: whether a person may say which relay
  of a set carries what; whether a contact is shown a signer's key at all, which RFC 0005 leaves
  to a later way of showing one; a thing its person chose to sign, with a signature that stays
  proof through a change of its signer's devices, which RFC 0005's rule for taking a signature
  does not give; a way for the members of a channel to see that each was handed the same;
  whether what is handed is padded; how a note's number for a contact is kept by devices that
  cannot reach each other; a setting that names a proxy for the leg to a relay, and for a device
  set to dial directly; whether the far relay's answer to a carried open is sealed to the
  device, so that a relay that carries reads whether it joined and nothing else; a channel of
  the device's own to the far relay through the relay that carries; relays that prove themselves
  to each other, which this page sets aside for the reason given; how a person's own devices
  reach each other, and doors on a local network but for a host at home and the ask that
  finds one, above; reaching someone new without a spoken code;
  removing a contact, and the doors already handed for them (#66); a held door, for hours
  already handed, for a member of a channel who was never paired with; whether a device's own
  reservations take the ladder, which is *a device's reservations keep one shape* and is not in
  this page yet; knocks that cover a knock, and one answer in one time to a knock, each as a
  person's option; a bound on how often one label is knocked at, beyond one at a time, which a
  relay that keeps no row for a caller has nothing to count by; a key to ask that is made again
  at each carry, and a mailbox that says how often one asked; an identity of its own at each
  host, so that two hosts could not tell they serve one person, which is decided for the first
  release, is designed on no page and is owed by a page of its own, under the one rule RFC 0005
  states for such a log, that it carries the identity's counts; a person with more than one
  mailbox beyond a move; whether the label a device waits under takes a place among a device's
  reservations once they keep one shape; how often a device confirms its label, which is 3600
  seconds here and is a value beside the golden encodings; how long one channel of RFC 0005's
  may be kept; whether the caller's label of every open is made for that open; padding and
  timing across relays, which the threat model names as not covered; whether every ask is one
  length, so that a frame's length does not show the network an ask's kind, an operator's among
  them; a label for the door for the hour that only its holder can stand under; a mailbox or a
  storage standing at more than one relay; a reservation that carries many labels on one
  connection; whether the tag at an open guards anything the door's label does not; how a holder
  shows it still stands on a channel that is idle, on which a device's wake rests, with the wait
  for an idle leg; a person's relay for each person on a machine two people share; how a device
  that passes on a key to open is told that key was replaced alone, since no stand is refused by
  it; whether a device moves to the later of two keys a relay both reads before the earlier is
  refused, which wants something carried beside a key and is not taken here; the resolver a
  carrying relay asks for a far relay's name, a party that has no row yet; the bytes of the asks
  and answers, which the golden encodings fix; whether a relay says, inside a channel's answer,
  the address it announces, which the signed answer carried; a token of admission that cannot be
  linked, in place of a key shared by those admitted; the same token at a mailbox and at a
  storage, so that what a host is paid for is not set beside whose it is.

## Prior art

Each is read in its own published design, at the document named. Where a document could not be
reached when this page was written, the entry says so and asserts nothing.

- **SimpleX Chat's private message routing.** *Simplex Messaging Protocol*, version 20,
  "Proxying sender commands", and *SimpleX: messaging and application platform*, revision 4, in
  the `simplexmq` repository's `protocol/` directory; the sentences on sealing are read in the
  first document as it is headed Version 21. A sender asks a router it chose to connect to the
  router the recipient chose and to forward its commands, to "protect transport (IP address and
  session) anonymity of the sender from the router chosen (and, potentially, controlled) by the
  recipient". This page takes that shape whole: the forwarding party is the sender's choice, the
  destination is shown it and not the sender, and what is forwarded is sealed to the
  destination, so that the "proxy does not know how many different queues a connected client
  sends messages and commands to"; here a device seals its open to the far relay, and the relay
  that carries is handed no label. It differs in three ways. There the key a client seals to is
  the router's key for a session, vouched for by a signature, "the session key signed by this
  certificate", and "the proxy MUST re-use the same session with all clients that request
  connection with any given destination router"; here nothing is signed: a seal is opened only
  with both the far relay's key and its fresh value, and does not show the one who seals that
  the two belong together, which that design's signature does and which this page concedes; and
  a channel is made for one open and joins no two. There the two routers add encryption between
  themselves under a secret agreed in a handshake, and the destination router answers with a
  certificate chain and a signed key; here the far relay's key is proved by an exchange and
  nothing is signed. And there the forwarded thing is a command to a queue; here it is one open,
  after which the two relays carry a circuit whose ends prove themselves to each other.
- **Signal's sealed sender.** Read in the reference implementation's own source and its
  comments, `rust/protocol/src/sealed_sender.rs` in the `signalapp/libsignal` repository; the
  published description it cites could not be reached, and nothing is asserted here of what the
  service keeps. The sender's public key is encrypted to the recipient, so the message as
  carried does not name its sender, and inside it travels a `SenderCertificate`, the sender's
  identifier, device and key under a signature whose signer is a `ServerCertificate`. This page
  takes the aim, a carrier that is not shown who sends. It differs in what stands behind it:
  there the sender is vouched for by a certificate a server signed, and here nothing vouches for
  a sender but the key the pair derives, and no server signs for anyone.
- **Oblivious HTTP (RFC 9458).** Read in the working group's own copy of the document,
  `draft-ietf-ohai-ohttp` in the `ietf-wg-ohai/oblivious-http` repository; the RFC as published
  could not be reached. A client sends a sealed request to a relay, which forwards it to a
  gateway. The relay "knows the origin and destination of an Encapsulated Request and Response,
  yet does not know the decrypted contents"; the gateway learns "only the Oblivious Relay
  Resource and the decrypted request"; and "the Oblivious Relay Resource cannot be operated by
  the same entity as the Oblivious Gateway Resource." That split, one party that knows who and
  one that knows what, held apart by who operates them, is not built here. This page's one
  carrying relay is the first of those two parties alone: it is handed the origin and the
  destination, at a relay the person chose, and a person who wants a party between has the
  network beneath to put one in. It takes one rule from the document as it stands, that a relay
  "MUST NOT add information when forwarding requests that might be used to identify Clients,
  except for information that a Client is aware of", quoted from that copy and to be read as
  published before this page merges, which here is that a carrying relay passes an open on
  unchanged and adds nothing. It differs on one: there a relay "will only forward for Oblivious
  Gateway Resources that it has explicitly configured and allowed", which is a list, and here a
  relay carries to any machine that proves a relay's key.
- **Two proxies, neither of which sees both ends (RFC 9614).** Read as under "The threat model
  says of each party what this table says", above. The document describes a client that reaches
  a second proxy through a first, where the first "sees and proxies TLS data between the client
  and Proxy B" and "does not directly learn information that Proxy B sees", and states that
  "non-collusion is a fundamental requirement for privacy partitioning". This page builds no
  second proxy: a path has the one relay a person added, and what runs beneath it is theirs to
  choose.
- **Magic Wormhole.** *Welcome* in the `magic-wormhole` repository's `docs/`, and *Mailbox
  Server Protocol* in `magic-wormhole-protocols`. Two people meet by a short code one says to
  the other: codes "are single-use and do not need to be memorized", a key exchange keyed by the
  code means an attacker, "e.g. a malicious Mailbox server", gets "only a single guess", and the
  server is "a simple WebSocket-based relay that delivers messages from one client to another".
  This page's first contact is that meeting: a code said aloud, a label made from it, and a
  relay that can deny and cannot join. It differs in where they meet. There "The URL of a public
  server is baked into the library for use as a default" and "Both clients must use the same
  mailbox server"; here there is no default, the issuer says the relay beside the code, and the
  joiner reaches it through their own. And there the number in a code is a nameplate, which the
  server's `allocate` command hands out; here the relay allocates nothing and is shown a label
  it cannot read.
- **A caution: what federated servers learn in Matrix.** *Server-Server API* in the
  `matrix-org/matrix-spec` repository. Persistent events "are broadcast from one homeserver to
  any others that have joined the same room", are "persisted in long-term storage and record the
  history of messages and state for a room", and are "signed using the originating server's
  private key"; every request between servers is "authenticated using public key digital
  signatures", naming "the server name of the sending server". That is the design this page
  declines under the name of relays that prove themselves to each other: servers with durable
  names and keys on every route, holding history. Here a relay is handed no history to hold and
  none is asked of it, the reference's relay is built to keep nothing past delivery, a relay
  proves its key to a caller and never names itself to another relay, and is shown labels that
  last an hour.
- **A caution: how email concentrated.** *Centralization, Decentralization, and Internet
  Standards*, read as the Internet-Draft `draft-nottingham-avoiding-internet-centralization` in
  its author's repository. Of SMTP: "Running one's own MTA has become considerably more onerous
  over the years, due in part to the increasingly complex mechanisms introduced to fight
  unwanted commercial e-mail", and "if a large MTA decides that e-mail from a small one is
  unwanted, there is significant impact on its ability to function, and little recourse"; and in
  general, "federation alone is insufficient to prevent or mitigate centralization of a
  function". This page is written against both mechanisms. Admission at a relay is a key the
  person there handed out and not the far relay's view of the sending one, and a relay carries
  outward only for those who stand at it, so the unwanted traffic that made judging senders
  necessary has no open carrier. It does not claim the outcome: the same document says that
  federation "can create the conditions necessary for a function to be decentralized, it does
  not guarantee that outcome", and the pull toward a crowd is stated above.

## Reaches

- `kotton-protocol`: the request, as types and golden encodings: the relay's channel, an open
  and its seal, the ask to be carried, a reservation and the ask to come, an operator's ask,
  their answers, the waits, and the list of the class a relay opens to, with its date; a note's
  list of relays is as it is, and each entry's addresses are a list. The golden encodings carry
  an address of kind 1 in each form of host, and one of kind 2; a note's entry for a relay with
  two addresses, and the tag of an ask to be carried over the same list; an entry that holds an
  address of a kind not known, one of them of no length, read, kept and written back as the same
  bytes, under a signature that verifies; each list that is no list: out of order, with a
  repeat, of none, of nine, with an address of 513 bytes, with kind 0, with lengths past its
  end, and with a kind-1 address that has a port of 0, a name in upper case, a name with an
  underscore, a name whose last label is all digits or an IPv4-mapped address; an ask to be
  carried, at its one length, naming one address and naming eight; the one byte a relay answers
  a version with; a second message with its payload; an open as an ask, its kind byte before its
  seal; and an ask of a kind not known with its answer, not admitted. They carry an operator's
  ask at its one length, as a read and as a set, the set naming three keys and naming none; what
  its signature is made over; each of its four answers, at their one length; and that ask of
  another length, with a rule that is none of the three and with a byte set in a place that
  holds none, each with its answer, not admitted. That a relay carries no datagram adds no byte,
  and no encoding holds it. The golden encodings carry a reach note with its list of receiving
  keys, an entry of a kind not known among them, passed over and written back as the same bytes
  under a signature that verifies, and an entry of 169 hours, refused; a seal to a key of kind 1
  with fixed values, which RFC 9180's own vectors for that mode and suite check, the same sealed
  bytes refused under another receiving key and under another sending key, and the same sealed
  bytes made from the recipient's side; a note's door key and a pair's three keys for an hour
  made from two door keys; the answer that asks for a seal again; a message under two seals with
  one id; and a filed record of form 1 without a signature and with one. The golden encodings
  carry the seal of an open with fixed values: a channel, an open sealed over it, and the same
  sealed open refused under another channel's hash, another fresh value of the relay, another
  relay's key and one bit changed. They carry the three keys of a contact's door for an hour,
  each under its name; a set for an hour at the first step and at the second, in its one order,
  and a set out of order, refused; what a new contact is given for a spare place; the label of
  the door a mailbox holds for a key to ask and the wake label made from the same key and one
  value at two relays, each under its name; the payload of an ask with no value, with one and
  with 8, at its one length, and the frame that admits a key to ask, which says whether
  something waits and whether the values held were those handed, each way, at its one length;
  the byte by which a line says that it is a mailbox's or a storage's, and a host's one line
  that holds three; the bit by which an invite and a listing say that a host rents its disks;
  the request to be told and its two answers, changed and not changed;
  and a person's own door for an hour, its label and the key it admits. They carry a host record
  with what its signature is made over, one with a lower number and one made under a root since
  replaced, each not taken, a sealed set, and a host file with its record and without. Owed, in
  a change of its
  own: the threat model's passage on an unlocked device says what such a device can ask of a
  storage at each count, and what ends it. In this pull request: the threat model's rows for a
  mailbox's host and a storage's, a relay's operator, one landlord running both, a contact and
  what the model does not cover, with rows for the network a device is on and a listener between
  two relays; `design/concessions.md`, with its rows; RFC 0003, RFC 0005, RFC 0002 and RFC 0001
  as Consequences says, and RFC 0005's sentences for a key to ask, for the key a held door
  admits and for a mailbox as a responder. RFC 0006 is not changed: a relay's key, a label and
  the signature of an open are a key and a signature by its rule. The processes page's rows for
  the relay and for the reference's `kvaultd` change when the system does. It ships in the minor
  version that names this RFC.
- `kotton-relay`: the relay's channel on one route for every ask, a reservation and a holder's
  coming among them, and a key that signs nothing; the byte it answers a version with, the
  highest version it speaks in its second message, and not admitted to an ask of a kind it does
  not know; a far channel made under the version of the channel that asked, and under no other;
  a list checked, each address of it tried and one kept; what it carries passed on only where it
  is an open's kind and length; no datagram passed between two connections; the class of address
  it opens to, and the one time of its answer not reached; an open good for one channel, sealed
  to the relay that admits it, whose fresh value is kept until the ask is read and no longer; a
  rule that tells one who stands from one who opens; an operator's ask read in the channel and
  answered there, by the operators its state names, with no route of its own, no header read, no
  clock read and no time kept, and no operator's key written beside an address or a time; a door
  for strangers; the first connection a relay opens, one open carried for one who stands at it,
  with its bounds and its answers; nothing written of what it carries outward, and the
  conformance run that reads everything it wrote after it has carried. Done when it includes a
  run with two relays, each named in the other's configuration where they share a machine or a
  network, in which the far relay records the carrying relay's address and no device's, and
  nothing the carrying relay read holds a label, the signature or the tag of the open it
  carried. And the conformance run passes.
- `kotton`: a person's relays as a set, each with its list of addresses, kept and handed on as
  written; a version answered by a relay tried within what the build accepts, and said by name
  otherwise; a channel closed where the relay's second message names a later version both speak;
  a list written in its one writing and checked when read; a delivery on every path at once, its
  id the envelope's key; a device's delivery, first contact and path to a mailbox and to a
  storage through a relay it stands at; every open sealed to the relay that admits it; each
  failure said by name, a far relay's as the word of the relay that carried; the door for the
  hour of a mailbox and of a storage, and no address published for either; the setting to dial
  directly; the reach note handing the key that opens; a refused stand made once more under the
  key each of the person's own devices last handed for that relay, no more of them made after
  one that fails short of the relay's answer, and the first the relay admits kept in place of
  the one it refused; what an operator says to a relay said in a channel completed under the key
  held for that relay and on no other route, and each answer said by name; a contact's door
  under two labels, the device's opened first; an hour's set handed to a mailbox, filled to the
  ladder, in its one order with its spare places, and not handed again changed; a spare place of
  each hour already handed given to a new contact at pairing; a stand under one wake label for
  each person who keeps a mailbox, made from a value drawn for that stand and the relay's key,
  from the daemon's start, the same whoever is unlocked; the value handed in the ask, and the
  ask made again every 3600 seconds and not at an unlock; an ask on each wake by a device whose
  person is not unlocked, and nothing shown that the ask does not bear out; a carry made to the
  mailbox the unlock names and never to the one the open copy names; a mailbox moved, both asked
  until the hours handed the first have passed, and the person told until when; one ask at each
  coming to stand, and the same ask every 300 seconds, under no wake label, where a stand cannot
  be kept or the person set it so; a carry under a person's keys only when there is something to
  carry, and at once, to a mailbox and to a storage each at its own door; a mailbox and a
  storage kept as two places, enrolled apart or from one invite, and neither handed where the
  other is; a key to ask for each person and mailbox, kept in the device's own store, and a
  storage's line read only inside an unlock; a drive's change told by a note at the person's own
  door, tried again until the mailbox has it, and the listing read at each storage at each
  coming to stand inside an unlock and at each unlock; one channel held open, inside an unlock,
  to a storage the device connects to itself, the request to be told made on it and made again
  at each answer, a pass on changed, the channel closed at lock, and the setting that holds
  none; a storage that answers that request late, within 240 seconds, to the tenant's own
  admitted devices and within the counts its operator set; what a host says of its disks told at
  `drive enrol` and in `status`; a host record signed, kept and taken, the set a storage keeps
  sealed, and the host file; the warning before the last drive leaves a storage, and the
  refusal to leave one that holds the only whole copy of a drive, with its override; the relays
  a device stands at handed to a mailbox that stands elsewhere; nothing unsent handed to a
  mailbox or a storage, and a message no device has handed on shown as waiting; what the person
  is told. Done when it includes a run at a relay that records everything it is shown and is
  also handed the whole of the mailbox's store and the storage's and every frame each is sent,
  in which no label, key or tag the relay is shown from the tenant's device is in, or can be
  made from, what either holds, but each one's own doors, the circuits' values and, at the
  mailbox, the wake label; in which nothing the mailbox holds or is sent names the storage, and
  nothing the storage holds or is sent names the mailbox, a relay of the tenant's or a label;
  and in which each store, the frames each is sent and the circuits toward each, read whole, are
  equal between a run where the tenant unlocks and locks with nothing to carry and one where
  nobody does, in a run inside which no hours fall due to be handed; the same run with the
  mailbox and the storage at two hosts, each at a relay of its own; a run in which a locked
  device shows that something waits at once after it arrives, with no ask repeated and no
  circuit toward the mailbox; a run in which a device's leg to its relay is cut without a close,
  and one in which its reservation is ended, and the device stands again within the wait for an
  idle leg and is told by its ask; a run in which the mailbox stands at a relay the device does
  not, and the knock is carried; a run in which a device stands at two relays and no label it
  stands under at one is held at the other; a run in which a device changes its address twice
  inside an hour with nobody unlocked, and nothing the relay is shown at one stand equals or
  makes anything it is shown at another; a run in which a mailbox loses the values it held and
  each device that stands is told of what waits within 3600 seconds; a run in which a locked
  device is woken with nothing waiting and shows nothing; a run in which the open copy of the
  mailbox's line is changed and the next carry goes to the mailbox the unlock names; a run in
  which a mailbox is left that goes on answering, and what it accepted reaches a device of the
  person's from its sender; a run in which one device changes a drive and another of the
  person's, locked and then unlocked, shows that something waits and then holds the change; a
  run in which the note is taken by the device that left it, and another device holds the change
  at its next unlock all the same; a run with two tenants who are contacts, in which no value
  held for one equals or makes a value held for the other over a week of hours with no message
  sent; a run in which the doors held for a tenant are the ladder's count whatever their
  contacts, and two hours' sets share nothing; and a run in which a contact made after hours
  were handed is held for at the mailbox in those hours, and the mailbox's store is the same as
  before the pairing. Done when it also includes the run with two relays, above, in which the
  device holds one remote address for each relay it stands at, and the test of the release as
  amended; and, following it, when a device stands at two relays, a run in which a delivery goes
  by both and the recipient files one copy. By amendment, for what a device signs and opens
  outside the log: every signature for a person outside the log made by a device's key and
  checked by the log; a reach note for each contact, with its receiving and sending keys and no
  device's key; a seal to a receiving key by a sending key, with no signature over a message, a
  channel copy, a share, an acknowledgement or an answer; the seed, kept as the device's key is,
  and its replacement at a withdrawal, at a recovery and each week; the answer that asks for a
  seal again; a message's id inside the seal; and what is handed filed under the data keys in
  form 1, with no transport seal kept and a signature only on a grant.
- `kotton-mailbox` and `kotton-storage` (RFC 0001): two programs, a mailbox and a storage, that
  share library code, as RFC 0001 has it, and no key and no state; each with its door for the
  hour, its own operators and tenants, and a line that says which it is and names the relay it
  stands at, by key and addresses, and its own addresses in kind 2 where it gives any; each
  answers the other's requests not known, and its listener is shown no device's address with the
  setting off. The mailbox: a door for each key to ask, the one channel that key is admitted to,
  on which no request is made and whose first frame says whether something waits; the value of
  the latest ask kept for each key to ask and relay, and no earlier one; one knock at the wake
  label of each relay when something comes to wait and never for each arrival, its caller's
  label fresh, at the relay it stands at and carried to each relay its tenant handed it; its
  tenants' doors held as a set for each hour, with no order and nothing kept between hours;
  nothing of a tenant's delivered, and no device dialled. The storage: a door for each device of
  a tenant's; no label of a tenant's, no key to ask and no relay handed it; no open made, and no
  relay asked to carry. Each writes down the least that serving needs, by its rule above. Done
  when the conformance run over each passes.
- `kotton-cli`: `host relay add|remove`, a line that prints each address of a relay, `contact
  pair` shows the relay beside the code, `contact join --relay`, `device direct`, and `status`
  names each relay, what is held there, which relay said what of which far relay and since when,
  of a delivery which path was acknowledged, the setting and each failure, which host holds this
  person's mailbox and which keeps each drive, that one operator runs any of them and the relay
  this device stands at where the lines show it, what waits to be sent as waiting on this
  person's devices, and whether each device is told as things arrive or asks on the clock, with
  `device ask` for it, and which storages it holds a channel open to, with `device hold` for it;
  `identity mailbox`, `host mailbox` and `host storage`; `drive enrol`,
  `host relay add` and the acceptance of an invite to stand say the same before it is so; `host
  relay rule|invite|forget` and `host enrol` say each answer to an operator by name, not
  admitted with both things it may mean.
- `kotton-dist`: the test of the release, with each person at their own relay; the three
  programs, and the default that installs all three, each optional.
- `kotton-gateway`, `kotton-portal`: nothing.
