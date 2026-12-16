# 0005: One handshake admits a device, by the identity's log

## Context

RFC 0002 decided that every connection a device opens to a drive or to another device begins
with a handshake under both keys, defined by the protocol and run the same way over every
transport: an ephemeral exchange keys the channel first, and no durable key crosses outside it.
It left the handshake to be written, and said that until it exists the QUIC path keeps its
mutual TLS. This is that page.

The reference reaches a drive over QUIC with TLS 1.3. Each side presents a certificate whose key
is its own, and the other checks that key against a list. Three things about that are not what
RFC 0002 decided, or not what the principles ask.

- **Identity rides the transport.** A drive reached over a relay's circuit, a link that is not
  QUIC, or a host that ends TLS itself has to carry TLS inside the connection to say who it is.
  And TLS 1.3 shows a server's certificate to whoever connects, so a stranger who finds a
  vault's address learns its durable key.
- **A drive admits a device by a row.** At enrolment a vault keeps one row, for the device that
  enrolled it. Every other device is introduced afterwards by a signed message from the device
  that holds the identity's key, sent once to each drive that exists at that moment and ordered
  by the sender's clock. A drive enrolled later is never told of the devices that already exist.
  A drive that was unreachable when a device was withdrawn is never told again, and the
  withdrawn device keeps its door there (the reference's #64). The identity's key log, which the
  vault already holds, could not have told it: its events carry the identity's keys and its
  recovery, and name no device.
- **The key a device presents is the machine's.** There is one per machine, for every person who
  uses it, and it is shown to every vault. A vault that serves two people who share a machine
  can join them by it.

The path a connection takes is a fourth matter and is not decided here. A device dials a vault's
address before it tries a relay's circuit, so a vault sees the address a device connects from.
The path is RFC 0007's.

## Decision

**One handshake, the same over every transport.** It is the Noise Protocol Framework's XK
pattern (revision 34), `Noise_XK_25519_ChaChaPoly_SHA256`. The side that opens the connection is
the initiator. A side's static key is the Montgomery form of its Ed25519 key, the form a pair
handle is already derived from, or at a contact's door the key the pair derives for the hour.
The initiator holds the responder's key before it begins, from enrolment for a drive, or from
the line printed beside a recovery phrase where it holds no more than the phrase, from pairing
or the identity's log for a device, and from the pair's own derivation for a contact's door, and
the pattern never sends it.

```text
initiator                                   responder
0. -> the version, one byte
1. -> e, es
2.                                          <- e, ee
3. -> s, se      payload: the identity the initiator acts for, or none, the latest
                 event of that identity's log it holds, or none, and the versions
                 it speaks, padded to one length
```

A connection begins with one byte, the handshake's version, which is 1, and the prologue is the
ASCII bytes `kotton-handshake-` followed by that byte, so the version is bound into the
handshake's hash, under which every message is sealed. An initiator opens with the latest
version it speaks, and with an earlier one only after that went unanswered. Each handshake
message is one frame, its length first as two bytes, most significant first. A responder that
does not speak the version, or holds no key the first message opens under, reads that one frame
and closes, and says nothing either way; one that holds several keys tries each. A responder
waits 10 seconds, counted from when it accepts the connection, for the version byte and the
whole of the first frame, and closes on a connection that has not sent them by then, having
written nothing. The wait is for the first frame alone, and this page sets none on any later
frame. It is one value at every responder, and it is written beside the golden encodings. Either
side closes if an exchange yields all zeros, which is what refuses a key of low order. After the
third message the channel is Noise's transport: frames of at most 65535 bytes, each sealed, read
in the order sent. The responder's first frame, to any initiator that completed the handshake,
states the versions it speaks, and a side that finds both speak a later version than the one in
use closes. Nothing is resumed, so every connection meets the admitted set as it stands.

Neither side signs anything. The pattern itself shows each side that the other holds the static
key it claims: the responder's by the first exchange, the initiator's by the last. The responder
takes the initiator's Ed25519 key to be the one, among the keys it admits there, whose
Montgomery form is the static key the pattern delivered. A signature over the exchange would add
only a proof a third party could check that the two had met, which is a record this design does
not want made.

**What the handshake gives, and to whom.** To one who connects without the responder's key, and
has not recorded a first message sent to it, a responder sends no byte of this protocol: not its
key, and nothing that says the protocol is spoken there. Every such refusal is the same, one
frame read, or the wait run out, and the connection closed. What the transport beneath has shown
by then is said with what crosses in the clear. A listener on the path sees the version byte and
the lengths of three frames, which is enough to guess the protocol and says nothing of who. One
who holds the responder's key, or has such a recording, can tell that the responder answers
there, and no more. The initiator's key is shown only to the responder it named, never to one
standing between, active or passive. A key stolen later opens no recorded connection. And one
who steals a side's key can answer as that side, and not as the other to it.

**What crosses in the clear** is the version byte, each side's ephemeral public value, each
frame's length, and sealed bytes with their tags. No durable key is among them, and no
signature. The initiator's key, the identity and its log cross only inside the channel, after
the responder has shown it holds the key the initiator expected. So does a recovery claim: the
kind of its authority, the key that authority shows, the digest of the key it keeps and a tag go
to the drive whose key the device began with and to no one between, nothing in it is signed, and
the path sees a sealed frame where an initiator's events would be and one more for each log that
answers. A relay's operator, a host that ends TLS, and a listener on the link see a version, two
fresh values, lengths and ciphertext. The transport beneath shows what it shows to whoever
reaches it, before any frame: on the QUIC path the listener completes TLS with anyone, so one
who connects learns that something there accepts QUIC, and on a relay's circuit an open tells
the one who opens it that a reservation stands.

**A transport carries bytes.** QUIC, a relay's circuit, whether one relay carries it or two
(RFC 0007), a WebSocket to a vault that cannot
accept QUIC, and a link such as Bluetooth each carry the same frames. On the QUIC path the
frames are one stream, and TLS still runs beneath, as QUIC requires, with a certificate made for
the connection and checked by nobody, no protocol name and no ticket: it carries no identity and
proves nothing. Pairing's socket presents such a certificate too, and the key each side of a
ceremony learns of the other crosses inside the ceremony's sealed channel, by the frames the
ceremony already runs where there is no certificate; its frames and its version are not changed.
A process that accepts a transport's connections and holds no key carries the frames and answers
nothing: the handshake is answered by the process that holds the key.

**A device's key is one person's, on one device.** The key a device presents in the handshake to
a drive or to another of its person's devices is made for one identity on that device and held
as that person's other keys there are held, but for one thing: where the person's keys are
sealed on the device, the device key is sealed beside them under a key that also needs a secret
the device keeps in its own store, under a random identifier, so a copy of the sealed keys
opened without that store opens no device key. A recovery or a join gives the device a new
device key, and removing the person removes the secret. A device that joins seals what the
join hands it, where it is handed the data keys, under a passphrase its person chooses there
(where it is handed none of the person's keys and no copy of theirs stands there, its device
key and what the device already held of theirs), in a copy of version 7, or 8 where it is
bound to the device, which lists what it seals in a fixed order: the master secret, the
identity key, the content key and the device key. A join hands the joining device no part of
the identity's key, and no device holds a share of one. Every entry is sealed with the copy's
version, its own name, the list and that secret's identifier as associated data, and the
content key with its epoch too, so an entry opens only in the copy it was sealed in. A copy
holds the device key and that secret's identifier always, the master secret and the content key
together or neither, and the identity key only beside the master secret and the content key;
any other list is refused before a key is derived. A later seal of a person's copy lists at
least what the copy it replaces lists. At a contact's door it presents the pair's key for the
hour and no key of its own. The machine's key is not presented to a drive or to another device.
Two people who share a machine share no key a vault sees.

**The identity's log names its devices.** The log gains one kind of event, a device event. It is
signed by the person's devices, as below, and it names one change: a key admitted, or a key
withdrawn. The inception names the key of the device it is made on. A recovery rotation names
every device that stands after it, and a key it does not name is withdrawn by it. No other event
changes the devices. So the person's devices, as of any event, are the keys admitted by the last
recovery rotation up to it, or by the inception if there is none, with each device event since
applied in the log's order. An inception and a recovery rotation start from no keys, and each
key such an event names is admitted by it, but for two rules: a value it names that is no key by
RFC 0006 is not admitted and is not read by the next rule; and where two keys it names have one
Montgomery form, neither of the two is admitted. A device event that admits a key admits it
unless what it names is no key by RFC 0006, or that key is already admitted, or a key already
admitted has its Montgomery form, and a device event that withdraws a key withdraws it if that
key is admitted; otherwise a device event changes nothing. In each case the event keeps its
place in the log. No clock orders two changes. Who signs an event, and how many must, is the
log's own rule, below.

**An event's digest covers the keys it names through a root.** An event that names device keys,
which is an inception, a recovery rotation or a device event, carries a device root of 32 bytes
in what its digest covers. The keys it names, the change where it is a device event, and a salt
are carried beside the root, and the digest does not cover them. So the identity's identifier,
which is its inception's digest, covers its first device's key, and an event has one digest
whether or not a copy of it carries the keys.

The root is made with SHA-256. The salt is 32 random bytes, made for the one event by the device
that writes it. Each key the event names gives a leaf. The key's blind is HMAC-SHA256, keyed
with the salt, over the ASCII bytes `kotton-device-blind`, one byte for the change, 1 for a key
admitted and 2 for a key withdrawn, one byte for the key's kind, below, and the key. Its leaf is
the SHA-256 of the ASCII bytes `kotton-device-leaf`, the same two bytes, the key and the blind.
The key an inception names, and each key a recovery rotation names, is a key admitted. A device
event names one key, and its root is that key's leaf. Where an event names more, the leaves, no
two of them alike, are sorted once, ascending as bytes, and that is the first row. Each row
gives the next. Its values are taken in pairs in the row's order, the first with the second and
the third with the fourth, and each pair gives one value, the SHA-256 of the ASCII bytes
`kotton-device-node` and the pair's two values, the lower of the two first; a last value that
has no pair is carried up as it is. The next row is those values in the order they were made,
the carried one last, and it is not sorted again: only the two values within a pair are ordered.
The row that holds one value holds the root.

A copy of such an event is whole when it carries the salt and what the event names, at least one
value and none twice, read as bytes whether or not each is a key by RFC 0006, and they make the
root. A drive, and a device of the person, read the devices from whole copies. A contact's copy
is to carry the roots alone, with no salt and no key but those that signed, as below. It holds
the same events under the same digests, checks each as a drive does but for the keys against the
device root, and settles two chains by the same rule, below. Whether an event is valid, and
which chain stands, are read from what its digest covers, from the signatures it carries with
what is carried beside each, and from what it carries of its authorities, and from no salt and
no device key that did not sign. So an event whose digest and signatures check keeps its place
in the chain by its roots at every holder, whether or not that holder can make it whole, and
holders shown the same events hold the same chain. A drive or a device that holds such an event
and no whole copy of it reads no device from it until a whole copy arrives: a device event's
change is not applied there until then, and from an inception or a recovery rotation on, no
device is admitted by that log there until then. It counts the event among those it lacks, so a
connection from a device that holds the event whole makes it whole, and a device of the person
that holds one tells its person. Without the salt no key can be tried against a root, and the
salt goes only where the keys go. A key can be shown under a root by its blind and the values
beside its path, which recognise no other key; the one key shown so is a signer's, under the
signers' root, below.

**A person's devices sign their log, each by its own key, and the log says how many must.** No
key stands for the identity. An identity is its log, and no event is signed, and nothing an
event's digest covers is made, under a key that is the identity's and no device's. The keys that
sign for a person are the keys of the devices their log admits, each on one device and nowhere
else: a join hands a device nothing that signs. The event that put a new identity key under the
old has no place in the log and its number is given to no other kind; a device replaces its own
key by an admission and a withdrawal.

An identity's identifier is its inception's digest, and it says how it was made. It is written
and carried as one byte and then the digest: the byte is 1 for the SHA-256 digest of an
inception of form 1, below, which is 32 bytes, and a holder that reads another byte reads no
identifier it knows and takes it for no other. Inside an event, which is of one form, the 32
bytes stand alone. An identifier is never made again from other bytes: it is the digest of the
inception as that inception was written, for as long as the identity is held by anyone.

**What an event's digest covers is a list of bytes this page gives, and nothing a serialiser
makes.** In form 1 it is 217 bytes, in this order: the identity's 32 bytes, which are zeros in
an inception; the sequence number, eight bytes, most significant first, which is zero in an
inception and in no other event; the digest of the event before, 32 bytes, zeros in an
inception; the kind, one byte; the signers' root, 32 bytes; four counts, one byte each; the
recovery commitment, 32 bytes; a contest window, one byte that says whether it is there and
eight for its seconds, which only a recovery rotation carries and to which this form gives no
rule; the device root, one byte that says whether it is there and its 32, on an inception, a
recovery rotation and a device event and on no other; the leaf of the authority that signed, one
byte that says whether it is there and its 32, on a recovery rotation and on no other; and the
form of the event after, one byte. A place that is not there holds zeros, and any other bytes
there, a byte past the end, or one short, is no event. The message that is signed, and that the
digest is made over, is the tag RFC 0010 gives a log event, a zero byte and these bytes. No
field is found by a name or a length inside the bytes, none is optional but by its kind, and no
value in them is a key, a signature or a time. The golden encodings fix each place, and vectors
hold them: for each kind of event the covered bytes, the digest and the signatures, with the
list of fields beside them, so that a build that moves a byte fails before it ships.

The signers' root is over the device keys that stand once the event is applied. It is made as a
device root is made, from the event's own salt, every leaf with the byte for a key admitted, and
with the ASCII bytes `kotton-signer-blind`, `kotton-signer-leaf` and `kotton-signer-node` where
a device root has its three. An inception, a recovery rotation and a device event each carry a
signers' root made from their own salt, a device event whether or not its change is applied;
every other kind carries the signers' root of the event before it. A copy of an event that names
device keys is whole only if the keys that stand once it is applied make its signers' root under
its salt, and a drive or a device reads no device from one that is not; a device of the person
that holds such an event tells its person. How a root is made is its form's. A root is 32 bytes
whatever is under it, so no place in what a digest covers holds a device's key or fixes how long
one is.

The counts say how many signers an event needs, one count for each kind of event a person's
devices sign in this form: a device event, an event that adds recovery authorities, a count
event, which changes the counts and nothing else, and an interaction, which changes nothing. A
form event, below, is held to a count event's count. The counts an event's digest covers are
those in force for the events after it. In this form a count is one or two, and the counts for a
device event, for an event that adds authorities and for a count event are one number: each of
the three lets a device add a signer or change what the others need, so the lowest of them would
be the count for all. An interaction's count is one. A holder refuses an event that carries any
other value, zero among them, in which those three differ, or whose count for an interaction is
not one. The four bytes stay, and a later form can widen any of these.

An event that is neither an inception nor a recovery rotation is valid when it carries the
signatures of as many signers as the count in force for its kind, which is the count the event
before it carries. Where its own counts differ from that event's, it needs as many as that
event's count for a count event too, if that is more. What it may change is its kind's, and a
holder checks each from what the digests cover: a device event carries the recovery commitment
of the event before it, byte for byte; an event that adds authorities carries that event's
signers' root; a count event and a form event carry its signers' root and its commitment, and a
form event its counts; an interaction carries its signers' root, its commitment and its counts;
and every event but a form event carries its form. An event that does not is not valid. A signer
is a device whose key is under the signers' root of the event before: its signature, over the
message above, is carried with the key and its kind, the key's blind and the values beside its
path. One signer, and no more than one, may instead be a recovery authority that the event
before commits, signing under the key it shows, below. At least one signer is a device. A key
counts once however often it signs, and a signature under a key neither root shows counts for
nothing and spoils nothing. An event an authority signs beside a device is no recovery rotation:
it keeps the devices and the commitment unless its kind changes them, and it counts for nothing
when two chains are settled.

An inception is signed by the key of the device it is made on, and its signers' root is that
key's leaf and nothing more, so every holder checks that one device made it. A recovery rotation
is one authority's signature, under the key that authority kept, alone and under no count, and
it sets the devices, the signers' root, the counts and the commitment anew. The counts bound
what a device does. They do not bound a recovery authority, which still stands in for every
device at once.

**An event has room for several signatures, of kinds to come.** The signatures are carried
beside what the digest covers, as the keys an event names are. So an event has one digest
whoever signed it, two copies that differ only in who signed are one event, and a holder keeps a
copy that carries enough. Each signature is carried with one byte for the way its signer is
shown, and each key with one byte for its kind and with its length, as each signature is with
its own: nothing beside the digest has a length the form sets. A kind of key may be a pair, two
keys under two algorithms with one kind byte, whose signature is both signatures and counts only
if both check; the leaf covers the kind, so neither half is dropped without the leaf no longer
being made. A copy of one event, with all that is carried beside its digest, is at most 262,144
bytes in this form, which is room for two signers of the largest kinds now standardised, and one
longer than a frame crosses in as many frames as it takes. Every value the check reads is in
what the digest covers or is carried with a signature, so a holder of the roots alone reaches
the answer a holder of whole copies does, on every event. A contact's copy therefore carries,
with each event, the keys that signed it, each with its kind, its blind and its path, and no
other device's key.

**The counts a device writes.** An inception writes every count as one. The event after which a
log first holds two devices and commits a recovery authority of any kind writes two for a device
event, for an event that adds authorities and for a count event, and leaves an interaction at
one, where it stays: that is the device event that admits a second device where an authority is
committed, or the event that adds the first authority where two devices stand. A device event
that leaves one device writes them back to one. A recovery rotation writes one where it names
one device and two where it names more, so a person who had lowered a count and recovers with
two devices is at two again, and is told so. A device writes no count that no set of signers its
log then names could meet. No other event changes a count but a count event, which a person asks
for. So the first device admits the second alone, since there is no other; and from then on a
device is admitted or withdrawn, an authority added, a count changed and the form raised by two
of the person's devices, or by one and a recovery authority, whose phrase is typed at that
device, signs in memory and is kept nowhere. A device that signs second is shown, in words, the
act it is asked to sign, and signs nothing else. No device falls back to one signer where the
second cannot be reached.

A person may lower a count. That they did is read from the log and from no setting: more than
one device, an authority committed, and a count of one. So a later admission does not raise it
again. What a person is told: `status` says the count in force for the acts that change the
identity, one or two, and an interaction's is one and is no setting; a count of one where two
devices stand is said to be the weaker choice, there and where it is set, with what it gives up,
which is that one device in another's hands removes the rest; and with two devices and no
recovery authority the counts stay at one, the admission of the second device says so and offers
to set a recovery method first, and `status` says it until one is set, with what that state is:
either device alone acts for the identity in everything, the setting of a recovery method
included. These are what a device writes and tells, and not what a holder checks: a holder
checks the count in force, and cannot tell how many devices stand. The numbers a device writes
are this version's defaults and change with a new version. The values a holder takes, and which
kinds are counted alike, change with a later form.

**An inception commits a recovery authority, unless its person declines.** A device that makes
an identity makes its recovery phrase with it, shows the phrase to its person before the
inception is written, and commits that phrase's authority in the inception. So the keys a
recovery is made by are committed from the first event, beneath every parting there can be, and
a person who has typed nothing more holds what takes their identity back from a device in
another's hands, and from a break of the way devices sign, below. A person may decline, and the
inception then commits none: that is said to them as the weaker choice, where they decline and
at every `status` until they set a recovery method, with what it gives up. An authority added
later lies above every event before it, so it does not rule a parting made beneath its addition,
and where no authority is committed nothing of the identity outlasts its devices or the way they
sign. The form takes an inception of either kind; which a device writes by default is this
version's and changes with a new version.

**The log says what form its next event is in.** A form is the whole of what a holder reads an
event by: what its digest covers and where, the hash that makes its digest and its roots, how a
root is made, the kinds of event and what each may change, the values a count may take, and how
two chains are settled. A form's number is the number of the tag its events are signed under
(RFC 0010), and this page is form 1. What an event's digest covers holds one byte for the form
in force for the events after it, so an event is in the form the event before it names, and an
inception is in the form its identifier's first byte says and names that form. The log has one
more kind, a form event, which changes the form and nothing else: it names a form higher than
the one in force and needs as many signers as a count event. Every other event carries the form
of the event before it, a recovery rotation among them. So a log's form never goes down, nothing
moves it but the person's own devices, as many as change their identity, no host, no build and
no authority moves it for them, and after a form event no holder takes an event in the form
before. The form is in what every signature of an event covers, and a key's kind and an
authority's are in the leaves the roots cover, so nobody who does not sign for the person states
to a holder what form or what kinds their log is in.

A holder that does not know the form an event names holds that event, which is in a form it
knows and is checked as any other, and takes no event after it. It is behind, not settled,
below. The events before a form event are checked by their own form's rules for as long as the
log is held, so a version that knows a form knows every form before it, and keeps what checks
them: the form's digest and roots, its kinds, its counts, its rule for two chains, and every
kind of key, of authority and of showing a signer that was ever given a number. What a later
form may not change is those events, and the identifier. Should the hash of form 1 ever cease to
hold against a second message with a given digest, a form event of a later form may state the
inception's digest under that form's hash, signed as any form event is; a holder that held the
log before then holds both for one identity. No device writes a form event its person did not
ask for.

**A recovery authority is two keys, and the one that recovers is shown by the rotation it signs
and by nothing before.** An authority has a key it shows, which makes a recovery claim and signs
beside a device, and a key it keeps, which signs a recovery rotation and nothing else. Under a
recovery commitment it is one leaf: the SHA-256 of the ASCII bytes `kotton-authority-leaf`, one
byte for its kind, the key it shows, and the digest of the key it keeps, which is the SHA-256 of
the ASCII bytes `kotton-authority-kept`, the same byte and that key. A kind says the algorithm
of each of its two keys and how long each is. An event that sets a commitment carries, for each
authority under it, the kind, the key it shows and that digest, and no kept key. A kept key is
carried by the recovery rotation it signs, beside its signature, and by nothing else: no other
event, no claim, no copy and no host holds it, and a holder checks it against the leaf before it
checks the signature. A rotation commits the authorities that stand after it, so a kept key
signs once. So no holder of a log, no drive that answered a claim and no contact holds anything
from which a recovery rotation's signature can be made before the person makes one, whatever
becomes of the algorithm it is made by; and since a rotation sets the devices and the commitment
anew and each key says its kind, one rotation takes an identity back and moves every key of it
to kinds a later version names.

This page names two kinds of authority: the keys a phrase derives, and the keys a set of
guardians share, each key of either an Ed25519 key by RFC 0006. A phrase derives each of its
keys apart, so that no key it has shown, and no key it kept and has used, yields another or the
phrase. An authority beside a device is carried with its kind, the key it shows, the digest of
the key it keeps and the path that shows its leaf under the commitment of the event before. An
authority of any kind this page names counts as the one signer that is no device. An authority
that a host holds for a person is no kind here; a page that adds one shows it to the person as
the weaker choice and names the host as a party to their identity.

**The kinds of key, of authority and of event, and the ways a signer is shown, are open lists.**
Each is one byte, and a number once given is given to nothing else, whether or not its kind is
still written. A device's key says its kind, which its leaf covers, and this page names one, an
Ed25519 key by RFC 0006. A signature is carried with the way its signer is shown, and this page
names two: a device's key with its blind and the values beside its path, under the signers'
root, and an authority's shown key with its kept key's digest and its path, under the
commitment. An authority's kinds are above, and an event's kind is in what its digest covers. A
later version adds to any of the four, in the same log and under the same identifier: a kind of
key, of authority or of showing a signer with a version, since none is in what a digest covers,
and a kind of event within a form only where it is held to a count event's count, any other with
a form.

A holder that meets one it does not know never reads it as another, and never takes on trust
what it cannot check. A signer of a kind or shown in a way it does not know counts for nothing
and spoils nothing. Where an event is then short of its count, or is of a kind the holder does
not know, or names a device's key or commits an authority of a kind it does not know, the holder
asks one thing: whether at least one signer it can check, under the root or the commitment of
the event before, has signed it. If none has, the event is not valid there. If one has, the
holder is behind: it holds the log as far as the event before, as it holds a form event whose
form it does not know and nothing after.

A holder that is behind is not settled. It counts the event among those it holds and cannot
read, and weighs it at a parting as an event that needed one signer. It goes on admitting what
the log it holds admits. Two chains that part at or before that event it settles as it settles
any, by the events it can read. A drive in that state is shown as behind in `status`, and a
device of the person says that a newer version is needed and writes no event to that log until
it runs one. Nobody puts a holder behind but one who signs for the person, and running a version
that knows what was written ends it.

**A device's signature is checked by the log, by a holder of the roots alone as by any other.**
Whatever a device signs for its person is checked the one way an event's signature is. It
travels with the way its signer is shown, which in this version is the signer's key and its
kind, the key's blind and the values beside its path, and with the digest of the event whose
signers' root the path reaches. A holder checks the path against that event in the log it holds,
and takes the signature only if no later event it holds carries another signers' root. Every
device event carries a new one, so a withdrawn device's signature is refused by every holder of
the withdrawal, and a device that still stands signs again under the root that replaced it. The
rule is applied when a holder first takes a signature, and one taken stays taken: a later change
of the devices does not undo what a holder checked while the signer stood. A holder that lacks
the event named cannot check until it holds the log that far. What a device signs for its person
outside the log, what each such signature covers, and who is given the log to check it by, are
for the page that says what a device signs and opens outside the log; this page settles how one
is checked, and nothing here says what a message to a person is sealed to.

A signer's key is shown this way to a contact and to no app. A contact then holds the key of
each device that signed an event of the log it holds or a signature sent to it, and of no other
device. It can tell those devices apart, and by the length of a path roughly how many stand, and
is shown nothing of what or where they are. A drive reads the devices from whole copies already
and is shown nothing more by a signer's key. That a contact holds these keys, each the same
toward every contact, is conceded for this form and no further: the signatures and the way a
signer is shown are beside the digest, so a way that shows a contact a key made for it alone, or
that enough signed and not which, arrives as a kind, with a form where it needs another root, in
the log the person already has. At a contact's door the handshake is as it was, the pair's key
for the hour and no device's: a signer's key crosses inside the channel, with what it signed.

**What the log shows of time and of devices is settled here.** Of time, nothing: no event covers
or carries a clock, a date or a time zone, events are ordered by their sequence numbers, and the
one duration in the form, a recovery rotation's contest window, is a number of seconds and no
moment. A holder learns when an event reached it and nothing of when it was written. Of devices,
a holder of whole copies, which is a device of the person or a host that admits by the log,
reads each device's key and kind and the order in which each was admitted and withdrawn, from
the first; no name, no make, no platform and no place is in an event or beside one. A holder of
the roots alone reads which events name devices and how many device events lie between, each of
them one change and not which way, and the keys that signed, as above. Every holder reads the
counts and the form, the kinds of the recovery authorities a log commits and how many there are,
and for each the key it shows, which is the same wherever that authority is committed. Each of
these is on the concessions page, and a later form that would show a holder more says so there
before it is written.

**One chain, and how two are settled.** A chain that extends another replaces it. Two chains of
which neither extends the other part at the first event they do not share. On each, one recovery
rotation is weighed: the first the chain holds at or after that event. It counts only if the
last event the two chains share already committed the authority that signed it. An authority
added after the parting counts for nothing against a rotation that counts, and no later rotation
is weighed in its place. A chain that holds a rotation that counts stands over one that does
not. Between two that do not, a chain that holds a recovery rotation at or after the parting
stands over one that holds none, and where neither holds one the counts are weighed: the chain
whose first unshared event needed more signers, by the counts the last event the two share
carries, stands over one whose event needed fewer, and between two that needed as many the chain
whose first unshared event has the lower digest, as bytes, stands. What an event needed is what
it was held to above, its kind's count, or a count event's where it changes the counts and that
is more; both are read from what digests cover, so every holder weighs alike. Where both hold a
rotation that counts, or both hold only one that does not, a side keeps the chain it holds. A
side that holds the chain that does not stand replaces it, from the parting on, when it is shown
the one that does.

What an event committed is read from its commitment, which its digest covers: it committed an
authority if a path from that authority's leaf reaches the root. An event that sets a commitment
carries what makes each leaf under it and is not valid unless they make that root, and a
recovery rotation's digest covers the leaf of the authority that signed it, whose kept key is
carried with its signature and is checked against the leaf before the signature is. So no two
holders of an event differ on what it committed or on who signed it. Only a recovery rotation
takes an authority out of the log's commitment, so a rotation that counts at one parting counts
at every later one it still follows, and standing over never runs in a circle, among any number
of chains. So a side that has been shown each of them, in whatever order, holds one that none of
the others stands over, and where the rule leaves no two of them to the side that holds them,
that is the same chain at every drive and device. A device whose event was replaced writes its
change again and tells its person, and a responder that replaces part of its chain tells an
initiator it admits.

**A drive admits a device by the log, and by nothing else.** A drive holds an identity's log
from enrolment, when the enrolling device gives it, and keeps no event for an identity it holds
no log for. In its payload a device names the identity it acts for and the latest event of that
identity's log it holds, by sequence number and digest. The responder checks the initiator's key
against the log it holds for that identity. If the log admits the key, the responder's first
frame says so and names the latest event it holds, and each side then sends the other the events
of its chain the other lacks, from where the two part; a responder whose log then withdraws the
initiator closes. If the log does not admit the key, or the responder holds no such log, or the
payload names no identity and the key is not one the responder admits without a log, below, its
first frame asks, in one form whatever the reason, for the events the initiator holds, and the
initiator answers in one frame that begins with one byte, its kind. Kind 1 is its events: after
the byte, the latest of them, as many as the frame holds and at most 64, or none where it holds
none. Kind 2 is a recovery claim, below. A responder closes on a frame that has no kind byte, or
any other. The responder keeps those events that extend or stand over what it holds and checks
again. If the key is now admitted it says so, as above; if not, it closes. It closes in one way,
and to an initiator it has not admitted it sends no event and does not say whether it holds the
identity or where its log stands, except to a recovery claim, below. A device whose admission
lies further past a drive's log than 64 events is admitted there once a device the drive admits
has connected. A drive keeps no row for a device, and is never told of one by another.

A responder is checked by what the initiator already holds for it. A drive is the key the device
enrolled it under, or the key on the line printed beside a recovery phrase. Another of the
person's devices is a key among the devices their log names. A contact's door is the key the
pair derives for the hour, below.

**Who stands at a door and is in no log.** A vault's operator acts for no identity. Its payload
names none, in the place the identity would be, and the vault admits it by its own set of
operators' keys and never by a log. A device that holds only a recovery authority names none
either, since it cannot name the identity it acts for. A vault tells the two apart by the key
and by nothing in the payload: an initiator that names none and whose key is not an operator's
is asked for its events as any initiator a log does not admit is asked, which is where a claim
is made, and is sent nothing an operator is sent. The payload is padded to one length whoever
sends it, a device, an operator or a device with a claim to make, so the handshake does not tell
the path one from another. A gateway is paired by a person and holds none of that person's data
keys. The log names only devices that hold them, so a gateway is admitted by the pairing of the
person who paired it, at that person's devices and nowhere else, by the key and with no identity
in its payload, and reaches no drive. A contact's door runs this handshake under the keys the
pair derives for the hour, the initiator's and the responder's both, with no identity in its
payload. A responder knows the door by the key the first message opened under, and admits there
the key the pair derives for the initiator and no other. Neither end shows the other a device's
key in the handshake, and a vault that keeps the door for its person answers there under the
hour's key that person's device gave it, as a device would.

**A request of a kind a side does not know is answered, and the channel stays.** Inside a
channel this handshake makes, once the responder has admitted the initiator, the responder's
first frame and the events the two then exchange, above, are not requests and are written as
they are; requests begin after them. Only the initiator makes requests, and the responder
answers: a side that has something to ask of the one that opened a channel opens a channel of
its own. That is so at a contact's door, which is the pair's channel, at a drive, and between a
person's own devices alike. A request begins with its kind, two bytes, and then its length,
four bytes, the number of bytes that follow; each is written most significant first, and
neither depends on the kind. A request is at most 1,048,576 bytes after its length, for every
kind there will be, so what is larger is sent as more than one request, and a responder closes
on a request that says more, whatever its kind. Every answer begins with one byte, in the same
place in every channel and for every kind, and one value of it is not known, which the golden
encodings fix; the rest of an answer is its kind's own. A responder that reads a request of a
kind it does not know answers it not known, that one byte and nothing more, and keeps the
channel; a vault that keeps a door for its person does the same. The answer is the same
whatever the kind and whatever followed it. The responder passes over the request by its
length, acts on nothing in it, keeps nothing of it, and reads the request after it as it reads
any. Answers are given in the order of the requests they answer, so the one who asked knows
which request was not known. The one who asked takes not known as that side's answer for that
kind on that channel, and for nothing else: it is not a refusal of the person, and it changes
nothing the asker holds of them. So a kind of request added after the first tag meets a side
that does not know it without a second form of any channel, and is added as VERSIONING.md has
a request added. The versions each side states, above, say which meanings and encodings the
two share; a kind one side does not know is not a version, and this answer is what it gets. A
page that adds a kind says what its asker does on not known. Before the responder has admitted
the initiator nothing here applies: a responder closes on a frame that has no kind byte, or any
other, as above, and a recovery claim is answered and closed on as it is. What the answer tells
is told to one the responder admitted, and to no one else: that this side does not know that
kind. Where a person's devices, or their vault, differ in what they know, one who is answered
differently at one door at two times can tell that more than one build answers there.

**Recovery keeps its door, and the door opens less.** A device that holds only a recovery
authority, the phrase or a guardian's, is not among the identity's devices, and cannot write the
rotation that makes it one without the event its rotation is to extend and the sealed copy a
drive keeps. It holds the drive's key, from the line printed beside the phrase, and it does not
hold the identity, which no phrase derives. So its payload names no identity and no event, the
drive's first frame asks for its events as it asks any initiator a log does not admit, and the
device answers with a frame of kind 2, which carries a claim in place of events: the kind of the
authority it holds, the key that authority shows, the digest of the key it keeps, and a tag. The
tag is the 32 bytes HKDF-SHA256 yields from an exchange between the Montgomery form of the key
shown and the drive's ephemeral value of this handshake, with the handshake's hash, the 32 bytes
Noise calls `h` once the third message is read, as its salt and the ASCII bytes
`kotton-recovery-claim` followed by the 32 bytes of the key shown as its info. Nothing is
signed, and the drive could have made the tag itself, so it holds nothing it can show anyone.
The hash covers both ephemeral values, the drive's key and the device's, so a claim answers one
connection and is of no use on another, from another device or to another drive.

The log already lets a drive check it. An event's recovery commitment is a root over the leaves
of the identity's authorities, and the event that sets a commitment carries what makes them. The
three values a claim carries make one leaf. The drive makes the exchange from its side, closes
as on any refusal if it yields all zeros, and checks the tag. Then it looks in each log it holds
for the event to answer from: the last event that commits that leaf, by a path to the commitment
itself and not by the list carried beside it, and after which the log holds no recovery
rotation, or holds a first one whose authority that event did not commit. That is the last event
over which a rotation by that authority extends the log the drive holds or stands over it. An
event that commits the leaf and is followed by a first rotation under an authority it also
commits is passed over, since a rotation written there would be left to the side that holds the
log. A claim that passes both is answered with one frame for each such log: the identity, that
event by sequence number and digest, the path that shows the leaf under that event's commitment,
and the sealed copy. Then the drive closes. A claim that fails either is closed on as any
initiator the drive does not admit is closed on, having been sent what each of them is sent and
no more; and since the tag is checked first, one who does not hold the key it claims learns
nothing from how long the drive took. With the answer the device writes its rotation, which
names its own key, and connects again as a device that holds an event the drive lacks; where
more than one log answered, its own is the one whose sealed copy its phrase opens. Once the
drive holds the rotation the log admits the device, the drive sends it the rest of the log, and
the device checks from the inception what it could not check before.

A guardian's authority is one leaf under the commitment, so its claim is the same tag, and the
exchange behind it is made by as many guardians as that key takes, while the connection is open;
how they make it together is left to the page that builds guardians. A drive counts no tries and
keeps no record of who made them: a claim is an exchange under a key, a phrase is longer than
can be guessed, and whoever holds the log can test a phrase against it without asking a drive,
so a refusal confirms nothing. A wrong claim costs its maker a connection. A phrase derives its
authorities in order and the log commits one of them at a time, so a device that does not know
which makes a claim for each it would try, a connection each, and the one that passes tells it
which.

**Publication is the connection.** There is no message by which one device introduces another to
a drive, no queue of drives still to be told, and nothing to retry. A device that writes an
event connects to the drives it can reach, and any device's next connection to a drive carries
the log there. A drive enrolled after a device joined holds that device from enrolment, since
the log it is given names it. A withdrawn device is refused by a drive from the first connection
made there by a device that holds the withdrawal.

## Consequences

- The row and the queue are gone, with the three defects that lived in them. A drive enrolled
  late holds every device from enrolment. A withdrawal a drive missed reaches it with the next
  connection from a device that holds it (the reference's #64, which closes as unnecessary). A
  device that joined is admitted by a drive, which no longer asks for the identity's own key
  (#60). And two changes are ordered by the log, not by the clock of whoever sent them (#69).
- A withdrawn device keeps its door at a drive until a device that holds the withdrawal connects
  there, and no longer. RFC 0002 and RFC 0003 said "at its next connection"; they are corrected
  to say so. This RFC does not shorten the wait with a clock: a standing that expires has to be
  renewed, and the renewals are a rhythm a host can read and a way for a person who was away to
  be locked out. A drive is as good as the log it holds.
- A withdrawn device signs no event over its withdrawal or after it, since no signers' root from
  there on shows its key. Over an event from before, it is one signer still. Where the counts
  stand at two, the one event it writes alone is an interaction, which changes nothing and
  stands over no event that needed two. Where the counts stand at one it can write an event of
  its own: where its chain parts from the person's over events that needed as many, the lower
  digest decides, so it may stand; and it can add a recovery authority of its own and rotate
  under it, which stands over a chain that holds no recovery rotation and shuts the person's
  devices out, until the person writes a recovery rotation. A rotation that is not a recovery
  rotation retires no key against its holder, who can part the chain beneath it. Where the
  person's rotation is under an authority the log committed before that holder added one, and is
  written over an event from before that addition, it counts and the holder's does not, beside
  it or beneath it, whoever moved first. Written over an event that already commits the holder's
  authority it shares that event with them, both count, and each side keeps the chain it held.
  RFC 0003's `identity rotate` is what a person has against a device in someone else's hands,
  and it is not a race where their phrase was committed before that holder's authority and their
  rotation is written beneath it. Where that holder has added an authority and not rotated under
  it, the event a drive names to a device that holds only a phrase already commits that
  authority, and whether it should name the one before the addition is left open (#55).
- What the rule costs is the identity whose recovery authorities were all added by the key that
  was taken: none lies beneath where that key's holder can part the chain, and the rule does not
  help it. The holder parts the chain before the first was added, no rotation counts on either
  side of that parting, and each side keeps the chain it was shown first. Where the holder's own
  authority lies beneath the person's in a history both share, because it was added first or
  because its event had the lower digest and the person's devices wrote theirs again above it,
  the rule is against the person: the holder's rotation counts and theirs does not, at every
  drive, whoever was shown first. What is left to them is to part the chain beneath that
  addition with their devices' keys, as many as the count there needs, where first shown is
  first kept, and a person who holds only a phrase cannot do that. An authority the inception
  commits lies beneath every parting, which is why an inception commits one unless its person
  declines, above. In the reference today an identity is made with no authority and gains its
  phrase by an event its first device signs, so there this is every identity whose first device
  is taken.
- The rule ranks authorities by when the log committed them. A recovery rotation in the
  reference commits one key and drops every other phrase and guardian, but only from the events
  after it: one committed earlier is not retired against its holder by a rotation under one
  added later, since its holder parts the chain beneath the addition, where the later one counts
  for nothing; RFC 0003's line for `identity rotate` is corrected to say so. And a rotation
  written over an event that already commits another holder's authority shares that event with
  them, so both count; the rotation that ends that holder is written over the last event before
  their authority was added.
- Two rotations of the same standing are not settled by the rule: each drive and device keeps
  the chain it held, and they may differ. Two that both count are two holders of one authority,
  and a phrase two people hold has two owners, as the threat model says of it; or two
  authorities the last shared event both commits; or one person's two rotations, the first over
  an event that commits another holder's authority and the second beneath it to end that holder,
  where the second stands over the holder's chain and not over the person's first. Two that do
  not count are two authorities each added after the parting. A side never ends on a chain that
  another it was shown stands over, so where two sides differ it is between chains the rule
  leaves to their holders, and the order of arrival decides no more than that. The contest
  window an event carries could decide between two of the same standing, and is not made to
  here.
- Whoever holds a recovery authority can shut every device out of every drive at once, by a
  recovery rotation that names only their own. The reference acts on a recovery rotation as soon
  as it sees one, and the contest window an event carries is still not enforced. This is a power
  that holder did not have at a drive before: the threat model says a recovery unpairs no device
  at a node, and that paragraph changes when this is built. It is also what taking an identity
  back from a thief requires, and where the person's rotation counts and the thief's does not it
  takes it back whoever moved first.
- One whose recovery claim passes learns, before any rotation, that the drive keeps the
  identity, its identifier, one event's sequence number and digest, which bound the length of
  its log, roughly how many authorities it commits, with hashes over the others' leaves by which
  an authority already known can be recognised, and no device's key. Asked again it learns
  whether the log has moved, and no drive counts the asking. The landlord learns that a holder
  of the authority asked and when, the key of the device that asked, and no address it asked
  from but for a device set to dial that vault (RFC 0007), and holds nothing that shows any of
  it to anyone else. A listener on the path can tell a claim's connection from another by the
  lengths of its frames, and learns nothing of whose it is. The claim's exchange asks one new
  thing of a responder: it keeps its ephemeral value until it has read the frame that answers
  its first, and no longer.
- What the claim does not settle. The device extends an event it cannot check until the drive
  sends the rest of the log. A drive names an earlier event than its latest where the rule gives
  one, and the rotation parts the chain there and stands over the ordinary events written since;
  the device cannot tell that from a drive that names the wrong event, an earlier one to drop
  what was written since or a later one where its rotation is left to the side that holds the
  log. A guardian's claim is answered with a sealed copy no guardian opens, since the copy is
  sealed under a phrase. And a device the log admits can replace the sealed copy a drive keeps.
- A landlord learns the whole history of the person's devices, each key and the order in which
  it was admitted and withdrawn, from the first. Before, it learned the devices introduced to
  it. Two landlords of one person hold the same log and the same device keys, and can tell they
  serve one person. That is true today, since a vault holds the identity's log from enrolment.
- A contact who holds the person's log, to check their devices' signatures by it, is to hold the
  roots and the keys that signed: no other device's key, and no salt, without which no key can
  be tried against a root, not one a reach note has shown it either. A root is 32 bytes whether
  it is one leaf or the top of many, so it shows no count, and no two roots are alike, since
  each has its own salt. What the copy does show of the devices is which events name them: that
  the inception and each recovery rotation name some, and how many device events lie between and
  where, each of them one change and not which way. The digests are the same at every holder of
  the log, as the identifier is. A signer's key shown under a signers' root by a path shows, by
  the path's length, roughly how many keys lie under that root, and the counts show how many of
  them an act needs. What a device gives a contact of the log, and when, is not decided here:
  the seam is a log for each holder, derived from the identity's, and it is the recovery copy's
  question as much as the handshake's.
- An event that names devices costs a salt and the hashes of its root, and a drive or a device
  keeps the salt for as long as it keeps the event: a whole copy that has lost its salt can no
  longer be checked, or given whole to another. An event keeps its place by its digest and its
  signatures, at a holder of whole copies as at a holder of the roots alone, and no holder
  refuses one for the device keys it names: a key in a Montgomery form already admitted is not
  admitted, nor is a value that is no key by RFC 0006, and the event stands. What a drive or a
  device cannot make whole it reads no device from. Shown a recovery rotation and not its keys,
  a drive admits no device by that log until a whole copy arrives; shown a device event and not
  its key, it admits as it did before that event until one does; and the person's device that
  holds either tells its person.
- A device that has not been shown a withdrawal still answers the withdrawn device, and still
  dials it. The wait above is every holder's, not only a drive's.
- A key takes part in an exchange in its Montgomery form and signs in its Ed25519 form
  elsewhere, and a pair handle already uses the first form between two static keys. The key a
  recovery authority shows is now such a key: it signs beside a device and takes part in a
  claim's exchange. The key it keeps does neither. The known analyses of one key in both uses
  hold while an exchange's output goes only into the key derivation and is never released, which
  is true of every use here.
- RFC 0002 called the handshake the signed form of the ceremony the browser's door runs. It is
  not that. The ceremony shows the initiator's key to whoever completes the ephemeral exchange,
  since neither side knows the other yet; here the initiator already holds the responder's key,
  so the first message is bound to it and neither key is shown to anyone else. RFC 0002's
  sentences are corrected. The browser's door keeps its ceremony, which admits a key a node has
  not met by a person's comparison, and pairing keeps its ceremony and its own version in its
  own first frame, which this RFC does not change, but for the certificate its socket presents.
- On the QUIC path two key exchanges run, QUIC's beneath the protocol's, the cost RFC 0002
  accepted.
- Every event costs, for each signer, a key with its kind and length, a blind and a path beside
  the signature, and an authority costs 32 bytes more than its key wherever it is carried. An
  act that two must sign costs the person a second device in reach, or their phrase typed at the
  one. A person with two devices, a count of two and a recovery authority who loses one device
  removes it from the other with the phrase. One who loses both recovers by a rotation, as
  before. A person with two devices and no recovery authority is at a count of one and is told
  so; had the count stood at two, the loss of one device would have left no way to remove it.
- A holder of the log reads one value of the counts in this form, whether the acts that change
  the identity need one device or two, and the event at which it changed, and so that the person
  had more than one device and a recovery authority when it went to two, and whether they have
  lowered it since. Each host that holds the log is shown that, alike at every host; a log made
  for one host, where a page builds one, carries the same counts by the same rule, or one device
  would change at a host what two must change in the identity's log. It is conceded, as is a
  contact's holding the keys that signed.
- A signature made before a change of the devices and checked after it is refused, whoever made
  it, since a holder of the roots alone cannot tell a key that still stands from one withdrawn.
  Its signer makes it again. That is so of every device event, an admission as much as a
  removal: what a person's devices signed and had not yet delivered, a reach note among them, is
  refused by a holder of the event until it is shown again under the new root, and one already
  taken is kept. What that asks of a thing signed, sent and collected later, and of a contact
  who holds no note it can take until the next arrives, is for the page that says what a device
  signs outside the log to weigh.
- A holder that does not know the form a log has moved to, or a kind of event, of key or of
  authority in it, holds that log as far as the event before, and goes on admitting what that
  much of the log admits, a device withdrawn since among them, until it runs a version that
  knows it, as a drive that lags does today. It is behind, and it settles no chain by an event
  it cannot read. Only one who signs for the person puts a holder there, and a person's own
  device in that state writes nothing, so a device that lags cannot write its person's log back
  into what it knows.
- No key is the identity's, so none is carried from device to device, none is lost with the
  first device, and no holder of one key writes every kind of event. What a person has in place
  of it is their devices, as many as their counts ask, and their recovery authority.
- A holder reads the form a log is in and the event at which it rose, alike at every host and
  every contact, and from it that the person's devices ran a version that knew that form by
  then. It is conceded beside the counts. A form event costs a person what a count event costs,
  two of their devices or one and their phrase where their count is two, once for each form, and
  until their devices all run a version that knows the form a device that lags writes nothing to
  the log and says why.
- A version that reads a log keeps, for as long as any log it may be shown was written under
  them: form 1's list of covered bytes, its tag, SHA-256, the making of its three roots and of
  an authority's leaf, its kinds of event and what each may change, its counts, its rule for two
  chains, RFC 0006's rule for an Ed25519 key, and every kind of key, of authority and of showing
  a signer that was ever given a number. Each form and each kind added is kept the same way, so
  each is a cost for good and is added sparingly. A version may cease to write a kind, and tell
  its person that a key of theirs is of a kind no longer written; it does not cease to read one.
- No holder is shown the key that signs a recovery rotation before the rotation it signs. So a
  holder of the log, a drive that answered a claim, and a contact hold nothing from which that
  signature can be made, whatever becomes of the signature's algorithm, and a rotation can name
  devices and authorities of a kind a later version adds. What this does not give: from the
  rotation on its key is shown, and a second rotation under it over the same event is of the
  same standing, which each holder settles by the chain it holds. A holder the person's rotation
  has not reached can be shown another first. A commitment can hold a digest that opens to no
  key, which a device checks when it writes and a holder cannot. And an authority added after
  the inception lies above a parting made beneath it, as before.
- What no later form or kind gives back. The events a log already holds are checked for ever by
  the keys and the rules they were written under, so should the algorithm of a device's key
  cease to hold, what stands against one who can sign as that device is the kept key of an
  authority committed beneath the event they part the chain at, and a person with no such
  authority has nothing in the log that outlasts it. Both kinds of authority this page names
  keep an Ed25519 key; a kind whose kept key rests on another algorithm is a kind on the open
  list, and none is named here. An identifier is the SHA-256 of its inception for as long as it
  is held. And what a holder has been shown, a key, a count, a form, it holds. The page of what
  the first release fixes lists these with what a person can do.
- A writer can carry a signers' root that the devices do not make. Every holder still reads
  the same signers from it, and a drive or a device reads no device from the event until a
  recovery rotation replaces it. It takes as many signers as any other event of its kind.
- *Not built.* In the reference today every event carries one signature, under an identity's key
  the first device holds, or under a recovery authority; an event's digest covers 216 bytes,
  that key among them, and no signers' root, no count and no form; an identifier is carried as
  its 32 bytes with nothing that says how it was made; no event is checked under a device's key,
  and no key carries a kind or a length; the kind that puts a new identity key under the old is
  still in the form, and there is no form event; an authority is one key, shown where it is
  committed, which signs its rotation, and it signs nothing else; an inception commits no
  authority; a holder that meets what it does not know refuses the event and is not behind; one
  frame holds an event; the vectors hold the form built and not this one; and nothing asks a
  second device to sign. A sealed copy still lists an entry it calls the identity key, above:
  once this is built that entry signs no event and stands for no identity, and whether the list
  keeps it, and for what, is for the page that says what a device signs and opens outside the
  log.
- Left open, each a follow-up and not a reason to wait: whether the contest window an event
  carries should decide between two rotations of the same standing; whether a drive should name,
  and `identity rotate` write over, the last event before any authority was added after the one
  the rotation is under, at the cost of the events since, so that a device that holds only a
  phrase is not handed an event where another holder's rotation counts beside its own, which is
  #55; how guardians make a claim together, and what it opens for them; what keeps a device the
  log admits from replacing the sealed copy; the bytes of the payload, of a claim and its
  answer, of the frames that follow and of the log's events, which the golden encodings fix,
  with how a side names the events it holds and cannot make whole; the kinds of request inside a
  channel, and the value that says not known; what a drive keeps of what a device wrote while an
  event that admitted it stood and was then replaced; how a contest window bears on a recovery
  rotation's reset of the devices; a device whose admission lies more than 64 events past a
  drive's log and has no other device to go first; how a drive's own key is replaced; rekeying a
  channel that stays up; padding and timing, which the threat model names as not covered;
  whether a responder should remember first messages so a recording tells nothing; a witness or
  a standing that expires, should the wait above prove too long; how one device asks another of
  its person's to sign, and what the second is shown; how guardians sign an event beside a
  device; whether a count should say which devices, and not only how many; how the pairing of a
  gateway, and its end, reach the person's other devices; a version for the pairing payload,
  which #12 asked of this page and which is pairing's to state; a log for each holder, with what
  a device gives a contact of the log, whether a signer's key need be shown to a contact at all,
  and whether a root should hide the count from one who is shown a path; a kind of authority
  whose kept key does not rest on the algorithm a device signs by; what a holder does with a
  kind a later version no longer writes; when a device offers its person a form event; what a
  contest window is to mean, or its place given up before the first release; and how an
  identifier is written for a person to read.

## Reaches

- `kotton-protocol`: the type crates gain the handshake's messages, the recovery claim and its
  answer, the answer not known, and the log's device event; the golden encodings carry, inside
  one channel, a request of a kind not known, its answer, a request of a known kind answered
  after it, and a request that says more than the bound, closed on; the tenant-device types of
  #20 are not moved in, since the message they carry ends. In this pull request: RFC 0002's
  paragraph on the handshake and RFC 0003's line for `device rm` are corrected as above; the
  threat model's row for a vault's landlord is corrected for what is already true, that it holds
  the identity's log, the keys of the devices it was told of, and the address a device dials it
  from; and `rfcs/README.md` asks of an RFC what #12 asked of this one. The threat model's rows
  for a landlord, for a person holding the phrase and for someone with your device, and the
  processes page's transports, change when the system does. By amendment, for #49, #50 and #53:
  RFC 0003's line for `identity rotate`, RFC 0002's sentence on what a drive accepts and RFC
  0002's Reaches line for `kotton` are corrected. By amendment, for who signs an event: RFC
  0010's row for a log event is corrected, with the length of what a digest covers; the
  concessions page gains a row for the keys a contact holds, a row for the counts and the form a
  holder reads, and a row for what a holder of whole copies reads of devices and recovery
  methods; and `design/fixed.md` lists what the first release fixes for ever, each with why,
  beside what changes with a version and what with a form. The golden encodings carry, for each
  kind of event, the covered bytes with the list of their fields, the digest and the signatures;
  an authority's leaf, a rotation with its kept key, and one whose kept key does not make the
  leaf, refused; an event of a form not known and one of a kind not known, each held behind; and
  a form event that names a lower form, refused. The threat model's sentence on an adversary
  with a quantum computer changes when this is built, and RFC 0006's vectors of events, which
  are in the form the reference builds, are made again in this one. It ships in the minor
  version that names this RFC.
- `kotton`: the handshake over QUIC and over a circuit, in place of mutual TLS as the bearer of
  identity, answered in the user daemon with `kquicd` carrying its frames; a vault's operator
  admitted by the vault's operator set, a gateway by pairing and named in no log, a contact's
  door under the pair's keys for the hour, and pairing's socket under a certificate made for the
  connection; a device key for each person on a device; the log's device event, the inception
  and the recovery rotations naming keys under a device root their digests cover, with the salt
  and the keys beside it in a whole copy, which is checked against the root, and the root alone
  in a copy that verifies without them; the rule for two chains, with a recovery rotation's
  digest covering its authority and an event that sets a commitment refused unless the keys it
  carries make it; every event signed by the person's devices, as many as the count its
  predecessor's digest covers for its kind, each signature with its key, blind and path under
  the signers' root, an authority beside a device where one stands in, the count event and the
  form event, the form byte in what a digest covers, an identifier carried with the byte that
  says how it was made, a kind and a length with every key and signature, an authority as a
  shown key and a kept key that a phrase derives apart, with its leaf, an inception that commits
  one, a holder left behind and not refusing, a device that is behind writing nothing, an event
  carried across frames, and no key that is the identity's in the log; the first frame's wait,
  and the kind byte of the frame that answers the ask; the recovery claim as an exchange and a
  tag, in place of the signature a certificate carried, checked against the event the door
  answers from and answered with that event's name, a path and the sealed copy in place of the
  whole log; admission by the log at a vault and at a device, with the row for a tenant's device
  and the message that introduced one removed. Nothing is released, so no identity or log is
  carried over: the inception's digest changes with what it names. The reference's issue is
  opened when this lands, and #64 closes under it.
- `kotton-vault`: it admits a device by the log and its operator by its own set, and accepts the
  handshake over whatever it can listen on.
- `kotton-cli`: `device rm` says what the wait is and when to rotate, `identity rotate` says
  when its rotation will not stand, `status` shows a drive whose log is behind and says the
  counts and the form in force and whether a recovery method is set, the making of an identity
  shows its phrase first, and each verb that two must sign says who must sign before it asks.
- `kotton-relay`, `kotton-gateway`, `kotton-portal`, `kotton-dist`: nothing.
