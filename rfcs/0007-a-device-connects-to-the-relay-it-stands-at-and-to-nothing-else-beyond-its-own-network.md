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
  their vault, comes to the same relay from its side. So the relay that carries a delivery is
  the recipient's, and it is shown the address of each device that delivers there.
- **To a stranger, both devices connect to one relay.** Pairing by a spoken code meets at a
  relay both devices stand at, so two people who stand at different relays have nowhere to meet
  until one is invited onto the other's.
- **To its own drive, the device connects to the vault.** It tries a direct connection, a hole
  punch and a TURN relay before a relay's circuit, and it publishes its address under a label
  the vault derives, so a vault is shown the address a device connects from.

In each, a machine the person did not choose is shown where their device is, at every
connection, and the person's contacts decide which machines those are. No relay opens a
connection of its own. An open at a relay presents the caller's label for the hour, a signature
under it over the time, and, where the relay's rule is narrowed, a tag over the label and the
time under a key the relay's operator hands the people they invite.

A relay tells a caller who it is by signing a value the caller chose, and that is the one thing
its key signs. The connection beneath is HTTP, plain or under TLS as the relay's address says,
and what a device believes of a relay is the key and not a certificate. A narrowed relay reads a
tag under one of two keys: its operator's devices hold one, and the people the operator invites
are handed the other.

A reach note names a list of relays, and a vault stands at a set of them. A device stands at
one, which its person sets and may replace. A delivery is made on every path to the person at
once, each relay in their note and the sender's own, with the same sealed bytes on each; the
first acknowledgement a device of theirs signs is the answer, and the recipient keeps one copy,
known by the envelope's own key, which is fresh for each envelope.

What does a device connect to, where its person has added one relay or several? What does a
relay do for a device that stands at it, for whom, and under what bounds? What does each party
then hold, over months, and which of it is durable?

## Decision

**A device connects to the relay it stands at.** Of the machines that carry or keep people's
things, relays, vaults and other people's devices, a device opens a connection to a relay it
stands at and to no other beyond its own network. It reaches a door at another relay, a
contact's or the one its own vault stands at, by asking a relay it stands at to carry a circuit
there: one hop, through a relay its person chose. The far relay is shown a relay's address and
no device's. A device resolves no name but that of a relay it stands at. A person's own devices
reach each other as they reach anyone's, through the relays they stand at. Two things are
outside this sentence and are not changed by it: a door on a local network, which is RFC
0009's, and an operator's device reaching the relay or vault it operates, at the `host` verbs.
What sets the sentence aside is a setting of the person's own, below, and nothing else does.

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
  one, which is the smallest set, and a reach note and a vault already hold several.

**Kotton runs over the network a person chose, and never picks or requires a hop.** Which
network carries a device's connection to a relay is the person's to decide, as it is for
everything else they reach: their provider's, or a tunnel, a proxy or an onion route of their
own beneath. This protocol adds no hop to that and asks for none: the one relay on a path
besides the far one is a relay the person added. The leg from a device to a relay it stands at
is one stream, opened outward, and nothing on it needs the device's own address or a datagram,
so it runs over any network that carries a stream. A relay carries a stream and no datagram: a
circuit is bytes in order, and nothing a relay passes between two connections is a datagram.
What a relay is handed as a device's address is whatever that network presents. A relay carries
to an address reached from anywhere, and to an address of another kind only where its operator
said what the relay reaches that kind by, below. So a relay that answers only on an onion route
is stood at by the devices of the person who added it, and is carried to by the relays whose
operators named that kind and by no other: its person reaches others through it, and is reached
there by those contacts whose relays carry to it. A tunnel that carries the whole machine is not
Kotton's to see, and `status` says nothing of it. A proxy that ends TLS on the network a device
is on, as a workplace's does, is that network: it reads what crosses in the clear, below, and
nothing is set for it. A network that carries a stream and is reached through a proxy, an onion
route or a mixnet among them, is reached by the setting that names a proxy, below.

- *Not built.* The setting that names a proxy: the reference's device opens its streams itself
  and runs beneath a tunnel that carries the whole machine. The stream to a vault a device is
  set to dial: the reference's device reaches such a vault by QUIC alone. A kind of address for
  an onion service, and a relay that carries to one.

**A relay answers every ask under its key.** A caller, a device, a vault or a relay carrying for
one, makes each ask of a relay on a connection of its own, inside a channel the relay keys: the
Noise Protocol Framework's NX pattern (revision 34), `Noise_NX_25519_ChaChaPoly_SHA256`. The
caller is the initiator and has no static key. The relay's static key is the Montgomery form of
its Ed25519 key.

```text
caller                                      relay
0. -> the version, one byte
1. -> e
2.                                          <- e, ee, s, es
                                               payload: the highest version the relay speaks
3. -> what is asked, one sealed frame: to stand, to come, an open, or to be carried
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
relay holds its key, and it gives an ask a value to be made over.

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
- *Not built.* Either answer, and the payload, with the channel they are made in.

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
- *Not built.* The channel. The reference's relay tells a caller who it is by a signature, which
  ends when the reference holds this page; until then a relay's key is in both uses, under the
  analysis RFC 0005 names. A reservation and an open are each a request whose header carries
  the label, a signature over the label and the time, and the tag, on the connection as the
  relay's address gives it.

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
one form. Every open is sealed so, a device's and a vault's, made at a relay the caller stands
at or carried to another, so a relay is handed one form of open whoever made it and however it
came.

So a seal opens at one relay, the one that holds that key and drew that fresh value; on one
channel, the one of that hash; and for as long as that relay still holds the value, which is at
most the 10 seconds it waits for an ask. That is an open's freshness, and still no relay reads a
clock. A relay that carries an open is handed the sealed open, which names no label, and where
the two values sealed to are the far relay's it holds neither private half that opens it. What
that rests on is said below.

- *Why.* The question asked of a relay that carries is the one asked of any surface: does what
  it is handed compose into a record, and whose? A door's label is the same at every open of
  that door for its hour, and a vault's door for the hour is a label whoever holds the vault's
  line can make. A relay handed the labels of what it carries would hold, beside a device's
  address, which doors at which relay that device opened and how often: a record of whom a
  person reaches, at a party that needs none of it to carry. What a relay needs in order to
  carry is the far relay's address. So the label is taken out of what a carrying relay is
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
- *Not built.* The seal, with the channel it is made over.

**A relay's rule tells one who stands from one who opens.** A relay's rule is one of three, as
it was: only its operator's devices, the people its operator invites, or anyone. To stand at a
relay is to hold reservations there and to ask it to carry. To open is to open a door someone
who stands there holds. A narrowed rule reads a tag under one of three keys. The operator's own
devices hold the first, and it lets them stand and open. A person the operator invites to the
relay is handed the second, which lets their devices stand and open, and with it the third, to
pass on. The third is the key a reach note hands a contact and a vault hands a tenant: it lets
its holder open and nothing else. Each key says one of those who hold it and never which. A
relay whose rule is anyone reads no tag, so it cannot tell one who stands from a stranger.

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
- *Not built.* The third key, and a rule that reads which of the three made a tag. The
  reference's relay reads two, and a reach note hands the one that is handed to the invited.
  Unlinkable tokens are not designed.

**An address says its kind, and a key may have more than one.** Every address this protocol
writes for a machine to read is written one way: a relay's, in a relay's line, in a reach note's
entry for that relay, in a vault's line where it names the relay the vault stands at, in an
operator's invite and in the ask to be carried; and a vault's own, in a vault's line. An address
is one byte of kind, two bytes of length, most significant first, and then that many bytes,
which the kind defines. The kinds are one numbering, whatever an address is the address of. No
kind is 0. Version 1 defines two.

Kind 1 is a relay's address, reached by a stream. Its bytes are, in order: one byte that is 0
where the stream beneath is plain and 1 where it is TLS; one byte for the form of the host, 1
for an IPv4 address, 2 for an IPv6 address and 3 for a name; the port, two bytes, most
significant first, and never 0; and the host. An IPv4 address is 4 bytes. An IPv6 address is 16
bytes, carries no zone, and is never an IPv4-mapped address, which would be a second spelling of
an IPv4 address. A name is 1 to 253 bytes: labels of 1 to 63 bytes, each of the letters a to z,
the digits and the hyphen, neither beginning nor ending with a hyphen, joined by single dots,
with no dot first or last; a name in another script is written in its A-label form; and the last
label is not all digits, so no name is the text of an IPv4 address. Kind 2 is a vault's own
address, reached by QUIC, for a device set to dial that vault: the form of the host, the port
and the host, as kind 1 has them, and no byte before them. An address of kind 1 or kind 2
written any other way, with a length that does not fit its fields among the ways, is no address,
and the list that holds it is no list.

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

A relay's key carries one list, and a vault's key one for the vault's own addresses, where its
line gives any. A reach note's signature, and the tag of an ask to be carried, cover the list as
it is written: the count, and each address with its kind and its length. A reader that does not
know an address's kind passes over that address by its length and keeps its bytes: it connects
to no such address, it hands the list on unchanged, and a note that carries one verifies as any
note does. A reader rewrites nothing: it does not sort a list, drop an address from one or write
an address another way. A relay is reached at an address of kind 1 and a vault at one of kind 2,
and an address of the other kind in a list is passed over and kept as one not known is.

A relay is one relay by its key, and not by its list. Where a holder has two lists under one
key, it uses the one from the note or the line it took last, and the other is not an error. A
list as written is held by each contact the note is handed to, and is read by each relay that
carries to it, the bytes of kinds they cannot read included; a vault's line is held by each
tenant it was handed to. A relay's line is its operator's word, and `status` shows each address
of it, one of a kind not known as its kind and its length. Whoever holds a list is told by it
that those addresses are one relay, which is what a name that resolves to several addresses
tells.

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
  that differed on a bound would differ on whether a person can be reached. A vault's own
  address is in the one numbering because a vault's line is read by another person's build, so
  its form is fixed with the first version whether a page says so or not.
- *What it costs.* Three bytes on each address and one on each list; an ask to be carried at one
  length, below, whatever it names. A list of version 1 is never longer than 8, under any later
  page that keeps version 1's readers, and under such a page the bytes of kinds 1 and 2 are
  never widened: what is new is a new kind. A person does not see it.
- *Not built.* The reference's note carries one address for each relay, a string that says no
  kind, and a vault's line the same.

**A device asks a relay it stands at to carry one open.** The ask names the far relay by its key
and its addresses, the list a reach note or a vault's line gives under that key, as written, and
carries a tag under a key that lets the device stand: HMAC-SHA256 over the ASCII bytes
`kotton-relay-carry-tag`, the hash of the channel between the device and that relay, the far
relay's key, or 32 zero bytes where the device holds none, and the list as written. An ask to be
carried is padded to one length before it is sealed in the channel, as an open is, whatever the
number and the size of the addresses it names; with at most 8 addresses of at most 512 bytes
that length is fixed, and the golden encodings hold it, with what the padding bytes are and
whether a relay checks them, as they do for an open.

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

The carrying relay connects to each address of the list that is of kind 1, or of a kind its
operator named, and of the class it opens to, below, in any order or together, and makes the
channel as its caller at each, under the version of the channel the ask was made in. It keeps
the first at which the key delivered is the key the device named and closes the others; where
the device named none it takes the key the first to complete delivers. It tells the device the
key, that channel's hash and the fresh value the far relay sent in it. The device makes its open
over that hash and seals it, as above, to that fresh value and to the key it holds for the far
relay, or, where it holds none, to the key it was told. What the device then hands its relay is
the ask the far relay is to read, whole: the kind byte of an open, which the device writes, and
the sealed open. The carrying relay passes it on unchanged, that byte included, as the far
channel's one ask, and writes no byte of it. It checks two things first and no more: that the
byte is an open's, and that what follows is of a sealed open's one length. Anything else it
answers not admitted, and passes nothing. It passes the answer back. It is handed no label, no
signature and no tag of the open, and what it passes it opens only where a value sealed to was
its own and not the far relay's, which is said under the seal, above. If the answer joins a
circuit, the carrying relay carries the circuit's bytes between the two connections until either
closes, and then closes the other. The device cannot check what its relay tells it of the far
relay, and what that leaves is bounded: an open made over a hash is good only at the machine
that completed that channel; what the circuit then carries is sealed to the door's key, which no
relay holds; and a seal opens only under the two values the device sealed to, of which the fresh
value, and at first contact the key, are that relay's word. That last is conceded, in
Consequences.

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
  itself. Where an address is a name, the relay tries it at one of the addresses the name
  resolves to, and the bound is read on that one. The bound is read on each address of a list,
  and an address of a kind the relay does not know is one it opens nothing to. The bound is
  necessary because a relay stands on a network of its own as well as on the internet, and a
  carry is for the second: a relay carries between relays that anyone can reach, and a relay on
  an operator's own network is reached by the devices on that network. A relay's operator may
  name addresses outside the class that the relay carries to, which is how two relays on one
  machine or one network meet: in the relay's own configuration, on its machine, by address and
  port; no ask and no `host` verb sets it; and it is empty until named. A relay's operator may
  name, in the same way, a kind of address the relay carries to and what the relay reaches that
  kind by: a proxy for an onion route, an interface for an overlay. That too is in the relay's
  own configuration, on its machine, set by no ask and no `host` verb, and empty until named;
  the proof of the far relay's key is asked there as for any. This page builds no onion route
  into a relay: a relay reaches such an address through a proxy its operator runs or named. A
  kind of address for an onion service is defined by the page that builds one, as a kind is
  added, above: it takes the next number in the one numbering, its bytes are at most 512, and a
  list that holds one is written as every list is. Version 1 defines none. An overlay needs
  none: its addresses are a host and a port, which an operator already names. A device is not
  told which kinds its relay carries to: it asks, and not reached is the answer, as for any far
  relay. An operator names a kind that is a relay's address: a relay that carries opens to no
  address of kind 2, 3 or 4, a vault's or a device's, whatever its operator named. The page that
  defines a kind an operator may name states the class of address of that kind a relay opens to,
  with its reason, as this paragraph does for kind 1, and what an operator names to reach a kind
  reaches nothing on the operator's own network that the operator did not name. Until a page
  defines such a kind, the operator's setting has no kind to name. A kind an operator named
  changes where a relay opens a connection and nothing of what it passes: the far channel is
  made under the same version, and what is passed on is one open, checked by its kind and its
  length. To any other address the relay opens nothing, and where it opens to no address of a
  list it answers not reached. The registries are those RFC 6890 set up; that RFC could not be
  reached when this page was written and is cited by its name.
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
- *What a refusal looks like.* An answer is one of: joined; nobody holds that door; not
  admitted, in one form whatever the caller lacked, a seal that does not open, an ask of a kind
  not known and an ask that carries what is no list included; full, which says to try again;
  and, from a carrying relay, reached, or not reached, in one form whether the far machine did
  not answer, did not complete the channel or proved another key. A carrying relay marks the far
  relay's answer as the far relay's. No answer carries a reason beyond its kind. Only not
  reached is held to one time: not admitted is one in its form, and its timing is held to
  nothing.

The values of the waits are written beside the golden encodings.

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
There are two kinds. A ceremony's, first contact's or a vault's invite's, is under a label a
spoken code derives, admits one open and ends. A vault's door for the hour, below, admits any
number, within the reservation's own bound of places. To an open without a tag at any other
door, and at no door, a narrowed relay answers not admitted, so the answer does not say whether
a door stands.

- *Why.* A place to meet lets one who has not been met knock, and what stands behind the door
  proves itself and admits. That is the practice of a rendezvous: at an onion service's
  introduction point a client needs to know the point and its key and nothing more, and the
  service, not the point, decides whom it answers. Here the one who knocks must make the door's
  label, which takes the code or the vault's line, and what answers is the ceremony or RFC
  0005's handshake, which a relay cannot stand in for. Were a narrowed relay to ask a tag at
  such a door, a person recovering from a phrase would need a relay's key they have no device
  left to hold, and recovery would ask more of them than a phrase and a line. The relay's rule
  is not set aside by a stranger: the door is made by a holder the rule let stand.
- *Read in.* *Tor Rendezvous Specification, Version 3*, sections 3.1.1 and 3.2, as above.
- *Not built.* The door for strangers, of either kind. A label for a vault's door that only the
  vault can stand under is not designed. Practice has an answer, a key blinded for each period:
  "Any client that knows the hidden service's public identity key can derive these blinded
  signing keys for a given period", and only the service can sign under them. It is read in the
  same specification's Appendix A and in *Key Blinding for Signature Schemes*,
  `draft-irtf-cfrg-signature-key-blinding` in the `cfrg` organisation's repository of that name,
  which is a draft and no RFC. It would be a second way to make an Ed25519 key, and RFC 0006 is
  read against it before it is taken.

**What the ends prove is not changed by a relay that carries.** Read against RFC 0005, rule by
rule.

- *A transport carries bytes, and a process that holds no key answers nothing.* Each relay is
  such a process for the door's key. After the answer that joins, neither frames, seals nor
  reads what it carries, so the frames the ends exchange are the frames one relay carries.
- *The initiator holds the responder's key before it begins.* At a contact's door that key is
  the pair's derivation for the hour, and at a vault's it is the vault's, from enrolment or the
  line. No relay supplies it, and the first message is bound to it, so neither relay can answer
  as the door.
- *One who holds the responder's key can tell that the responder answers there, and no more.* A
  door's label is the public form of the key it answers under, so the relay that admits an open
  is such a one, and a relay that carries it is not: it is handed no label. What the relay that
  admits can tell, that the door answers, the answer to the open already told it. It is admitted
  to nothing: a contact's door admits the key the pair derives for the initiator and a vault's
  admits by the log, and no relay holds either.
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

**What crosses in the clear.** Between a device or a vault and its relay, standing, coming,
opening or asking to be carried, and between the two relays, on the relay's channel: the version
byte, each side's fresh value, each frame's length, and sealed bytes with their tags; and, from
a relay that does not speak the version sent, one byte that names a version. The highest version
a relay speaks crosses sealed, in its second message. The relay's key crosses sealed, to whoever
completed the exchange and to no listener, and a relay shows it to anyone who asks who it is.
The tags that let a caller stand, the far relay's key and addresses, its fresh value as a
carrying relay reports it, and the answers cross sealed in the channel. An open crosses sealed
twice on each leg, under its own seal and inside the channel that carries it, so its labels, its
signature and its tag are read by the relay that admits it and are handed to no relay that
carries it, on what the seal rests on, above; the fresh value of a seal crosses inside the
channel, and a relay that carries reads it. Then the circuit's own bytes, which are RFC 0005's:
a version byte, two fresh values, lengths and sealed bytes. No durable key is among what crosses
in the clear on either leg, and no signature. This is the row of a relay's operator for what
each relay opens and reads, and the row of the network a device is on, and of a listener between
two relays, for the rest; the threat model gains the last two with this page. The transport
beneath shows what it shows to whoever reaches it, before any frame: that something at the
address accepts the route.

**A relay keeps nothing of what it carries outward.** Principle X's zero lifetime and "holds
nothing past delivery" are the outward leg's as they are the inward one's: a relay holds the
bytes of a circuit only while it passes them, and what it knows of a carried circuit, the far
relay and the address that asked, lives in the memory of the two connections and goes when they
close. Principle VII holds it to more than not buffering: a relay writes down no far relay's key
or address, no label, and no line that sets a far relay beside the address that asked or the
time it asked. What its configuration holds of addresses outside the class it opens to, its
operator wrote there and no ask did. It counts how many circuits it has carried outward and
keeps no count for each far relay. What is to hold this is a conformance run over the
reference's relay after it has carried outward: its state directory and everything it wrote,
read whole afterwards, hold no far relay's address or key and no label, but what its operator
named in its configuration. A second run holds what the shape decides, of a relay whoever runs
it: everything a relay is handed while it carries an open, on both connections, is recorded, and
neither label of that open, its signature nor its tag is among it. Principle VII stays labelled,
held by review.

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

- *Not built.* The run. The reference has a test of what its relay holds after reservations, an
  open and a change of rule, `the_relays_state_holds_no_durable_key_after_a_run`: it holds that
  what the relay keeps in memory is keyed by the labels that stood there and by no other, and
  that its state directory holds four files, its key, its lock, its operators and its rule, the
  rule with four fields. It reads no log and nothing a relay wrote elsewhere, and no relay yet
  carries outward. The run this page asks is that test's kind, over a relay that carried, and
  reads everything the relay wrote. The second run is not built either.

**A delivery is made on every path at once, and one copy is kept.** A path is a relay the
recipient's note names, reached through a relay the device stands at: where the note's relay is
one the device stands at, the device opens the pair's door there; where it is another, the
device asks a relay it stands at to carry it there, and makes its open with the tag under the
key the note hands for that relay. A device makes a delivery on every such path at once, through
each relay it stands at to each relay the note names, with the same sealed bytes on each. A join
is not a delivery: where what answers a door is the recipient's vault, the delivery is carried
and not yet signed for. A delivery leaves the outbox when an acknowledgement comes back that a
device key in the recipient's reach note signed, and the first that holds is the answer. A
delivery's id is its envelope's own key, a public value made fresh for each envelope; a
recipient that holds a copy under that id files no second, and signs for it again. A channel
copy goes the same way to each member. An open for a circuit, to a vault or at first contact, is
asked of each relay the device stands at, at once; the first that joins is kept and the others
are closed.

No relay's answer keeps a device from the rest of its set: each path is asked whatever another
answered, and what one relay says of a far relay is said of that path only. What a device says
when a delivery does not go, each by name, naming the relay that said it and since when: a relay
it stands at is not answering, or is not the relay it knows; the far relay was not reached; the
far relay refused the open; nobody holds the door there; a relay it stands at declined to carry,
or is full. `status` shows the same for what is waiting. What is waiting stays in the outbox and
is tried again. A person none of whose relays answers sends nothing beyond their network until
one returns or they add another, which is `host relay add` and a reach note their devices sign
again, asking no one. Nothing falls back to a direct dial by itself, or to any path a setting
below opens.

- *Not built.* The carry. The reference makes a delivery on every path at once, each relay in
  the note and the device's own, by opening each itself; it keeps one copy by the envelope's key
  and takes the first acknowledgement that holds, as this page keeps; and nothing a person reads
  there names the path that worked, which this page changes.
- *What it costs.* A person who stands at S relays, sending to a person whose note names R,
  makes S times R paths, with the same sealed bytes on each; the reference, whose device stands
  at one relay, makes R. As the reference does it, the paths are raced: as soon as one door's
  answer settles the delivery, the paths still out are dropped, and a copy of theirs that lands
  anyway is dropped by its id and signed for again. A range of a share is delivered as a message
  is, so a large share sent by a person with several relays is sent on each of them until one
  path settles each range. With one relay on each side it is one path. With several, a person
  notices a large share taking more of their own line out, by up to as many times as the paths,
  for as long as the race for each range lasts. What bounds it is the size of the two sets,
  which are the two people's own, the size of a range, and that a race ends at the first answer
  that settles.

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
- *Not built.* Any of it: no relay carries outward, so no relay has a word to give.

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

**A drive kept on a host is reached at the relay its vault stands at, and by no other path.** A
vault stands at the relay its operator told it, and its line names that relay by key and
addresses. It holds a door there for each device its tenants' logs name, under the label the
pair derives for the hour, and a device opens that door, through a relay it stands at where the
relay is another, and runs RFC 0005's handshake with the vault inside. With nothing set a device
takes no other path to a vault: no direct connection, no hole punch and no TURN relay, and it
publishes its address under no label a vault derives. So a vault learns who and never where, and
a relay learns where and never who.

- *The first knock.* A device enrolling a vault by its invite meets it as first contact meets,
  at a door the invite's code derives, at the relay the invite names. A device the vault has not
  met otherwise, one recovering from a phrase or one admitted by an event the vault does not
  hold yet, opens the vault's door for the hour: a door for strangers under a label made from
  the vault's key, the relay's key and the hour, by HKDF-SHA256 with the vault's public key as
  its input, the relay's as its salt, and the ASCII bytes `kotton-vault-door` and the hour as
  eight bytes as its info, the output the seed of the label's key. Whoever holds the vault's
  line can make the label, and it tells them what the line already says, that this vault stands
  at this relay. The relay cannot make it unless it holds the line. A relay that carries a knock
  is handed no label, so one that holds the line is not shown that the device it carries for
  knocks at that vault; it is shown the relay the vault stands at, which the line names. What
  answers at the door is the vault, under its own key, by RFC 0005's handshake, which sends one
  who is not admitted nothing but the ask for its events.
- *Who names the relay.* The vault's operator names the relay the vault stands at, and the
  person names the relay their device stands at. A landlord who runs a vault and the relay it
  stands at is shown the address of the person's relay and no device's, so whether one party
  holds both who and where is decided by where the person stands and not by the landlord.
- *A vault the person runs themselves* is reached the same way, unless the person names it in
  the setting below.
- *What the relay then sees.* The relay a vault stands at carries every byte to and from it:
  volume and timing for each label for each hour. It can link a vault's hours by the one
  endpoint that holds them, and can tell that a node holding many doors at the end of many busy
  circuits is likely a vault. It cannot learn whose. A relay that holds the line knows which
  door is that vault's.
- *What it costs.* A reservation is a connection, and names one label. A vault holds a
  reservation for each device of each tenant for the hour and the one before, and one more for
  its own door; a relay's operator sizes the relay for the vaults it lets stand. A relay that is
  down takes the path to every vault that stands only there.

**A vault is infrastructure and not a device.** It connects to the relay it stands at, holds its
tenants' doors there and tries a sleeping sender's outbox there, as it does. It asks no relay to
carry, and it is not handed a recipient's relays: a vault knows whose it is, by the identity's
log, and a list of the relays its tenant's messages go to would set who beside whom at one
landlord. What waits for a recipient at another relay waits for one of the sender's devices to
wake.

**Dialling directly is the person's setting, for each device, and it is off until they say so.**
`device direct on` lets this device open a door at a relay it does not stand at by connecting to
that relay itself, with the same open; `device direct on <vault>` lets it connect to that one
vault at the vault's own address and to nothing else; `device direct off` ends either. With it
on, the device connects itself to every relay it does not stand at and asks its own to carry
nothing. The person is told what it shows before it is set: each relay this device reaches, or
that vault, sees the address the device connects from. `status` says it at every showing while
it is on. A device that stands at no relay reaches nobody beyond its network without it, and
says so, naming `host relay add` and the setting, when a person asks it to. With it on and no
relay, a device sends, and is reached only on a local network.

**Every path is available, and the one that shows nothing is the default.** No path the internet
offers between two parties is refused because it is not the default. With nothing set, no
machine the person did not choose is shown where their device is, but for what the operator of a
relay they rent puts in front of that relay or beneath it, which is the first concession's and
has its row: that is this page's first sentence, and every other row of the first table below. A
path that shows a device's address, or a relay's, to a party the person did not choose is the
person's setting, for each device, off until set. So is a path that shows a device's address to
a contact: a contact is a person the device's owner chose, and knows whose device it is, so what
the path makes is who beside where. What a setting shows, and to whom, is said before it is set,
and `status` says it at every showing for as long as it is on. Nothing moves onto such a path by
itself: no failure, no size and no delay sets one, and what does not go by the default waits, as
above. A path a relay's operator must open is the operator's setting, in the relay's own
configuration, empty until named. The network beneath a device is the person's to choose and is
no setting of Kotton's, but where Kotton must be told of it, which is a proxy, below.

What is declined is not a path. Four things asked of a design that carries everything are an
authority or a directory, and each is declined by the sentence that declines it, with the
nearest thing that keeps the bar beside it. Relays that have standing with each other are
declined under "The far relay admits the open as it admits any"; in their place is the carry,
to any machine that proves the key named. A route the protocol picks needs relays to pick from,
and a list of relays is declined by the same sentence; in its place are the network beneath,
which is the person's, and the relays they added. A topic kept at a relay, or a buffer, is a
list of who is in it or of what waits for whom, at a party that needs neither to carry, and
principles VII and X decline it; in its place a copy goes to each member from the sender's own
device, and what waits, waits at the person's own vault and in their own outbox. A relay nobody
added, found by a default or a directory, and a front the protocol picks for a relay, are
declined under "What a relay may refuse"; in their place is `host relay add`.

- *What it costs.* No relay a new person finds without being told, no route chosen for them,
  and no group larger than a sender's own line will carry: a large channel is sent once for
  each member.

**A path between two people's devices is each person's setting, for each contact, and is made
through the circuit they have.** `device direct off|10m|on <contact>` says whether this device
connects with that contact's devices, and is connected to by them, with no relay between. It has
three answers, and off is where it starts. `10m` ends by itself after ten minutes, is kept in
memory only and ends with a restart, so nothing of it is written down. `on` stands until the
person sets it off. Before either is set the person is told what it shows: that contact's
devices see the address this device connects from, each time it does, and a contact who keeps it
holds where this device has been; and the network this device is on sees their devices'
addresses. `status` says it at every showing while it is open, with the minutes left. Where a
standing door is set on a local network (RFC 0009), `on` says before it is set that the door
will answer that contact there. The setting does nothing until a device of the contact's has
`10m` or `on` for this person, by that person's own act at that device. No one opens it for
another, and a device is told only that no device of the contact's has the path open, and never
which answer the contact gave. A person's own devices take the same setting, naming the device,
off until set and set at each: the network each is on is shown the other's address. That form
waits for the door two of a person's own devices meet at, which is under Left open.

The circuit comes first and stays. The two devices meet as they do with nothing set, at the
pair's door, through the relays they stand at. A device makes the requests below only where its
own setting is open for that contact. Inside the circuit, in the pair's channel, the device that
opened it, which is the channel's initiator and the one side that asks there (RFC 0005), makes a
first request that carries no address and asks one thing, whether the path is open. The answer,
after the one byte every answer begins with, says open or not open, and carries the answering
device's addresses only where it says open. The device that answers asks a relay what address it
is seen at only on a first request, and only where its own setting is open for that contact;
otherwise it answers not open and asks no relay. Only after an answer that says open does the
initiator ask a relay what address it is seen at, below, so no relay is told of an attempt that
could not be made; and only then does it make a second request, which carries its own addresses.
The answer to the second request is the one byte every answer begins with, and nothing more. So
a device shows its address to no device that has the path off. The addresses a device gives are
each one that a relay it stands at sees it at, and no address it holds on the network it is on,
which is not what the person was told is shown.

What a device does with the addresses it is handed is bounded, and each bound is stated with
what it rests on. It tries only an address of kind 4, below, of the class reached from anywhere
that "To where" names, and never one on its own network or on its own machine: such an address
would be a door RFC 0009 has not opened. It tries at most the 8 a list holds, since a list holds
no more. To each it sends RFC 0005's first message, under the keys the pair derives for the
hour, and nothing else before the handshake completes, at most 5 times to each address and
within 10 seconds of the answer to its second request, so that what a handed address is sent is
small, sealed and soon over. The initiator on the direct path is the device that opened the
circuit, and the handshake that completes is the one it began; the other device sends a first
message of its own, of the same form and under the same keys and bounds, toward the initiator's
addresses, so that the network it is on lets the initiator's through, and that message is
answered by nobody. A path that connects is used once RFC 0005's handshake has proved, on it,
the keys the pair derives for the hour. Where none connects they stay on the circuit, which is
not a fallback to be found: it is the path already made, at relays the two people added. What
the standing answer would have moved then goes by the circuit, as with nothing set; a share that
named this path is not sent by another (RFC 0003). A device tries where a share names this path
(RFC 0003), and otherwise where what it has to hand that contact is more than one frame of the
pair's channel holds; it does not try for a message. Size chooses the use of a path a person
already set, and never sets one.

No server of anyone else's takes part. A device learns the address it is seen at from a relay it
stands at, which is handed that address already, and what the relay says of an address it says
under its key. The device makes an ask of a kind of its own, its kind byte first as any ask's
is, in a channel, under a tag that lets it stand; the ask carries a value of 32 bytes the device
drew for it. A path through a network that rewrites addresses is made of datagrams, so the
device then sends datagrams that bear that value and nothing else, to the address its channel is
connected to, at the same port; nothing is added to a relay's line or its list for it. The relay
holds the ask at most 10 seconds and gives its one answer in the channel, when the first such
datagram arrives or at 10 seconds: the address the connection came from and, where a datagram
that bears the value arrived, the address and port the first such datagram came from. A relay
sends no datagram to anyone, passes none on, and carries none. A relay whose rule is anyone
reads no tag and answers this ask for nobody. No relay carries this ask to another: a relay that
carries passes on an open and nothing else. The value crosses its datagram in the clear, once,
so that the datagram the relay took was the device's rests on nobody else having sent that value
first; what the relay then says of it crosses sealed. A device gives the address a datagram came
from only where its host is the host the relay saw the channel's connection come from, which the
device made itself and the relay says under its key; where the two differ it gives no address
from that relay. So a value sent on from elsewhere obtains nothing, and one sent from the same
host is sent by the network the device is on, which is already shown the contact's devices'
addresses while the path is open. A network that sends datagrams out from another address than
its streams makes no direct path through that relay. No address of a device is published under
any label, in any note or at any relay: the addresses cross sealed in the pair's channel, for
one attempt, and neither side keeps the other's after it.

On the wire this is two kinds of request inside a channel RFC 0005's handshake makes, the
pair's or, between a person's own devices, theirs; one kind of ask of a relay; and one kind of
address. Kind 4, in the one numbering of kinds, is a device's address for one attempt at a
direct path, reached by datagrams: one byte for the form of the host, 1 for an IPv4 address and
2 for an IPv6 address, as kind 1 has them, and never a name; the port; and the host. An answer
that says open, and the second request, each carry a list of them, written as every list is:
one byte of count, ascending, none twice, at most 8. Kind 4 is written there and nowhere else.
A reader that knows kind 4 and meets it anywhere else passes it over and keeps it, as an
address of the other kind is passed over under a relay's key, and connects to it never. For a
reader that knows it, an address of kind 4 written any other way is no address and its list no
list, and a length of zero is not allowed to it. Version 1 defines two kinds and stays so:
kinds 3 and 4 are defined by the version that adds them. Each request and the ask is added as
VERSIONING.md has a request added, and a reader of version 1 passes over an address of kind 4
and keeps it. A device that does not know a request answers not known (RFC 0005), at a
contact's door and between a person's own devices alike; a device that has not opened the path
answers not open; and a relay that does not know the ask answers not admitted. On any of the
three the two devices stay on the circuit, and the person is told that the path is not open
there.

- *What it shows, and whose.* With nothing set no party holds who beside where but one
  landlord who runs both a person's relay and their vault. With this set, a contact holds
  both: they know the person and are shown the device's address. It is in the hands of a
  person the device's owner chose and set this for, each side owns its copy (principle V), and
  it is at no operator, so principle VII is not reached. One address shown once is an
  observation; the standing answer is a history of where a device has been, in a contact's
  hands. That is why the timed answer exists and is the one a share opens: a person who wants
  the path for one file is not asked for the second to get the first.
- *Not built.* Any of it. It follows the first release, and RFC 0003 marks each verb.

**What must arrive in time rides a stream, and datagrams ride a direct path.** A call, or
anything else where a late byte is worth less than a lost one, rides a circuit's stream with
nothing set. It works wherever a stream does, on every network the default runs over, and on a
network that loses packets a person notices it as delay, since a stream waits for what was lost.
Beyond a device's own network, datagrams of what must arrive in time are carried on a direct
path a person set, the one above, between two people's devices or between a person's own, and on
no other; on a local network a door's datagrams are RFC 0009's. Each is sealed under the keys
RFC 0005's handshake made for that path, and how is RFC 0005's to say when one is built; the
handshake's frames do not change. A person who wants a call without that delay sets the path,
and is told what it shows as for any use of it. A call among more than two is each pair's path,
as a channel copy goes to each member: nothing mixes and nothing forwards. A vault a device is
set to dial keeps QUIC and gains a stream, below, and no datagram is carried to it but QUIC's
own.

- *Not built.* Datagrams on a direct path, which follow the first release with the path. What
  must arrive in time is not in the test of the release.

**A device may be told of a proxy, and reaches a vault it dials by a stream.** `device proxy
<address>` names a SOCKS or an HTTP proxy for this device's connections beyond its own network:
the leg to each relay it stands at, and what `device direct` dials, a relay or a vault. `device
proxy off` names none, and none is named until the person names one. The proxy's address is this
device's own setting and is written for no other machine, so it is not an address this protocol
writes, and its form is the CLI's. It is the person's setting, for each device. Before it is set
the person is told what it shows: the proxy is handed the address this device connects from
beside the name or address of each machine the device reaches through it, with times and sizes,
and nothing it can read of what is sealed; and each of those machines is handed the proxy's
address and not the device's. `status` says it at every showing. A proxy that asks a name and a
password is given them from the device's own settings, and nothing of either crosses to a relay.
While a proxy is named the device resolves no name but the proxy's own, and hands each relay's
or vault's name to the proxy as a name; a form of proxy that takes no name is used only with
literal addresses. What the device says to the proxy is not read by the network the device is on
where the proxy is on the device itself or is reached sealed; otherwise that network reads the
name or address of each machine the device asks the proxy for, and the name and password where
the proxy takes them in the clear, and the person is told which before the setting is set. While
a proxy is named the device opens no connection beyond its own network but through it: a setting
that needs a path the proxy does not carry, a direct path between two people's devices among
them, says so and does nothing, and does not go round the proxy. A device set to dial a vault
reaches it by QUIC where datagrams pass and, where they do not, a proxy or an onion route among
the cases, by the stream RFC 0005 names; the handshake inside is the same, and the vault is
shown no more by the one than by the other. The stream has an address of its own in the vault's
line. Kind 3, in the one numbering of kinds, is a vault's own address reached by a stream: its
bytes are kind 1's, field for field, a name under the same rule. It is a kind of its own because
kind 1 is a relay's address, and under a vault's key a reader of version 1 passes an address of
kind 1 over; so it passes over kind 3 and keeps it, and a vault's list holds kind 2, kind 3 or
both, in the one writing. Kind 3 is written in a vault's line and nowhere else: a reader that
knows it and meets it anywhere else passes it over and keeps it, and connects to it never. For a
reader that knows it, an address of kind 3 written any other way is no address and its list no
list, and a length of zero is not allowed to it. Where the stream is a WebSocket its route is
fixed by RFC 0005 and is not in the address. A vault whose line gives no address of kind 3 is
dialled by QUIC alone, and a device that cannot reach it so says which.

- *What it shows, and whose.* A proxy is a party the person named, and holds a record only as
  that party keeps one. With `device direct on` through a proxy, no relay a person rents is
  handed where they reach, and each far relay is handed the proxy's address: it is a way back
  from the first concession, in Consequences.
- *Not built.* The setting and the stream. Neither changes a byte a relay or a vault reads, and
  each follows the first release.

**What each party holds, what it could become, and whose.** Over months, under this page, with
nothing set; what a setting adds is the second table. The question of each row is the one this
project asks of any surface: does what is held there compose into a record, and whose would it
be?

| Party | Is handed | Of that, what lasts | What it could compose, and whose |
|---|---|---|---|
| A relay the person runs, that their device stands at | the address the device connects from; the doors it holds, by label and hour; of what arrives, the address of the relay that carried it and the two labels of each open it admits, for their hour; of what the device sends to a door at another relay, that relay's key and addresses, when and how much, a sealed open and the kind of its answer, and nothing that names a door there | addresses and relays' keys | the person's own record of where they reach and are reached from. They hold it; they can be asked for it, and nobody else can be asked instead |
| A relay the person rents, that their device stands at; each such relay in a set | what the row above is handed, and which of the relay's keys made each tag. No content, no identity and no key of the person's arrives, and nothing that names a door at another relay | the device's address for as long as its network keeps it; the far relays' addresses and keys; nothing else outlasts its hour | if its operator keeps what passes: one address beside the relays it reaches and is reached from, over time, and how often and how much to each, at a party the person chose and leaves asking no one. It is handed nothing that names a door at a far relay; what is left to tell doors by is times, sizes, the kind of each answer and which far relays are opened together, since a delivery opens every relay of a note at once. That no label is handed rests, for an open it carries, on its own word for the far relay's fresh value, and at first contact for the key too (concession 7). Whether it is kept is the operator's doing and not this page's. An identity only where one landlord runs the person's vault too |
| A contact's relay; each relay a contact stands at | the address of each relay that carried for the sender, which is every relay the sender stands at, within one hour's labels; the two labels for their hour, when and how much; the address the door's holder connects from | those relays' addresses, and that they are one set: they arrive together, within one hour's labels | the sender's set of relays, seen together each hour. Where every relay in it carries many, a crowd; where any one of them carries that person alone, or no one else stands at the same set, that person, the same at every relay their contacts stand at. Nothing of where a device is |
| A contact's vault | the pair's key for the hour, and sealed bytes | nothing | nothing; it is handed no address of the sender or of any relay of the sender's |
| The person's own vault | who, by the log; when its tenant's devices are awake, and how much they write | the log | no address: it is handed no device's, and no relay's but those it stands at |
| The relay a vault stands at | every byte to and from the vault, by label and hour; the address of each relay that carries to it | those relays' addresses; the vault's endpoint | a vault-shaped node beside the relays that reach it; the vault's key, where it holds the vault's line; not a person, unless one landlord runs the vault too |
| One who holds a vault's line and stands at the relay that vault stands at | when a first knock is made at that vault | the vault's key | that vault; no person and no address |
| One landlord running a relay a person stands at and their vault | the second row and the person's own vault's, together | the identity, and the relays it reaches | who the person is beside which relays they reach and are reached from, and when |
| The network a device is on | one remote address at a time for each relay the device stands at, one of those the relay's line names; when and how much, and how many connections the device holds there, one for each door it stands at, a number that follows its contacts | those addresses | nothing of whom the person reaches |
| A listener between two relays | the two relays' addresses, when and how much | both addresses | where each relay carries one person, that those two people's relays speak |
| What a relay's operator put in front of a relay or beneath it, a content network among them | the address of every device that stands at that relay, when and how much, and the same at every relay it stands in front of | those addresses | who stands at which relay and from where, at a party no person there chose and no person there can see; inside the first concession |

With a setting on, what it adds, and to whom:

| Party | Is handed | Of that, what lasts | What it could compose, and whose |
|---|---|---|---|
| A contact a device is set to reach directly, and each device of theirs that has the path open | the address this device connects from, each time it connects on that path, when and how much | what they keep | where a named person's device has been, for ten minutes or for as long as the setting stood; in the hands of a person its owner chose and set this for, who owns their copy (principle V); at no operator |
| The network a device is on, while that path is open | the addresses of the contact's devices it connects with, and the datagrams between | those addresses | that this device speaks with those addresses; whom, where an address stands for a person |
| A relay a device stands at, while that path is open | that the device asked what address it is seen at, and when; datagrams from it that bear a value used once | nothing the rows above do not hold | that a direct path was tried and when; by that time beside the carries it made, toward which far relay; no door and no identity |
| A proxy a person named | the address the device connects from beside the name or address of each machine it reaches through it, when and how much, and how many connections the device holds; of what crosses, what the network a device is on is shown | both addresses | one address beside the relays that device stands at and, with `device direct on`, each far relay and vault it reaches: a record at a party the person named and replaces asking no one |
| A relay or a vault reached through a proxy | the proxy's address in place of the device's | that address | what its own row says, of the proxy's address |
| A relay that carries to a kind of address its operator named | the far relay's address of that kind, as it is handed any far relay's | that address and the far relay's key | what its own row says |
| A relay reached at an onion service's address | no address of the relay that carried | nothing | nothing of who reaches it |

Each party holds something lasting only as an address or a relay's key. The join keys the design
removes are two: the device's address at every relay the person did not choose, and, at a relay
that carries, the door's label, which is the same at every open of a door for its hour. What it
leaves is at relays the person did choose: a relay a device stands at is handed both the
device's address and the far relays it carries to, and that relay's address is handed to every
relay a contact stands at, which the contact chose. A person who runs the relay holds both
themselves. A person who rents it has chosen who is handed them, and changes that by removing
the relay, running one, or choosing the network beneath, asking no one. Each is stated in
Consequences.

**The threat model says of each party what this table says.** For each party that carries, keeps
or stands on the path of a person's things, the threat model states three things: what it is
handed, which of that lasts, and what it could compose and whose. It has a row for every party
in the table, the network a device is on and a listener between two relays among them, and it
says that a relay's operator can tell a vault by its shape. A row states what holds by this
page, and, until the reference holds it, what is true today, in the idiom the page already has
for a design not yet built.

- *Why.* What this page keeps apart is identity from address: a vault holds who and is handed no
  address, a relay is handed an address and holds no identity, and that ends where one landlord
  runs both. It does not keep where a device is apart from where it reaches: a relay a device
  stands at is handed both. A design is stated by what each party is handed, and by what it does
  not remove. "Privacy partitioning aims to separate *who* someone is from *what* they do", and
  of the timing and size of what a party carries, the same document says: "Although privacy
  partitioning does not obviate such attacks, it does increase the cost necessary to carry them
  out in practice." A row that left out a party on the path, or what a party can tell from shape
  and timing, would state the design as stronger than it is, and a person choosing where to
  stand would choose on it.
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
  relay that carried for it. A vault's landlord is no longer handed the address a device
  connects from. A relay a device stands at is handed what it was not: each relay that device
  reaches, when and how much, and of each open it carries there a sealed frame that names no
  door; and in place of the devices that deliver to its person, the relays that carry for them.
  A landlord who runs that relay and the person's vault holds which relays an identity reaches
  and is reached from. A relay's operator can tell a vault by its shape. The threat model's rows
  are corrected in this pull request.
- **Where a record of a person's reach can form is the person's to decide, and a relay they run
  makes it theirs.** A person adds the relays they use. At a relay they run, the record of where
  they reach is on their own machine: they can be asked for it, and nobody else can be asked
  instead. At a relay they rent, content and identity never arrive; what passes is routing, at a
  party they chose and leave asking no one. What a person's own relays are handed then turns on
  that person's choices. What is handed about a relay they stand at, its address, goes to the
  relays their contacts chose.
- **Nine concessions, each with its way back, on the concessions page in this pull request.**
  (1) A relay a person rents and stands at is handed which relays that person's device reaches,
  with times and sizes, beside the address the device connects from: no content and no identity.
  What lasts of it is the device's address and the far relays' addresses and keys. If its
  operator keeps it, it is a record at that operator, and principle VII is held there by that
  operator and by the person's choices, and by nothing in the shape. The ways back ask no one,
  and each changes a cell of the table: remove the relay from the set, having added another, and
  that relay is handed nothing more; run a relay and stand at it alone, and the row is the first
  and not the second; put a network of their own choosing beneath, and the address the relay is
  handed is that network's. Adding a relay is not by itself a way back: the relay added is
  handed the second row too. What it is not handed is anything that names a door: an open it
  carries is sealed to the far relay, on what (7) concedes. Times, sizes, the kind of each
  answer and which far relays are opened together stay, and a relay may judge from them how many
  doors a device reaches; padding and timing across relays are not designed. A relay cannot
  carry to a relay it is not told of, so the way back for the far relays' addresses is not in
  the carry: it is to run the relay, or to set the device to dial directly over a network of the
  person's own choosing beneath, so that no relay they rent is handed where they reach and each
  far relay is handed that network's address. This protocol builds no hop of its own for it; the
  setting that names a proxy is how a device is told of one. What a rented relay's operator puts
  in front of the relay or beneath it, a content network among them, is handed the same
  addresses, times and sizes, and the same at every relay it stands in front of; the protocol
  cannot show a person what stands there, since nothing a relay sends says what carried it, and
  it is part of what renting concedes. Each ask to be carried is of one length, as each open it
  carries is. This is what a person has with one rented relay and no more said, and `status`
  says it. (2) A relay one person alone stands at is that person's address at every relay their
  contacts stand at: one lasting address, the relay's and no device's, and where the relay is
  kept at home, the home's. The way back is to stand at a relay others stand at too, which asks
  whoever runs it, and to remove the relay they stand at alone: a delivery goes by every relay a
  person stands at, so a relay kept is a relay still handed on. (3) Those admitted to a relay
  share a key, so one person is removed by a key rotated for all; the seam is a token of
  admission that cannot be linked, which is not designed. (4) A vault's door for the hour is a
  label whoever holds the vault's line can make, so a relay admits to it any such holder its
  rule lets stand; the seam is a label only the vault can stand under, a key blinded for each
  hour, which is not designed. (5) A relay that answers only at an address that is not reached
  from anywhere, an onion route's among them, is carried to only by a relay whose operator named
  that kind of address, so its person is reached there by some contacts and not by others; the
  way back is to add another relay to be reached at, and what is not built is a kind of address
  for an onion service and a relay that carries to one, until which such a relay is carried to
  by no other. And a device set to dial a vault directly reaches it by QUIC, which is datagrams,
  so that setting is not used over an onion route; the seam is the stream to a vault, above,
  which is not built. (6) The network a device is on is shown how many doors the device holds, a
  count that follows its contacts; the seam is a reservation that carries many labels on one
  connection, which is not built. (7) A carried open is sealed under a fresh value of the far
  relay that the relay carrying it reports. Reported truly, nothing a carrying relay kept is
  opened by the far relay's key, should that key later be taken. Reported otherwise, the far
  relay refused that open, and the relay that reported would read that open's two labels with
  that key; and at first contact, where a device holds no key for the far relay, it seals to the
  key its relay reports. The seam is a channel of the device's own to the far relay, made
  through the relay that carries, in which the far relay proves its fresh value to the device;
  it costs an exchange more on every open and is not built. (8) A contact a person set a device
  to reach directly is shown where that device connects from: each device of theirs that has the
  path open, each time it connects, for ten minutes or until the setting is turned off. The
  contact knows whose device it is: kept, it is where a named person's device has been. The
  network the device is on sees the addresses of the contact's devices. The way back is to turn
  the setting off for that contact, asking no one, or to put a tunnel that carries the whole
  machine beneath, so the address shown is that tunnel's; what they were shown they keep. (9) A
  proxy a person named is handed where their device is beside what it reaches through it: the
  name or address of each machine, times and sizes; of what crosses, a version byte, fresh
  values, lengths and sealed bytes, and nothing it can read of what is sealed; and, with `device
  direct on`, which relays the device reaches, as a rented relay is handed. The way back is to
  name another, or none, asking no one.
- **`status` names each relay a person has, what is held there, and which relay said what.** Of
  a relay the person operates it says the record of where they reach is on their own machine. Of
  a relay they rent it says that where the device is and which relays it reaches are held there,
  and that no content and no identity are. Of what is waiting it says which relay said what of
  which far relay, and since when; of a delivery, which path was signed for.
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
  between a device and its vault, so a large drive moves at the speed of the slowest relay on
  the way; the way back is the person's setting. A message that does not go says which relay did
  not reach the far one and not why. A person removed from a relay is removed by a key rotated
  for everyone there. A call, with nothing set, rides a stream, and on a network that loses
  packets it is delayed where a product that sends media through its provider's server is not;
  the way to a call without that delay is the setting that shows a contact where the device is.
  That is the one place where the default is noticed for what it is, and it is said here. A
  person at a relay whose rule is anyone has no direct path through that relay, since it answers
  the ask for an address for nobody. Nothing else differs from a product that connects to its
  provider.
- **A second pattern, beside RFC 0005's.** The relay's channel is not the handshake that admits
  a device: it has no static key on the caller's side and admits nobody. It exists so that a
  relay's key is proved without a signature and what is asked of a relay crosses sealed, on a
  hop whose transport adds no confidentiality of its own. The seal of an open is a third, one
  message of the same framework under the same hash; it admits nobody either, and exists so that
  a relay that carries an open is handed no label.
- **A vault's door for the hour is a label whoever holds the vault's line can make,** and a
  relay admits to it any holder its rule lets stand. What answers a knock is proved by the
  vault's key and nothing else, so a knock not answered under that key is made again. A label
  only the vault can stand under is the seam, above.
- **A hosted vault that cannot hold a connection open to a relay** cannot stand at one, and is
  then reached only by a device its person set to dial it. What such a vault does instead is the
  adapter's RFC's to say.
- **A path that is not the default has a standing, and a person is told what it shows.** RFC
  0003 gains `device direct off|10m|on <contact>`, `device proxy`, the path a share is made by,
  and what `status` says of each, every one of them following the first release. RFC 0005's
  sentence on the stream to a vault is corrected, the threat model gains a section for a contact
  reached directly and one for a proxy, and the concessions page its rows. A door on a local
  network is RFC 0009's.
- **RFC 0003 is amended in this pull request:** `host relay add|remove` in place of
  `set|clear`, with its row in the table of renamed verbs, `contact pair` and `contact join`,
  `device direct`, what `host relay invite` hands, `status`, the test of the release, in which
  each person stays at their own relay, and the tag's conditions, which gain this page. RFC
  0005's sentences on the path, RFC 0002's on which transport reaches a drive, and RFC 0001's
  row for the relay are corrected.
- **An address says its kind and a relay answers what it does not know, from the first tag.** A
  kind of address, a second address under a relay's key and a kind of ask can each be added
  after the tag without a second form of note or a new version of the channel: a reader that
  does not know a kind keeps it and passes it on, and a relay that does not know an ask refuses
  it as it refuses anything. A version of the channel after the first is met by a caller that is
  told which to try, and a channel held below what both sides speak is closed. A vault's own
  address is written as a relay's is, in a kind of its own. RFC 0005 gains, in this pull
  request, what a side answers inside a channel its handshake makes to a request of a kind it
  does not know, and RFC 0003 its line for a relay's addresses.
- **Built in what order.** The wire carries the whole of this page from the first tag: a list of
  relays in a note, each with its list of addresses, an address that says its kind, the answer
  to a version, the carry, the seal of an open, and a delivery's id. The reference may build
  the smallest set first, one relay stood at. Of the settings, the first release builds `device
  direct on` and `device direct on <vault>`; the others follow it. A device at a rented relay
  reaches across relays by the carry as a device at its person's own does.
- **An open is sealed from the first tag.** The seal is how an open is made, so it is the first
  version's shape: the channel's version is 1 with it, no open is made unsealed under any
  version, and no relay reads one. A relay that carries is handed which relay and nothing that
  names a door. On that surface this page does what the design read under Prior art does, which
  seals a sender's command to the destination router, short of what (7) concedes; on which
  relays are handed which addresses the two were already the same. What stays conceded is in the
  concessions above: a relay a device stands at is handed the far relays it carries to, with
  times and sizes; the relay that admits an open is handed its two labels and the address of the
  relay that carried it; and a relay one person alone stands at is that person's address at
  every relay their contacts stand at.
- **Left open,** each a follow-up and not a reason to wait: whether a person may say which relay
  of a set carries what; whether the far relay's answer to a carried open is sealed to the
  device, so that a relay that carries reads whether it joined and nothing else; a channel of
  the device's own to the far relay through the relay that carries; relays that prove themselves
  to each other, which this page sets aside for the reason given; the door two of a person's own
  devices meet at, at the relays they stand at, for which the own-device form of `device direct`
  waits; a circuit in which a relay passes datagrams between two legs, so that a call has the
  default's property with no delay from a stream, which has a relay pass datagrams and lets it
  tell a call from everything else it carries, and so is a row and a page of its own; a second
  hop that a person names from the relays they added, so that no one relay holds both where they
  are and where they reach; a request the sender's device makes in the pair's channel that the
  recipient's person answers at the moment, in place of a path opened beforehand; whether one
  note sets an address reached from anywhere beside one that is not, under one key, which tells
  whoever holds the note that the two are one relay and is the person's to decide when they add
  the relay by its line; the resolver a proxy asks for a name, a party that has no row yet;
  reaching someone new without a spoken code;
  what a vault that holds doors learns, and removing a contact (#66); padding and timing across
  relays, which the threat model names as not covered; a label for a vault's door that only the
  vault can stand under; a vault standing at more than one relay; a reservation that carries
  many labels on one connection; whether the tag at an open guards anything the door's label
  does not; how a holder shows it still stands on a channel that is idle; a person's relay for
  each person on a machine two people share; the resolver a carrying relay asks for a far
  relay's name, a party that has no row yet; the bytes of the asks and answers, which the golden
  encodings fix; whether a relay says, inside a channel's answer, the address it announces,
  which the signed answer carried; a token of admission that cannot be linked, in place of a key
  shared by those admitted.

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
  and its seal, the ask to be carried, a reservation and the ask to come, their answers, and the
  waits; a note's list of relays is as it is, and each entry's addresses are a list. The golden
  encodings carry an address of kind 1 in each form of host, and one of kind 2; a note's entry
  for a relay with two addresses, and the tag of an ask to be carried over the same list; an
  entry that holds an address of a kind not known, one of them of no length, read, kept and
  written back as the same bytes, under a signature that verifies; each list that is no list:
  out of order, with a repeat, of none, of nine, with an address of 513 bytes, with kind 0, with
  lengths past its end, and with a kind-1 address that has a port of 0, a name in upper case, a
  name with an underscore, a name whose last label is all digits or an IPv4-mapped address; an
  ask to be carried, at its one length, naming one address and naming eight; the one byte a
  relay answers a version with; a second message with its payload; an open as an ask, its kind
  byte before its seal; and an ask of a kind not known with its answer, not admitted. That a
  relay carries no datagram adds no byte, and no encoding holds it. The golden encodings carry
  the seal with fixed values: a channel, an open sealed over it, and the same sealed open
  refused under another channel's hash, another fresh value of the relay, another relay's key
  and one bit changed. In this pull request: the threat model's rows for a vault's landlord, a
  relay's operator, one landlord running both, a contact and what the model does not cover, with
  rows for the network a device is on and a listener between two relays;
  `design/concessions.md`, with its rows; RFC 0003, RFC 0005, RFC 0002 and RFC 0001 as
  Consequences says. RFC 0006 is not changed: a relay's key, a label and the signature of an
  open are a key and a signature by its rule. The processes page's row for the relay changes
  when the system does. It ships in the minor version that names this RFC.
- `kotton-protocol`, following the first release: kinds 3 and 4 of address, the request that
  asks whether a path is open and the one that carries a device's addresses, with their answers,
  and the ask to be told the address a caller is seen at with its answer, as types and golden
  encodings.
- `kotton-relay`, following the first release: a kind of address its operator named and what
  reaches it, in its configuration and set by no ask; the ask to be told the address a caller is
  seen at, answered once in the channel, with the datagrams it hears and never sends.
- `kotton-relay`: the relay's channel on one route for every ask, a reservation and a holder's
  coming among them, and a key that signs nothing; the byte it answers a version with, the
  highest version it speaks in its second message, and not admitted to an ask of a kind it does
  not know; a far channel made under the version of the channel that asked, and under no other;
  a list checked, each address of it tried and one kept; what it carries passed on only where it
  is an open's kind and length; no datagram passed between two connections; the class of address
  it opens to, and the one time of its answer not reached; an open good for one channel, sealed
  to the relay that admits it, whose fresh value is kept until the ask is read and no longer; a
  rule that tells one who stands from one who opens; a door for strangers; the first connection
  a relay opens, one open carried for one who stands at it, with its bounds and its answers;
  nothing written of what it carries outward, and the conformance run that reads everything it
  wrote after it has carried. Done when it includes a run with two relays, each named in the
  other's configuration where they share a machine or a network, in which the far relay records
  the carrying relay's address and no device's, and nothing the carrying relay read holds a
  label, the signature or the tag of the open it carried. And the conformance run passes.
- `kotton`: a person's relays as a set, each with its list of addresses, kept and handed on as
  written; a version answered by a relay tried within what the build accepts, and said by name
  otherwise; a channel closed where the relay's second message names a later version both speak;
  a list written in its one writing and checked when read; a delivery on every path at once, its
  id the envelope's key; a device's delivery, first contact and path to a vault through a relay
  it stands at; every open sealed to the relay that admits it; each failure said by name, a far
  relay's as the word of the relay that carried; a vault's door for the hour, and no address
  published for a vault; the setting to dial directly; the reach note handing the key that
  opens. Following the first release: the path between two people's devices, with its three
  answers and its request in the pair's channel; the proxy; the stream to a vault a device is
  set to dial; datagrams on a direct path. Done when it includes the same run, in which the
  device holds one remote address for each relay it stands at, and the test of the release as
  amended; and, following it, when a device stands at two relays, a run in which a delivery goes
  by both and the recipient files one copy.
- `kotton-vault`: its door for the hour; its line names the relay it stands at, by key and
  addresses, and the vault's own addresses in kind 2 where it gives any; it asks no relay to
  carry; an open it makes is sealed as a device's is.
- `kotton-vault`, following the first release: its line gives the vault's own address reached
  by a stream, in kind 3.
- `kotton-cli`: `host relay add|remove`, a line that prints each address of a relay, `contact
  pair` shows the relay beside the code, `contact join --relay`, `device direct`, and `status`
  names each relay, what is held there, which relay said what of which far relay and since when,
  of a delivery which path was signed for, the setting and each failure. Following the first
  release: `device direct off|10m|on <contact>` and `device proxy`, each saying what it shows
  before it is set and at `status`.
- `kotton-dist`: the test of the release, with each person at their own relay.
- `kotton-gateway`, `kotton-portal`: nothing.
