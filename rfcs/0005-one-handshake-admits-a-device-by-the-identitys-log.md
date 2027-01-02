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
  And TLS 1.3 shows a server's certificate to whoever connects, so a stranger who finds the
  address of a host's program learns its durable key.
- **A drive admits a device by a row.** At enrolment the program that keeps a drive keeps one
  row, for the device that enrolled it. Every other device is introduced afterwards by a signed
  message from the device that holds the identity's key, sent once to each drive that exists at
  that moment and ordered by the sender's clock. A drive enrolled later is never told of the
  devices that already exist. A drive that was unreachable when a device was withdrawn is never
  told again, and the withdrawn device keeps its door there (the reference's #64). The
  identity's key log, which that program already holds, could not have told it: its events carry
  the identity's keys and its recovery, and name no device.
- **The key a device presents is the machine's.** There is one per machine, for every person who
  uses it, and it is shown to every host's program. One that serves two people who share a
  machine can join them by it.

The path a connection takes is a fourth matter and is not decided here. A device dials the
address of the program that keeps its drive before it tries a relay's circuit, so that program
sees the address a device connects from. The path is RFC 0007's.

## Decision

**One handshake, the same over every transport.** It is the Noise Protocol Framework's XK
pattern (revision 34), `Noise_XK_25519_ChaChaPoly_SHA256`. The side that opens the connection is
the initiator. A side's static key is the Montgomery form of its Ed25519 key, the form a pair
handle is already derived from, or at a contact's door the key the pair derives for the hour.
The initiator holds the responder's key before it begins, from enrolment for a drive, or from
the line its person gives where it holds no more than the phrase, from pairing
or the identity's log for a device, and from the pair's own derivation for a contact's door, and
the pattern never sends it. A host that answers an ask on its home network begins one too, to a
key it admits, below.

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

**A transport carries bytes.** QUIC, a relay's circuit, whether one relay carries it or two (RFC
0007), a WebSocket to a mailbox or a storage that cannot accept QUIC, and a link such as
Bluetooth each carry the same frames. On the QUIC path the frames are one stream, and TLS still
runs beneath, as QUIC requires, with a certificate made for the connection and checked by
nobody, no protocol name and no ticket: it carries no identity and proves nothing. Pairing's
socket presents such a certificate too, and the key each side of a ceremony learns of the other
crosses inside the ceremony's sealed channel, by the frames the ceremony already runs where
there is no certificate; its frames and its version are not changed. A process that accepts a
transport's connections and holds no key carries the frames and answers nothing: the handshake
is answered by the process that holds the key.

**A device's key is one person's, on one device.** The key a device presents in the handshake to
a drive or to another of its person's devices is made for one identity on that device and held
as that person's other keys there are held, but for one thing: where the person's keys are
sealed on the device, the device key is sealed beside them under a key that also needs a secret
the device keeps in its own store, under a random identifier, so a copy of the sealed keys
opened without that store opens no device key. A recovery or a join gives the device a new
device key, and removing the person removes the secret. A device that joins seals what the join
hands it, where it is handed the data keys, under a passphrase its person chooses there (where
it is handed none of the person's keys and no copy of theirs stands there, its device key and
what the device already held of theirs), in a copy of version 7, or 8 where it is bound to the
device, which lists what it seals in a fixed order: the master secret, the identity key, the
content key and the device key. A join hands the joining device no part of the identity's key,
and no device holds a share of one. A join that hands the data keys hands the sealed recovery
copies with the log, each as sealed, in a member of the join's payload named `recovery_bundle`,
which is left out where the admitting device holds none and which a device that does not know it
passes over; the joining device keeps those its log shows the identity signed (RFC 0002). Every
entry is sealed with the copy's version, its own name, the list and that secret's identifier as
associated data, and the content key with its epoch
too, so an entry opens only in the copy it was sealed in. A copy holds the device key and that
secret's identifier always, the master secret and the content key together or neither, and the
identity key only beside the master secret and the content key; any other list is refused before
a key is derived. A later seal of a person's copy lists at least what the copy it replaces
lists, but for one entry: the words of a recovery phrase not yet saved, below, which a later
version of the copy lists, sealed under a secret of their own, and which goes when their person
types them back or discards them. No key stands for the identity, below, so the version of the
copy that is written once the log is signed by devices lists no identity key: it lists the
master secret, the content key and the device key as before, and, where it lists the first two,
the seed a person's receiving and sending keys are made from (RFC 0007), which is sealed as the
device key is, under the key that also needs the secret the device keeps in its own store, read
only while the unlock is open, given to a device that joins as the data keys are, and never a
key that signs. The recovery copy a drive keeps holds no such seed: a recovery makes a new one.
Both copies hold the secret a person's door keys are made from (RFC 0007), which signs nothing
and is given to a device that joins as the data keys are. At a contact's door it presents the
pair's key for the hour and no key of its own. The machine's key is not presented to a drive or
to another device. Two people who share a machine share no key a mailbox or a storage sees.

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
in what its digest covers. The keys it names, the change, which is a key admitted on an
inception and on a recovery rotation, and a salt are carried beside the root, and the digest
does not cover them. So the identity's identifier, which is its inception's digest, covers its
first device's key, and an event has one digest whether or not a copy of it carries the keys.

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
and carried as one byte and then the digest. The byte is the form of the inception, below, which
is 1 here, and the digest of an inception of form 1 is SHA-256's 32 bytes. Two identifiers are
one only where all 33 bytes are, and a holder that reads a first byte it does not know reads no
identifier it knows and takes it for no other. Inside an event, which is of one form, the 32
bytes stand alone. An identifier is never made again from other bytes: it is the digest of the
inception as that inception was written, for as long as the identity is held by anyone.

**What an event's digest covers is a list of bytes this page gives, and nothing a serialiser
makes.** In form 1 it is 208 bytes, in this order: the identity's 32 bytes, which are zeros in
an inception; the sequence number, eight bytes, most significant first, which is zero in an
inception and in no other event; the digest of the event before, 32 bytes, zeros in an
inception; the kind, one byte; the signers' root, 32 bytes; three counts, one byte each, for a
device event, for an event that adds recovery authorities and for a count event, in that order;
the recovery commitment, 32 bytes; the device root, one byte that says whether it is there and
its 32, on an inception, a recovery rotation and a device event and on no other; the leaf of the
authority that signed, one byte that says whether it is there and its 32, on a recovery rotation
and on no other; how a recovery rotation was made, one byte, below, which is zero on every other
kind; and the form of the event after, one byte. The kinds are numbered: 1 an inception, 3 a
recovery rotation, 5 an event that adds recovery authorities, 7 a device event, 8 a count event
and 9 a form event; 2, 4 and 6 are given to nothing. A byte that says whether a place is there
is 1 or 0, a place that is not there holds zeros, and any other bytes there, a byte past the
end, or one short, is no event. The message that is signed, and that the digest is made over, is
the tag RFC 0010 gives a log event, a zero byte and these bytes. No field is found by a name or
a length inside the bytes, none is optional but by its kind, every place is one a holder reads
and holds to a rule, and no value in them is a key, a signature or a time. The golden encodings
fix each place, and vectors hold them: for each kind of event the covered bytes, the digest and
the signatures, with the list of fields beside them, so that a build that moves a byte fails
before it ships.

The signers' root is over the device keys that stand once the event is applied, of which there
are at most 64: a device event that would admit a sixty-fifth changes nothing. It is made as a
device root is made, from the event's own salt, every leaf with the byte for a key admitted, and
with the ASCII bytes `kotton-signer-blind`, `kotton-signer-leaf` and `kotton-signer-node` where
a device root has its three; and its first row is always 64 values. The places the keys do not
take are filled: for a root over n keys there are 64 less n fillers, and the i-th, counted from
1, is HMAC-SHA256, keyed with the salt, over the ASCII bytes `kotton-signer-fill` and i as one
byte. Leaves and fillers are sorted together. So a path under a signers' root is six values
however many devices stand, and one who is shown a path learns nothing of their number. An
inception, a recovery rotation and a device event each carry a signers' root made from their own
salt, a device event whether or not its change is applied; every other kind carries the signers'
root of the event before it. A copy of an event that names device keys is whole only if the keys
that stand once it is applied make its signers' root under its salt, and a drive or a device
reads no device from one that is not; a device of the person that holds such an event tells its
person. How a root is made is its form's. A root is 32 bytes whatever is under it, so no place
in what a digest covers holds a device's key or fixes how long one is.

The counts say how many signers an event needs, one count for each kind of event a person's
devices sign in this form: a device event, an event that adds recovery authorities, and a count
event, which changes the counts and nothing else. A form event, below, is held to a count
event's count. The counts an event's digest covers are those in force for the events after it.
In this form a count is one or two, and the three are one number: each lets a device add a
signer or change what the others need, so the lowest of them would be the count for all. A
holder refuses an event of form 1 that carries any other value, zero among them, or whose three
counts differ, an inception as any other, and a vector holds an event with unequal counts,
refused. The three bytes stay, and a later form can widen any of them. This form has no kind of
event that changes nothing and that one device signs where the others take two; a later form
adds one, with its count, if it is wanted.

An event that is neither an inception nor a recovery rotation is valid when it carries the
signatures of as many signers as the count in force for its kind, which is the count the event
before it carries. Where its own counts differ from that event's, it needs as many as that
event's count for a count event too, if that is more. What it may change is its kind's, and a
holder checks each from what the digests cover and from what is carried of the authorities: a
device event carries the recovery commitment of the event before it, byte for byte; an event
that adds authorities carries that event's signers' root, and a commitment under which every
leaf of that event's commitment lies, with at least one more; a count event and a form event
carry its signers' root and its commitment, and a form event its counts; and every event but a
form event carries its form. An event that does not is not valid. A signer is a device whose key
is under the signers' root of the event before: its signature, over the message above, is
carried with the key and its kind, the key's blind and the six values beside its path. One
signer, and no more than one, may instead be a recovery authority that the event before commits,
signing under the key it shows, below. At least one signer is a device. A key counts once
however often it signs, and a signature under a key neither root shows, or that does not check
under the key it is carried with, counts for nothing and spoils nothing. An event an authority
signs beside a device is no recovery rotation: it keeps the devices and the commitment unless
its kind changes them, and it counts for nothing when two chains are settled.

An inception is signed by the key of the device it is made on, the one key under its signers'
root, which a holder of the whole copy checks. It commits at least one recovery authority, of
any kind, and at most as many as a commitment holds, below; an inception that commits none is
not valid. A device of this version commits one, a phrase's, of kind 1. A recovery rotation is
one kind of event whatever the kind of the authority that signs it. It is that one authority's
signature, under the key the authority kept and under no count, and it sets the devices, the
signers' root, the counts and the commitment anew. No other signature makes a rotation or stands
in for that one. The counts bound what a device does. They do not bound a recovery authority,
which still stands in for every device at once.

**A recovery rotation says how it was made.** One byte of what its digest covers names those
that backed it, beside the authority that signed: 0 is no one, the authority alone, and 1 is a
device of the person's. A value names a set of backers and not one of them, so a version that
adds a backer gives a number to each set it writes, two backers together as much as one alone.
The list is open, with 255 kept back as it is for a form, and a number once given is given to
nothing else. A rotation that says 1 carries, beside its authority's signature, the signature of
a device whose key is under the signers' root of the event before it, over the same message and
shown in way 1, below, and is not valid without one that checks. That signature is one of the
eight an event may carry. A device's signature beside a rotation that says 0 counts for nothing
and spoils nothing, and no signature beside a rotation backs it unless its byte names it. On an
event of any other kind the byte is zero, and bytes that hold another value there are no event.
A holder that reads a value it does not know is behind at that rotation, below, and takes on
trust nothing the value says: it holds the rotation for no better backed than one that says 0.
In this form the byte changes nothing in which of two chains stands over the other. It is read
where the order leaves two rotations equal, below, and by a later form.

**An event has room for several signatures, of kinds to come.** The signatures are carried
beside what the digest covers, as the keys an event names are. So an event has one digest
whoever signed it, two copies that differ only in who signed are one event, and a holder keeps a
copy that carries enough. Each signature is carried with one byte for the way its signer is
shown, and each key with one byte for its kind and with its length, as each signature is with
its own, and a length is four bytes, most significant first: nothing beside the digest has a
length the form sets. A kind of key may be a pair, two keys under two algorithms with one kind
byte. Both halves sign the same message, the signature is both signatures and counts only if
both check, and two keys that share a half count once. Where a kind's signature is made of
several, a pair's two or the signatures of an authority's members, they are one signature of the
eight below, and how many it may hold is its kind's to say, within what an event may carry. The
leaf covers the kind, so neither half is dropped without the leaf no longer being made. What an
event carries is bounded in this form: at most eight signatures, at most 64 device keys, at most
255 authorities under a commitment, six values beside a signer's path and at most eight beside
an authority's, and in all, with everything carried beside its digest, at most 262,144 bytes,
which holds eight signatures of the largest kind this page names, 29,856 bytes each, with what
is carried beside them, or one of them beside 64 device keys and 255 authorities of the kinds
this page names. A holder closes on a copy that says more. An event is sent with its length
before it and crosses in as many frames as it takes. Every value the check reads is in what the
digest covers or is carried with a signature, so a holder of the roots alone reaches the answer
a holder of whole copies does, on every event. A contact's copy therefore carries, with each
event, the keys that signed it, each with its kind, its blind and its path, and no other
device's key.

**What is carried beside the digest is laid out once, and every holder reads it alike.** An
event of form 1 is its 208 bytes and then three groups, in this order: the signatures, the
authorities and the devices. Nothing follows them, and bytes after the last are no event. A
length is four bytes, as above, and every count is one byte. The signatures are a count, at most
eight, and then each of them: one byte for the way its signer is shown, the length of what shows
the signer and those bytes, and the length of the signature and its bytes. What shows a signer
has a length of its own so that a holder steps over a way it does not know: it keeps those bytes
as they came and reads the next signature. In way 1 what shows the signer is one byte for the
key's kind, the key's length and the key, the key's blind, 32 bytes, one byte for how many
values are beside its path, at most six, and the values, 32 bytes each. A copy that says more
than six is no event. A path under a signers' root holds six, so a signer shown with fewer is
shown under no root: its signature counts for nothing and spoils nothing, and the event is read.
In way 2 it is one byte for the authority's kind, the shown key's length and the key, one byte
that is 0 or 1, then the kept key's digest, 32 bytes, where that byte is 0, or the kept key's
length and the key where it is 1, then one byte for how many values are beside its path, at most
eight, and the values. That byte is 1 where a recovery rotation carries the key its authority
kept, beside the signature under it, and on no other kind this page names: an inception, an
event that adds authorities, a device event, a count event or a form event that carries a kept
key is no event. On an event of a kind a holder does not know the byte is read as it came, 0 or
1. In either way, another value in a byte this paragraph gives its values, or bytes left over
within what shows the signer, are no event. The authorities are a count and then each of them:
one byte for its kind, the shown key's length and the key, and the 32 bytes that are the kept
key's digest, or zeros for a kind that keeps none. They are carried in ascending order of their
leaves, as bytes, and none twice. An inception, a recovery rotation and an event that adds
authorities carry at least one. A device event, a count event and a form event carry none, and
the count is zero. An event of a kind a holder does not know carries as many as it came with,
which may be none. The devices are one byte, 0 where the copy carries the roots alone and 1
where it is whole, and any other value is no event. A whole copy then carries the salt, 32
bytes, one byte for the change, which is 1 on an inception and on a recovery rotation and 1 or 2
on a device event, a count of keys, from 1 to 64 and 1 on a device event, and each key as one
byte for its kind, its length and its bytes. The keys are carried ascending by kind, and within
a kind by their bytes compared from the first byte on, a key that is the beginning of a longer
one before it, and none twice. Only an inception, a recovery rotation and a device event are
carried whole, and on every other kind the byte is 0. This is what a holder reads before it
checks anything. Whether the authorities carried make the commitment, the keys the roots, and
each signature checks under the signer shown, is as the rest of this page says.

**The counts a device writes.** An inception writes every count as one. The counts go to two
when the person saves their words, and by that act: once the words are typed back and match,
below, the device writes a recovery rotation from them, which names the devices that stand and
writes every count as two, however many devices stand. From there every act that changes the
identity takes two of the person's devices, or one and the phrase, which is typed at that
device, signs in memory and is not kept by its signing; and no event above that rotation is one
key's alone. So a person with one device and saved words admits a second by that device and the
phrase, and a first device admits a second alone only where the words are not yet saved or were
discarded. Every recovery rotation writes two, since whoever makes one holds words. A person who
discarded their words stays at one until they set a method, and where such a person sets
guardians the event that adds them may raise the counts, as the page that builds guardians says.
No other event changes a count but a count event, which a person asks for. A device writes no
count that no set of signers its log then names could meet, and one device and a phrase are such
a set. A device that signs second is shown, in words, the act it is asked to sign, and signs
nothing else. No device falls back to one signer where the second cannot be reached.

Whether a person holds a recovery method is known to their devices and is in no event: that the
words are kept and not yet saved, that they were saved, that they were discarded, and that the
person lowered a count, are each a fact a device keeps with that person's keys and a join hands
on. No device raises a count on the strength of words not yet saved or discarded, since its
person does not hold them.

A person may lower a count, by a count event, which at two takes two devices or one and the
phrase, and nothing raises it again but the person. Going back to two is done by a recovery
rotation and not by a count event: an event written while the count stood at one can be parted
from by the key that signed it until a rotation lies above it, so a device raises the count by
the rotation that also retires those events, from the phrase as typed, and the person is told
why. What a person is told: `status` says the count in force, one or two; a count of one after
the words were saved is said to be the weaker choice, there and where it is set, with what it
gives up, which is that one device in another's hands acts for the identity in everything; where
the words are not yet saved or were discarded the counts are at one, and `status` says so with
what that state is; and where the counts are at two and one device stands, `status` says what
that device does not do without the phrase: admit or withdraw a device, add or replace a
recovery method, change a count or raise the form. A person at two who has one device and has
lost their words changes nothing of their identity again, below. These are what a device writes
and tells, and not what a holder checks: a holder checks the count in force, and cannot tell how
many devices stand. The numbers a device writes are this version's defaults and change with a
new version. The values a holder takes, and which kinds are counted alike, change with a later
form.

**One device, counts of two, and the words lost.** That person can no longer change their
identity: they admit no device, replace no words, lower no count and raise no form. Nor do they
remove anything from a storage again, since a storage removes at counts of two on two signers
(RFC 0007): no drive is deleted there, no storage is left, and the tree a move leaves behind
stays. What is left to them is the device they have, for as long as they have it, and a new
identity after. It is so because one device alone never changes an identity whose counts stand
at two, in its person's hands or in another's, and a rule that one device could lift would hold
nothing against a device that was taken. Two things stand before it.

A warning. It is owed because the act opens a state that nothing undoes, and not because the act
is a weaker choice: saving the words is the stronger one. It is shown wherever one device comes
to stand at counts of two, which is three acts: saving the words while one device stands, a
withdrawal that leaves one device, and a recovery onto one. Before the event that does any of
these is written, the device shows the warning and writes nothing until its person has
acknowledged it; a device that cannot show it does not write the event. It is shown each time,
and no setting turns it off. What it says is fixed in meaning and not in words; suggested:
"After this, any change to your identity takes this device and these words together. If you lose
the words while this is your only device, you will never be able to add a device, set new words,
or remove a drive from a host that keeps it. Add a second device, or check your words now and
then with `identity recovery check`."

A check. `identity recovery check` (RFC 0003) takes words a person types and says whether they
are the words the log commits, and it answers match or no match and nothing else: not which word
is wrong, not how near, and not which rung. The device makes the keys the typed words give, by
the rule below, for each rung up to one past the number of recovery rotations its log holds,
makes the leaf of each, and looks for it under the commitment of the latest event it holds. It
makes every rung before it answers, whichever matched, so how long it took says nothing. It
writes no event and no state, sends nothing off the device, keeps no count of tries, and holds
the words and what it made from them no longer than the call. It runs only while its person's
unlock is open. It tells its person nothing that a holder of their log could not work out
without it, since the leaf, the key an authority shows and the digest of the key it keeps are in
the log every holder has, and what stands between a guess and a match, with or without this
verb, is the 256 bits of a phrase for one who has seen none of its words, and for one who has
seen part of them the part they lack, here as against any copy of the log. A match says the
paper is right today; it does not bring back words that are lost.

Two things are kept apart here. That saving writes two whatever stands is what a device does in
this version, and it changes with a new version. A rescue by waiting, in which one device's
request stands unless it is answered within a period, is another matter and is not designed: it
would have every holder take, after a period, an event one device signed where the counts ask
two, which is a rule holders apply alike and puts a duration into what a holder checks, where
this form holds none. So it arrives with a later form, if it is designed, and not with a
version. A person already in this state stays in it either way.

**An inception commits a phrase's authority, always.** That is the form's rule and no default: a
device that makes an identity makes the words of its recovery phrase with it and commits their
authority in the inception, and there is no declining. So the keys a recovery is made by are
committed from the first event, beneath every parting there can be; every identity has what
takes it back from a device in another's hands, and what outlasts the way devices sign, below;
every log is alike in this to whoever holds it; and nothing is settled for good by a moment's
choice when an identity is made.

Until its person has saved the words, the device keeps them. They are an entry of that person's
sealed copy on the device, sealed under a secret of their own that the device keeps in its store
under a random identifier, read only while that person's unlock is open, and only to be shown to
them. Saved is something a device can tell: the person types the words back, and they match. A
person's yes is not that. On a match the device deletes that secret and the entry, so no earlier
copy or backup of the sealed file opens them, and whatever is then signed as the authority is
signed from the words as typed, after the deletion, and from nothing the device kept. What is
signed then is the recovery rotation that saving makes, above: it commits the phrase's next
rung, names the devices that stand and writes the counts as two, and it stands over every event
one key signed before it, the inception's first device among them. Every holder reads a recovery
at that event, and so that the words were saved by then. Saving is complete when that rotation
is written, and not before. A device that has deleted the words and has not yet written the
rotation is in neither state: it says so, asks for the words again, signs from them as typed,
and raises no count and calls nothing saved until the rotation is written. Where a person has
set no passphrase on the device there is nothing to seal them under: the words are shown at once
and are not kept. The recovery copy a drive keeps never holds them, and where several people use
one device each person's words are in their own copy.

While the words rest on a device, that device, unlocked, is the identity. Whoever holds it so
holds an authority that lies beneath every parting, and nothing later takes that from them: not
the device's withdrawal, and not a rotation. The loss of any other device is put right by the
log; this one is not. The person is told exactly that when the identity is made and in `status`
until the words are saved: words not yet saved are the weaker state, and saving them ends it.
Three rules keep one device from counting as two while it lasts. A device that keeps words not
yet saved never signs as their authority. The counts are not raised to two on the strength of
them, above. And where the counts stand at two for another reason, `status` says that they hold
nothing against the device that keeps the words until the words are saved. A join hands no
words: the admission of a second device asks the person to save them first, and if the person
goes on, the words stay on the first device alone and are lost with it.

A person who wants no recovery method discards the words unseen. The log then commits an
authority nobody holds, which weighs nothing where two chains are settled, since nobody signs
under it. Discarding is for good, and the person is told so where they discard: a method set
later is an authority added later, which lies above every event before it and does not rule a
parting made beneath its addition, and nothing of such an identity outlasts its devices or the
way they sign.

**Replacing the words.** A person replaces their recovery words in one of two ways, and
`identity recovery replace` is both (RFC 0003). In each the device makes new words, shows them,
and has them typed back before anything is written, so the new words rest on no device.

With the old words: the person types them, and the device writes one recovery rotation, signed
from the old words, which commits the first rung of the new phrase's authority and no rung of
the old, names the devices that stand and writes the counts as two. No event after it commits
the old words. The kind and the level of the new authority are what the version then writes, so
this is also how a person moves to a later kind of recovery key. The old words still rule a
parting beneath that rotation, in whoever's hands they are: a rotation retires them from there
on, and not before.

Without the old words: the person's devices, as many as the count in force asks, write an event
that adds the new phrase's authority, and the device then writes a recovery rotation from the
new words as typed, which commits their next rung alone. Nobody signed under the old words to do
it, so whoever holds them holds a method of the same standing at that event and beneath it, and
the new authority, being added, does not rule a parting made beneath its addition. The person is
told both before they go on. Where the counts stand at two this way takes two devices: a person
with one device who has lost their words cannot replace them.

**The log says what form its next event is in.** A form is the whole of what a holder reads an
event by: what its digest covers and where, the hash that makes its digest and its roots, how a
root is made, the kinds of event and what each may change, the values a count may take, and how
two chains are settled. A form's number is the number of the tag its events are signed under
(RFC 0010), one byte, and this page is form 1; 255 is given to no form, and is kept to say that
a number goes on in the bytes after it, should a byte ever be too few. What an event's digest
covers holds one byte for the form in force for the events after it, so an event is in the form
the event before it names, and an inception is in the form its identifier's first byte says and
names that form. The log has one more kind, a form event, which changes the form and nothing
else: it names a form higher than the one in force and needs as many signers as a count event.
Every other event carries the form of the event before it, a recovery rotation among them. So
along a chain a log's form never goes down, nothing moves it but the person's own devices, as
many as change their identity, and no host, no build and no authority moves it for them. The
form is in what every signature of an event covers, and a key's kind and an authority's are in
the leaves the roots cover, so nobody who does not sign for the person states to a holder what
form or what kinds their log is in.

A holder that does not know the form an event names holds that event, which is in a form it
knows and is checked as any other, and takes no event after it. It is behind, not settled,
below. The events before a form event are checked by their own form's rules for as long as the
log is held, so a version that knows a form knows every form before it, and keeps what checks
them: the form's digest and roots, its kinds, its counts, its rule for two chains, and every
kind of key, of authority and of showing a signer that was ever given a number. What a later
form may not change is how those events are checked, and the identifier. This page designs
nothing for a day on which SHA-256 no longer holds against a second message with a given digest.
Room is left for it: the events after a form event are the later form's, and can cover what that
form needs of the events before. No device writes a form event its person did not ask for.

**A recovery authority is two keys, and the one that recovers is shown by the rotation it signs
and by nothing before.** An authority has a key it shows, which makes a recovery claim and signs
beside a device, and a key it keeps, which signs a recovery rotation and nothing else. Under a
recovery commitment it is one leaf: the SHA-256 of the ASCII bytes `kotton-authority-leaf`, one
byte for its kind, the key it shows, and the digest of the key it keeps, which is the SHA-256 of
the ASCII bytes `kotton-authority-kept`, the same byte and that key. A kind says the algorithm
of each of its two keys and how long each is, and a leaf asks a holder for neither: it is made
from the bytes carried, the kind's byte, the shown key in the length it is carried with and the
32 bytes after it, for a kind the holder does not know as for one it does. A kind that keeps no
key has 32 zero bytes where the digest is, and an authority whose leaf holds zeros there signs
no recovery rotation. A commitment is made from its leaves as a device root is made from its:
the leaves, no two alike and at most 255, sorted ascending, taken in pairs with the ASCII bytes
`kotton-authority-node` where a device root has `kotton-device-node`, a last value carried up,
and one leaf alone is the root. No place under a commitment is filled, as a signers' root's are:
a path under one is at most eight values, and its length says at most how many authorities the
commitment holds to whoever is shown the path. No commitment is empty: 32 zero bytes, or a value
the leaves carried with it do not make, is not valid. An event that sets a commitment carries,
for each authority under it, the kind, the key it shows and that digest, and no kept key. A kept
key is carried by the recovery rotation it signs, beside its signature, and by nothing before
it: no earlier event, no claim, no copy and no host holds it until then, and a holder checks it
against the leaf before it checks the signature. What each guardian holds of a key they share is
for the page that builds guardians.

A kept key signs once, and a holder checks that it does. A recovery rotation commits the
authorities that stand after it, and one that commits the leaf it was signed under is not valid;
nor is any later event of its chain that commits a leaf under which a recovery rotation of that
chain was signed. So no holder of a log, no drive that answered a claim and no contact holds
anything from which a recovery rotation's signature can be made before the person makes one,
whatever becomes of the algorithm a device signs by; and since a rotation sets the devices and
the commitment anew and each key says its kind, one rotation takes an identity back and moves
every key of it to kinds a later version names.

This page names one kind of authority and gives it a number. Kind 1 is a phrase's. The key it
shows is an Ed25519 key by RFC 0006. The key it keeps is a pair: an Ed25519 key by RFC 0006 and
an SLH-DSA-SHA2-256s key by FIPS 205, the standard's highest level; 32 bytes and then 64, which
are 96. Its signature is the Ed25519 signature, 64 bytes, and then the SLH-DSA signature, 29,792
bytes, each over the message above, the SLH-DSA one in the standard's pure form with an empty
context, made with fresh randomness or without as its signer chooses, since a holder checks
either; and a rotation by it counts only if both check. So a recovery by a phrase rests on the
hash as well as on the algorithm a device signs by, and stands if either holds. A set of
guardians' authority is spoken of on this page and is given no number here: its number, its keys
and their algorithms are for the page that builds guardians, so that nothing of theirs is fixed
before it is designed.

**What the first release rests the pair on.** No implementation of SLH-DSA-SHA2-256s that has
been independently audited was found (2026-12-20). The first release carries the pair all the
same, on an implementation that has not been audited, and says so plainly, where it says what it
rests on and where a person's recovery is spoken of. Both signatures must check, so a rotation
under the pair is never easier to make without the phrase than one under an Ed25519 key alone.
Two things stand in the audit's place, and neither is an audit: the standard's own test vectors
for key generation, signing and verification pass in the reference; and the reference's
implementation agrees with a second, by other authors, each verifying what the other signs and
both making the same key from the same seed. The implementation is replaced by another, an
audited one when there is one, with nothing written changed, provided this one makes what the
standard says, for which the vectors and the second implementation are evidence and not proof: a
key, a signature and the making of both are the standard's, so every holder checks an event
already written as it did, and no log, no words and no identifier moves. Review of this page's
use of the pair from outside is still wanted before the tag, and where none is had the release
says that the design is unreviewed.

A phrase makes its keys by one rule, which is its kind's for good. A phrase is 24 words by
BIP-39, which carry 256 bits, and no shorter phrase is one. It gives 32 bytes, the first 32 of
the seed BIP-39 makes of its words with no passphrase. Each key is HKDF-SHA256 over those 32
bytes with no salt, and as its info an ASCII label, the byte of the authority's kind and the
rung, four bytes, most significant first, the first rung being 0: under `kotton-phrase-shown`,
32 bytes that are the seed of the shown Ed25519 key; under `kotton-phrase-kept-ed25519`, 32
bytes that are the seed of the kept pair's Ed25519 key; under `kotton-phrase-kept-slh-dsa`, 96
bytes that are, in order, the three 32-byte values FIPS 205's key generation takes, the secret
seed, the secret PRF key and the public seed, which are the whole of what it takes; the vectors
hold it. So no key a phrase has shown, and no key it kept and has used, yields another or the
phrase, and the vectors hold a phrase to its keys and its leaf. An authority beside a device is
carried with its kind, the key it shows, the digest of the key it keeps and the path that shows
its leaf under the commitment of the event before. An authority of any kind counts as the one
signer that is no device. An authority that a host holds for a person is no kind here; a page
that adds one shows it to the person as the weaker choice and names the host as a party to their
identity.

**The kinds of key, of authority and of event, and the ways a signer is shown, are open lists.**
Each is one byte, with 255 kept back as it is for a form, and a number once given is given to
nothing else, whether or not its kind is still written. A device's key says its kind, which its
leaf covers, and this page names one, kind 1, an Ed25519 key by RFC 0006; the rules above that
speak of a key's Montgomery form are that kind's, and a kind that is added states its own. A
signature is carried with the way its signer is shown, and this page names two: way 1, a
device's key with its blind and the values beside its path, under the signers' root, and way 2,
an authority's shown key with its kept key's digest and its path, under the commitment. An
authority's kinds are above, and an event's kind is in what its digest covers. The ways a
recovery rotation is made, above, are a fifth, one byte kept in the same way. A later version
adds to any of the five lists, in the same log and under the same identifier. A kind of key or
of authority needs no form, since none is in what a digest covers. A way a rotation is made is
in what a digest covers and needs no form either: a holder that does not know it is behind
there, and it weighs nothing in this form where two chains are settled. A kind of event is added
within a form only where it is held to a count event's count, takes no leaf out of a commitment,
and is weighed as a count event where two chains are settled; any other arrives with a form. A
way of showing a signer is used in a log only after an event of that log has named it, signed in
ways known before: the version that adds the way adds the kind of event that names it, or a form
does.

A holder that meets one it does not know never reads it as another, and never takes on trust
what it cannot check. A signer of a kind or shown in a way it does not know counts for nothing
and spoils nothing. A holder is behind on an event, and not settled, only where the event
carries, in kinds and ways the holder can check, as many signers as the event before asks of a
count event, or is a recovery rotation whose authority's signature the holder has checked, or
one under an authority of a kind the holder does not know, whose leaf the event before commits
and whose kept key, carried with it, makes that leaf; and where the event is of a kind the
holder does not know, or is a recovery rotation under an authority of a kind it does not know or
made in a way it does not know. An event that names a device's key of a kind the holder does not
know puts no holder behind, a holder of whole copies as a holder of the roots alone: the leaf is
made from the bytes carried, the event keeps its place by its roots, and that device's signature
counts for nothing there until the holder runs a version that knows the kind. A device of the
person that reads such a key from a whole copy says that a newer version is needed to check that
device. An event that commits an authority of a kind the holder does not know puts no holder
behind: the holder makes the leaf from the bytes carried, as it makes any, checks the commitment
and holds the event. It is behind only where such an authority signs a rotation or backs one.
The holder then holds the log as far as the event before, as it holds a form event whose form it
does not know and nothing after. An event that carries fewer such signers is not valid there,
whatever else it carries: it has no place in the chain, puts no holder behind and stops no
device writing. So it takes as many to put a holder behind as it takes to change the identity,
and one device does not do what the counts say takes two. At a rotation under an authority of a
kind it does not know, what puts it behind is the kept key that makes a committed leaf; the page
that adds a kind says who holds that key before its rotation. Where all that such an event lacks
is signers that are shown under the root in a kind or a way the holder does not know, the holder
notes that the log may have gone on in a way a later version reads, and says so where it shows
the log; the note changes nothing it holds or takes.

A holder that is behind keeps the event it cannot read, marked. It goes on admitting what the
log it holds admits. A drive in that state is shown as behind in `status`, and a device of the
person says that a newer version is needed and writes no event to that log until it runs one,
but for one: a recovery rotation over the last event it reads, which is the way out the next
sentences name and must be open to a device that is stopped. A drive that answers a recovery
claim, below, names no event it cannot read. What the event weighs where two chains are settled
is the same at every version. An event of a kind the holder does not know is weighed as a count
event, which is what a kind added within a form is held to. An event of a kind it knows keeps
its kind's weight: a recovery rotation that names keys of a kind not known, is under an
authority of a kind not known or says it was made in a way not known is weighed as a rotation,
and whether it counts is read from the leaf its digest covers, which asks no knowledge of any of
them. Where a chain the holder can read stands over the one it cannot, the holder takes it,
keeps the event it could not read and the mark, and weighs the two again when it runs a later
version. Where what was written is a number no version gives, every holder is behind there for
good; that takes as many signers as could have withdrawn every device, and what the person has
against it is a recovery rotation over the event before, which stands over it.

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
the event named cannot check until it holds the log that far.

What such a signature carries is one form, whatever is signed. The message signed is the tag of
its kind (RFC 0010), a zero byte, the digest of the event named, 32 bytes, and then the kind's
own bytes: so a signature says which root it was made under, and is carried under no other.
Beside the signature go the byte for the way its signer is shown and what that way carries, as
an event's signature has them: in way 1 the key with its kind and its length, the key's blind
and the six values beside its path. The event named is the latest its signer holds. One device
signs, and for an everyday act that is enough whatever the counts say. The counts are of events,
and of an act outside the log only where a page holds that act to them by name, as RFC 0007
holds the act that asks a storage to remove: such an act carries as many signatures in this form
as the count asks, of which one, and no more than one, may be an authority's, shown in way 2. An
authority signs nothing else outside the log. What a device signs for its person outside the
log, who is shown its key by it, and what a message to a person is sealed to, are RFC 0007's.

Of this, what is fixed once released is what the log fixes and no more: the two ways, by their
numbers, and how a path is checked against an event of form 1. What changes with a new version:
the bytes a signature and what shows its signer are carried in outside the log, which are a
request's and change as a request does (VERSIONING.md); what a kind signs after the digest,
which changes by that kind's next tag (RFC 0010); and a way of showing a signer, added as above.

A signer's key is shown this way to a contact and to no app. A contact then holds the key of
each device that signed an event of the log it holds or a signature sent to it, and of no other
device. It can tell those devices apart, and is shown nothing of how many stand or of what or
where they are. A drive reads the devices from whole copies already and is shown nothing more by
a signer's key. That a contact holds these keys, each the same toward every contact, is conceded
for this form and no further: the signatures and the way a signer is shown are beside the
digest, so a way that shows a contact a key made for it alone, or that enough signed and not
which, arrives as a kind, with a form where it needs another root, in the log the person already
has. At a contact's door the handshake is as it was, the pair's key for the hour and no
device's: a signer's key crosses inside the channel, with what it signed.

**A log made for one host is signed as the identity's is, and carries the same counts.** Where a
page builds a log of a person's for one host, a name, so that two hosts of theirs hold no key
and no identifier in common, that log is held to this page as the identity's log is, and three
rules are stated here so that no page builds one otherwise. No key stands for a name. Its events
are signed by the person's devices, each by a key that is that device's for that name and is on
that device alone, shown under that log's own signers' root; nothing is signed, opened or made
under a key that is the name's and no device's, and every device the identity's log admits signs
for each name. It carries the same counts by the same rule: an event that writes counts in the
identity's log is written, with those counts, to each name's log, so what two must change in the
identity's log one device does not change at a host. And an act that takes two signers takes two
at each name: the device that signs second signs one event for each name, and is shown them, in
words, as one act with each program named. A recovery rotation of a name's log is under an
authority the person's recovery method makes for that name, under no count, and says how it was
made, as it is and does in the identity's. A name's log says its form as any log does, and its
form is raised as the identity's is. So each host is shown whether its tenant's acts that change
their identity take one device or two, and the form, each alike at every host of that person:
that is conceded, in the row for the counts and the form. How a device's key for a name is made,
what a host is handed in place of the identity, and how a recovery reaches every name, are for
the page that builds names.

**What the log shows of time and of devices is settled here.** Of time, nothing: no event covers
or carries a clock, a date, a duration or a time zone, and events are ordered by their sequence
numbers. A holder learns when an event reached it and nothing of when it was written; a host
that keeps those times keeps a dated history of the changes below, and no rule here stops it. Of
devices, a holder of whole copies, which is a device of the person or a host that admits by the
log, reads each device's key and kind and the order in which each was admitted and withdrawn,
from the first; no name, no make, no platform and no place is in an event or beside one. A
holder of the roots alone, which a contact is to be, reads the kind of every event, and so, in
order, each change of the devices, though not which way, each addition of a recovery method,
each recovery, and each change of the counts and of the form; and the keys that signed, as
above. Every holder reads the counts and the form, how many recovery methods a log commits and
the kind of each, and for each the key it shows and the digest of the key it keeps, which are
the same wherever that method is committed; and from a recovery on, the key it was made by and
how it was made, which is which kinds of backer stood beside it and never who. Each of these is
on the concessions page, and a later form, or a version that gives a way of making a rotation
its number, that would show a holder more says so there before it is written.

**One chain, and how two are settled.** A chain that extends another replaces it. Two chains of
which neither extends the other part at the first event they do not share. On each, one recovery
rotation is weighed: the first the chain holds at or after that event. It counts only if the
last event the two chains share already committed the authority that signed it. An authority
added after the parting counts for nothing against a rotation that counts, and no later rotation
is weighed in its place. A chain that holds a rotation that counts stands over one that does
not, strictly and whatever backed either: a recovery by an authority the log had committed is
not outranked in this form by a device's signature, by a later authority or by which was written
first. Between two that do not, a chain that holds a recovery rotation at or after the parting
stands over one that holds none, and where neither holds one the counts are weighed: the chain
whose first unshared event needed more signers, by the counts the last event the two share
carries, stands over one whose event needed fewer. Between two first unshared events that needed
as many, one that is a form event stands over one that is not; and otherwise the chain whose
first unshared event has the lower digest, as bytes, stands. Every weighing of signers, of a
form event and of digests is of those two events and of no other on either chain. What an event
needed is what it was held to above, its kind's count, or a count event's where it changes the
counts and that is more; both are read from what digests cover, so every holder weighs alike.
Where both hold a rotation that counts, or both hold only one that does not, neither stands over
the other, and this form does not say which a side keeps: that is the rule of the version the
side runs. It is conduct and not validity, so both chains are valid at every holder and two
sides may keep different ones. Every version's rule is held to four things. It reads only what
its side was shown and when, by that side's own clock. It asks no other holder. It never leaves
a chain for one the order above stands it over, and it moves between two the order leaves equal
only toward a backing, above, that it honours. And it prefers by nothing a writer can make
larger at will. The first release's rule is version 1's, below: seven days before a side acts on
a recovery made alone, and 30 in which an answer made beside a device is taken. A side that
holds the chain that does not stand replaces it, from the parting on, once it is shown the one
that does. The order is this form's; how soon a side acts on what it is shown is its version's,
and no version ends on a chain the order stands another it was shown over.

A parting is settled by the rule of the form in force at the last event the two chains share,
and a later form says how each of its kinds is weighed under the rules before it. A form event
needs as many signers as any event of form 1 can, and stands over an equal. So a device that had
not been shown a form event and writes beside it, over the same event before, does not write its
person's log back into the form it knows. A device that lags by more than that parts the chain
beneath the form event, at an event that is not one, and that is an ordinary parting between
equals, which the digest decides: the person's devices then write the form event again. A
recovery rotation that counts stands over a chain that holds a form event as it stands over any,
and the log is then in the form that rotation is in until its devices raise it again. So no
lowering is a rule along a chain; across a parting it holds where the form event is the event
parted at, and no further. One thing is kept for a later form to say: how a holder of a form
event of that form settles a parting beneath that event. It may settle one by authorities
committed above the parting, which form 1 never does, and by how a rotation was made; and it
changes the order above only for a side that holds its form event. Every holder that reads past
a form event knows its form, and one that does not is behind there, so this page fixes how a
written event is checked for good, and does not fix for good how a parting beneath a later
form's event is settled by those who hold that form.

What an event committed is read from its commitment, which its digest covers: it committed an
authority if a path from that authority's leaf reaches the root. An event that sets a commitment
carries what makes each leaf under it and is not valid unless they make that root, and a
recovery rotation's digest covers the leaf of the authority that signed it, whose kept key is
carried with its signature and is checked against the leaf before the signature is. So no two
holders of an event differ on what it committed or on who signed it. No event but a recovery
rotation takes an authority out of the log's commitment, which a holder checks, above, so a
rotation that counts at one parting counts at every later one it still follows, and standing
over never runs in a circle, among any number of chains. So a side that has been shown each of
them, in whatever order, holds one that none of the others stands over, and where the rule
leaves no two of them to the side that holds them, that is the same chain at every drive and
device. A device whose event was replaced writes its change again and tells its person, and a
responder that replaces part of its chain tells an initiator it admits.

**A holder shown two chains keeps both and tells its person.** No witness stands over a log at
the first release. A witness is a party the design does not trust, and one that a person chooses
arrives later, by a form. The rule a holder follows is this. Shown two chains for one identity
of which neither extends the other, it settles them as above and keeps both: the chain it takes,
and of the other a beginning, which is the events from the parting on that it was shown, with
their signatures, in a row. It keeps 64 of them. Past the 64th it keeps every event shown it by
a device it admits by the log it holds, or by a responder it checked, below, and every event it
has itself held, for as long as one of three things is so: the chain it holds does not stand
over that chain; the side honours the backing of the first recovery rotation that chain holds
from the parting on, below; or the chain is one it left at a recovery less than 30 days ago. Of
what an initiator it has not admitted shows it, it keeps no event past the 64th from the parting
as that stands at the showing. Where the chain shown follows, past the parting, a chain the side
left at a recovery less than 30 days ago and keeps, the 64 are counted from where it leaves that
chain as the side held it when it left it, which nothing shown since moves; the side keeps them
for as long as it keeps the events beneath them, and reads no device from them for what a
storage gives, below. Such an initiator shows it at most 64 events, which join the log it holds
or such a chain as the side held it, below, so every recovery rotation it can show lies within
the 64. So while one of the three is so, a side keeps every recovery rotation it was shown of
that chain and every event beneath it, whatever their number and whatever their size: no
rotation goes unkept there for what lies beneath it, and no bound in bytes is set on a chain.
What it then keeps of a chain is a chain, with no event left out between its first and its last,
so it weighs what it keeps as the order weighs any chain. A chain of which none of the three is
so, which is one the chain it holds stands over, it counts again: it keeps the first 64 events
from the parting, and, where the first recovery rotation the chain holds from the parting on
lies past them, that rotation with the day it was first shown, and no event between the two. The
order reads, of a chain, the first event it does not share and the first recovery rotation from
there on, and no event between, so the side weighs such a chain as it weighed it whole while the
parting lies among the 64. It does not act on a rotation it keeps so, and gives it to no one,
since the events that check it are not there; shown the chain again, it knows the rotation and
its day. An event it does not keep is to it an event it has not been shown, which it takes when
it is next shown, as the order has it; and a recovery rotation it does not keep, which is one
past the first in a chain it counts so, is first shown when it is next shown. The bound is on
what a holder keeps and never on what it takes at a showing. It refuses no chain for its length,
and it weighs a chain and acts on it as it is shown it, whole, before it keeps any of it; how
much it reads at a showing is what a device it admits sends, which is the handshake's to bound,
below, and not this rule's. The parting is with the chain it holds, so when it leaves that chain
it counts again what it keeps of each chain, from where that chain parts from the one it then
holds, among the events it holds at that moment. It counts a chain again, too, when the chain it
holds comes to stand over it, when it stops honouring its backing, and when the 30 days end.
What it keeps past the 64 is bounded by the logs it took as its own and by what devices it
admits and responders it checked showed it. Of events that neither showed it and that it never
held, it keeps no more than 64 of a chain that it does not take, for at most 16 chains, whoever
writes them and however many. It keeps them beside the log for as long as it holds the log, for
at most 16 such chains. Where another is shown and 16 are kept, it drops one: first a chain that
holds no recovery rotation and that the chain it holds stands over; then one that holds a
rotation and that the chain it holds stands over; then one of every other chain it may drop,
which are the chains the order leaves equal to the one it holds, the rotations it is holding
that are not the first of their standing, and a chain it keeps marked. Among each of these it
drops the last shown first. A chain is shown when it, or a beginning of it, was first kept; and
it is ordered by when its first recovery rotation from the parting on was first shown, where it
keeps one, and then by when the chain was first kept. It never drops the chain it holds; a
rotation it is holding through its seven days, where that is the first it was shown of its
standing; the first it was shown whose backing it honours, among the chains that the chain it
holds does not stand over; nor a chain it left at a recovery less than 30 days ago, which is one
it left when it acted on a recovery it held or moved between two equals, and may be more than
one. A rotation's standing is read on the rotation, which is on the chain through it and no
further: chains that hold one rotation hold it as one, and the first of them kept is the one
never dropped. Standings are not classes, since the order can leave one rotation equal to each
of two of which one stands over the other. So the first of its standing is read between pairs: a
rotation a holder is holding is the first of its standing unless one it was shown earlier, which
it is holding and never drops, is left equal to it by the order. The chains it never drops can
number more than 16 before it drops. Where every chain it keeps is one it never drops, it drops,
of the rotations it is holding, the last shown of those that another it is holding stands over,
other than the first whose backing it honours; and where there is none of those, one of the
chains it left, other than that one. Of these it drops first one that is closed, the last it
left. A chain it left is read here as the side held it when it left it, which nothing shown
since moves, above. It is closed where no answer written over that end would be taken: where it
holds a recovery rotation from where it parts from the chain the side holds, and the side is not
holding that rotation through its seven days; or where the first recovery rotation the chain the
side holds has from there on counts there and is one the side leaves for no equal, below. An
event shown over that end since, by whoever shows it, closes no chain. Where none is closed it
drops the one that parts from the chain it holds furthest from the inception, and of two that
part at one event the one it left last. Standing over never runs in a circle, above, so
rotations of which no two are equal stand in one line and each of them but one is stood over by
another: there is always one to drop, and it keeps no more than 16. So whatever it is shown it
never drops a rotation it is holding that is the first of its standing and that no other it is
holding stands over, nor the first whose backing it honours. And whatever it is shown or brought
to leave, it drops a chain it left at a recovery less than 30 days ago only where that chain is
closed, or where 14 others it left so, none of them closed, part from the chain it holds at or
before the event where that one parts. An answer over the end of each of the 14 would be taken
in the place of the same rotation as one over its own, or of a rotation that the chain dropped
itself holds: no chain is dropped for what lies past where it parts. It counts each chain it
drops and each it is shown and does not keep, a chain dropped twice twice, and tells its person
the count. It tells its person. A device shows that a second chain was shown, the event at which
the two part, which stands and why, and, of a rotation of the same standing, that someone else
holds one of their recovery methods. A drive has no way to its person but through their devices:
in the frame that names the latest event it holds it says how many such chains it keeps, and it
gives them to a device of that person that asks inside the channel. And it goes no further. A
holder gives what it kept to no one else, a contact's device to no one but the person whose
device it is, and no holder asks another what it holds. What is given is the events themselves,
which whoever receives them checks as it checks any. Not decided here: the bytes of that count
and of the request.

**In version 1 a recovery made alone waits seven days, and an answer made beside a device is
weighed for thirty.** This is the first release's rule for what the form leaves to a version,
above. It is conduct: it changes no event, no byte and nothing of which chain stands over which,
and a later version changes it as a version changes what a device does. A side is a drive, a
mailbox or a device that holds the log, the person's own or a contact's. Each side keeps, by its
own clock, when it was first shown each recovery rotation, and each signers' root it has had in
force with when that root was replaced there. A side counts days it has itself seen pass: a
clock set forward ends no hold early, and one set back opens no period again. A root is in force
at a side while the chain the side holds ends under it. A side names a root by the event that
set it, and never by its 32 bytes. An inception, a recovery rotation and a device event each set
a root, a device event whether or not its change is applied, and every other event is under the
root the event before it is under. So a chain ends under the root the last such event in it set,
and a root is replaced at a side when the chain it holds comes to end under a root another event
set, whatever bytes that one carries. Two events that carry the same 32 bytes set two roots, and
each is in force, replaced and in reach by its own event and by no other's. The root a backing
device is shown under is the root the event its rotation is written over is under. A side that
first takes a log whole, at pairing or at enrolment, has had in force only the root that log
ends under, and holds every recovery in it as settled: it leaves none of them for an equal. A
side honours a rotation's backing where the signers' root the backing device is shown under is
in force at that side, or was replaced there less than 30 days ago, or is reached from such a
root by events that are no recovery rotation, each checked as any event is; the backing is
current where that root is in force. A backing a side does not honour it holds for none, as it
holds a value it does not know.

An event that is no recovery rotation is acted on when it is shown, as the order has it. So is a
recovery rotation whose backing is current, which is every rotation a person makes at a device
that stands: the one that saving the words makes, a replacement of the words, and a recovery
beside a device. Any other recovery rotation that extends the chain a side holds, or that the
order stands over it, is held for seven days from when that side was first shown it. For those
days the side goes on with the chain it holds: it admits what that chain admits, a device the
held rotation also names among them, and takes that chain's further events; and by the held
rotation it admits no device and hands none anything it keeps. When the seven days end the side
acts on the rotation if the order then stands it over the chain the side holds. So a person who
has lost every device waits seven days at each side, counted from when that side was shown their
recovery, and a person at a device that stands waits for nothing.

A side holds a rotation through its days whatever lies beneath it. Of the events from the
parting, or from the end of the chain it holds, through the rotation, it keeps every one, above,
for as long as it holds the rotation. So when the days end it holds all that the act takes:
nothing a side keeps or drops puts off an act, no rotation it is holding waits to be shown
again, and none goes unheld for the number or the size of the events beneath it. The days run
from the first showing, for a chain of one event as for one of any length. The events beneath a
rotation are written by the keys of the devices under that chain, as many as the count there
asks, and a recovery authority alone writes none of them; and the parting falls where the chain
the side holds was written. So how much lies beneath a person's recovery can be another's doing,
and nothing in this rule rests on its being little. What a side is shown is the door's to bound,
below, and not this rule's. A device it admits, or a responder it checked, shows it a chain of
any length, which it keeps as above. A device it has not admitted shows it at most 64 events
that join the log, below, which lie within the 64 it keeps of any chain, or that join a chain it
left at a recovery less than 30 days ago, which lie within the 64 it counts from where it held
that chain to, above. And a recovery made with the words alone is written over an event of the
log of the drive its claim is made at, below, and is one event past the parting there, whatever
was written beneath it. So one case is left, and it is the door's: a person who holds no device
a side admits, whose chain lies more than 64 events past that side's log, or past what that side
held of a chain it left at a recovery less than 30 days ago, where no claim serves. That is at a
mailbox, which answers no claim, and at any side for an answer made beside a device that wrote
64 events or more the side was not shown, or more than the door's bound holds, which no claim
carries. Such a person is where the handshake leaves a device it has not admitted, below. This
rule does not put them there: of what such a device shows, a side keeps all that the door
carries. What such a device may show past those 64, and what a side keeps of it, are left open
together, below.

Where the order leaves two rotations equal a side keeps the one it holds, but for one move,
which it makes once at a parting. It leaves a rotation it acted on without honouring a backing
for an equal whose backing it honours, as soon as it holds both and keeps, with every event
beneath it, no rotation first shown it seven days ago or more that stands over that equal, and
without holding the second through seven days. An equal that such a rotation stands over it
would leave at once, by the order, for a rotation that does not stand over the one it held and
whose backing it need not honour; an answer is no way to that one, and the side keeps the
rotation it holds. It never leaves a rotation whose backing it honoured when it acted, nor one
in a log it first took whole. So when a side is shown a chain, and when a period of its own
ends, it makes the moves this rule gives, one after another, and stops where the rule gives
none. Until it drops a chain or counts one again it comes back to no chain it left since that
showing or that end: by the order it goes only to a chain that stands over the one it holds,
which never runs in a circle, above, and a rotation it took between equals it then leaves only
to go on past it, or for an equal that parts before it. Once it has, the same is so from there
to the next chain it drops or counts again. It drops or counts again, at one reading of its
clock, no more times than it keeps events: what it drops or counts away is to it not shown,
above, and it is shown nothing while it moves. So its moves end, and they end where the rule
gives none. So an answer made beside a device prevails at a side for 30 days after that side
acted on the other recovery, where the device stood at that side until then, its answer is shown
there, and the side keeps no rotation, shown it seven days before, that stands over it. It is
shown there for those 30 days however far the chain the side left runs past the parting, while
the side keeps that chain, above, and where the device's chain, its answer with it, lies no more
than 64 events past what the side held of it, or than the door's bound holds, below: the device
is one the side has not admitted, and the side counts from where it held that chain to, above.
After the 30 days the side keeps what it has. A device of the person that learns a side acted on
a rotation that replaced its chain writes its answer over the last event of its own chain, where
its key is under the root that chain ends under: a side that held that chain to its end had that
root in force until it acted, and a side that held less of it reaches that root by the chain's
own events. Between two rotations it is holding, of which it honours the backing of neither or
of both, a side acts on the one it was first shown and keeps the other beside it. Of two it was
shown at one reading of its clock, the one it was shown first is the first shown: what a side
holds is decided by what it was shown, when, and in what order. It prefers by no digest, no
length, no number of signers or of events, and nothing else that whoever writes a rotation
chooses: of what it is shown, length weighs nothing in whether a side holds a rotation, in when
it acts on it, or between two it holds.

A holder that is behind at a recovery rotation, above, has not acted on it, and no period runs
for that rotation there. Shown a rotation of the same standing that it can check, it treats that
one as it treats any, by its backing, and keeps the one it could not check beside it, marked. So
between a rotation it checked and one it could not, a side holds the one it checked. When it
runs a version that checks the marked rotation, it counts that rotation as first shown on that
day and weighs the two as it weighs any two equals of which it holds one.

A storage keeps the two periods for what it stores as well as for whom it admits. From when it
is first shown a rotation it holds until it acts on it or leaves it for an answer, it removes
nothing it stored and puts nothing in place of the sealed copy or of a tree as each stood when
the rotation was shown, on the word of either chain: what is replaced or removed in those days
is kept beside what stood. After it acts on a recovery it held, which is every recovery whose
backing was not current there, and after it moves between two equals, it keeps for 30 days all
it stored under the keys that stood before, the earlier sealed copy beside the new one and every
earlier tree; for those days it refuses an ask to remove any of it, whoever signs the ask and
however many, and gives what it kept, to read and not to change, to a device the chain it left
admitted. It reads those devices from that chain, which it keeps from the parting on for those
days, above, as the log it held, and from nothing else it keeps; and it does so for each chain
it left at a recovery in those days that it keeps. The devices such a recovery admits make new
keys at once and file what is new under them, and they seal what was filed before under the new
keys only when 30 days have passed since they were admitted, by their own clocks. So a person
who answers within the 30 days finds what they filed before the recovery under the keys their
devices hold, and opens it. Nothing else is put off: after a recovery whose backing was current
where a storage acted on it, and after every removal of a device, new keys are made and what was
filed before is sealed under them at once.

**While a recovery is held, the side that holds it says so to every device of the person.** A
side that holds a rotation through its seven days tells each device of the person that it
admits, in the frame that names the latest event it holds, as it tells of any second chain, and
gives the rotation to a device that asks. A device that is told shows its person at once, and at
every unlock until the hold ends or is answered: that a recovery was made with their words and
with no device this side counts as theirs, the day this side was shown it, the day it will act,
and that the person answers it from this device with their words, by `identity rotate`. Where
the person does not hold their words, it says that no answer of theirs will stand at that side,
the day, and what they can do before it: make each drive whole on a device; replace their words,
where their devices are as many as the count asks, which makes keys no earlier copy opens; and
say a new identity to each contact. In `status` a drive that holds a recovery is shown with both
days. A side that has acted on a recovery it held gives, for the 30 days after, to a device the
chain it left admitted, where it connects, the rotation it acted on and the day until which an
answer beside a device is taken there, and `status` shows that day. A device of the person
connects at each unlock to each drive and mailbox it holds for them, and carries what one told
it, and an answer its person writes, to each of the others. The device a held rotation names is
told, where it connects, that the rotation is held and the day the side will act, and nothing
else; the bytes of that answer are with the handshake's others, not decided here. A contact's
device is a side as a drive is: it holds a recovery of someone its person knows for the seven
days, says so where it shows that person, and tells no one else.

**A drive admits a device by the log, and by nothing else.** A drive holds an identity's log
from enrolment, when the enrolling device gives it, and keeps no event for an identity it holds
no log for. In its payload a device names the identity it acts for and the latest event of that
identity's log it holds, by sequence number and digest. The responder checks the initiator's key
against the log it holds for that identity. If the log admits the key, the responder's first
frame says so, names the latest event it holds and says how many chains it did not take it
keeps, above, and each side then sends the other the events of its chain the other lacks, from
where the two part; a responder whose log then withdraws the initiator closes. If the log does
not admit the key, or the responder holds no such log, or the payload names no identity and the
key is not one the responder admits without a log, below, its first frame asks, in one form
whatever the reason, for the events the initiator holds, and the initiator's answer begins with
one byte, its kind, and four bytes, most significant first, the number of bytes that follow.
That number is at most 1,048,576, the answer crosses in as many frames as it takes, and a
responder closes on one that says more, having read no further: it is all a responder reads from
one it has not admitted. Kind 1 is its events: the latest of them, each with its length before
it, as many as that bound holds and at most 64, or none where it holds none. Kind 2 is a
recovery claim, below. A responder closes on an answer that has no kind byte, or any other. The
responder checks that the events join the log it holds, or a chain it left at a recovery less
than 30 days ago and keeps, at an event it held of it, above, each to the one before by its
digest, before it checks any signature, and may close on an answer that is slow to come: this
page sets a wait on the first frame alone. It keeps those events that extend or stand over what
it holds, and of those that join a chain it left what a holder keeps of them, above, and checks
again. If the key is now admitted it says so, as above; if not, it closes. It closes in one way,
and to an initiator it has not admitted it sends no event and does not say whether it holds the
identity or where its log stands, except to a recovery claim, below. A device whose admission
lies further past a drive's log than 64 events, or than that bound holds, is admitted there once
a device the drive admits has connected. A drive keeps no row for a device, and is never told of
one by another. A mailbox (RFC 0007) is a second kind of responder beside a drive: it holds what
is sent to a person until a device of theirs collects it, keeps no drive, and admits a device by
the log as a drive does, by this paragraph and by nothing else. A mailbox keeps no row for a
device either. It answers no recovery claim: it closes on an answer of kind 2 as on any kind it
does not serve, and so says to no one it has not admitted whether it holds an identity. What it
keeps from a device is the key to ask that device hands it for itself, which is in no log and
admits to one channel, which says whether something waits and closes, below.

A responder is checked by what the initiator already holds for it. A drive is the key the device
enrolled its storage under, or the key on the line its person gives at a recovery, which is
the storage's. A mailbox is the key the device enrolled it under, or, for a device that
recovers, the key on the mailbox's line in what it recovers. Another of the person's devices is
a key among the devices their log names. A contact's door is the key the pair derives for the
hour, below.

**A host a device started on its own machine is admitted there with no code carried.** A code is
carried by a person from one machine to another, and the six digits let that person see that the
two machines hold one exchange. Where a device admits a host it set up on the machine it runs
on, there is no second machine, and its person types no code. This holds only where the device
started the host's program itself, on its own machine, at its person's asking, in the act that
admits the host or in one before it; holds the host's key from that program's own answer when it
was set up, kept on the device since, and refuses any other before anything is handed; runs the
ceremony on that machine alone, with its offer at no relay and no frame of it leaving the
machine; and compares all six digits each end derived, ending where they differ. The device hands
the code to the host itself, over the channel it started it with. The person's yes is their own act:
the one that asked for the host and, where the host was set up before, the one that asks for it to
be admitted. No host is started or admitted without it. A host the device did not start is not
covered, on that machine or on any other. No frame of the ceremony changes, and what is admitted is
what a carried code admits and no more. A host on any other machine, on whatever network and however
near, and every device, is admitted by a code a person carries, the six digits that person compares
and their yes, as they are. That ceremony is pairing's own, which this page does not state.

- *Why.* The code carries an offer between two machines and the digits show a person that
  nothing stands between them. Here no path runs between machines and the key is held
  beforehand, which the digits never gave; the digits are compared all the same.
- *Not built.* The reference admits no host this way.

**A host that answers an ask is the initiator, and the answer admits nobody.** RFC 0007 has a
device, or a machine that holds only a person's words, ask the network it is on where its host
is, and has a host at home answer by this handshake. The host opens the connection, so it is
the initiator, and the responder's key is the one the ask was made for: a device's key that a
log the host holds admits, or the key a recovery authority shows, in its Montgomery form, which
the host holds from the event that commits it. The pattern is not changed. The host's payload
names no identity and no event and carries the address the host listens at and the host's own
Ed25519 key, which the responder takes only where its Montgomery form is the key the pattern
delivered. The responder
sends no frame after the third message: it asks for no events and states no versions, and both
sides close. The pattern delivers the host's key to the holder of the responder's key and to no
one else, and shows the host that the asker holds the key the ask was made for. Nothing is
admitted by it on either side. A device then dials its host under the key it already held, and
closes on an answer from any other. A machine that holds words dials under the key delivered,
and what it takes there is what a recovery claim gives it, below, and no more. To a host it has
found and has not yet proved, that machine presents a static key made for that connection
alone, and the device key its rotation names is first shown to the host whose sealed copy its
phrase opened.

- *Why.* The pattern keeps its initiator's key from everyone but the responder it named. At
  home the side whose key must not be shown to a stranger is the host, so the host begins.
- *Not built.* The reference does not yet read on a Mac which network the Mac is on, so a Mac
  makes no ask (RFC 0007).

**Who stands at a door and is in no log.** The operator of a mailbox or of a storage acts for no
identity. Its payload names none, in the place the identity would be, and the mailbox or the
storage admits it by its own set of operators' keys and never by a log. A device that holds only
a recovery authority names none either, since it cannot name the identity it acts for. Each
tells the two apart by the key and by nothing in the payload: an initiator that names none and
whose key is not an operator's is asked for its events as any initiator a log does not admit is
asked, which is where a claim is made, and is sent nothing an operator is sent. A key to ask
(RFC 0007) is in no log either. A device hands it to its person's mailbox inside a channel this
handshake made under that person's device key, which the log admits; its payload names no
identity and holds, where the device waits under a wake label, the value that label is made from
for each relay, at most 8 (RFC 0007); and the mailbox admits it by the key, at the door it holds
for that key, and to nothing a log admits to. The mailbox's first frame to it says that the key
is admitted, names no event, says whether something waits and says whether the values it held
were those now handed (RFC 0007): the place of the latest event holds none, no events are
exchanged, nothing of a log is sent, and the mailbox closes the channel. The payload is padded
to one length whoever sends it, a device, an operator or a device with a claim to make, so the
handshake does not tell the path one from another. A gateway is paired by a person and holds
none of that person's data keys. The log names only devices that hold them, so a gateway is
admitted by the pairing of the person who paired it, at that person's devices and nowhere else,
by the key and with no identity in its payload, and reaches no drive. A contact's door runs this
handshake under the keys the pair derives for the hour, the initiator's and the responder's
both, with no identity in its payload. A responder knows the door by the key the first message
opened under, and admits there the key the pair derives for the initiator and no other. Neither
end shows the other a device's key in the handshake, and a mailbox that keeps the door for its
person answers there under the hour's key that person's device gave it, as a device would: at
the label made to be handed to a mailbox, where the key admitted is the one the pair made for
that door (RFC 0007).

**A request of a kind a side does not know is answered, and the channel stays.** Inside a
channel this handshake makes, once the responder has admitted the initiator, the responder's
first frame and the events the two then exchange, above, are not requests and are written as
they are; requests begin after them. Only the initiator makes requests, and the responder
answers: a side that has something to ask of the one that opened a channel opens a channel of
its own. That is so in every channel: in none does a side send a frame that was not asked for. A
mailbox that has something to tell a device sends it no frame: it knocks at the device's relay
(RFC 0007), and the device opens a channel. An answer may wait: a storage holds one request, to
be told of a change, for at most 240 seconds before it answers (RFC 0007), and what it then
sends is the answer to that request and nothing else. A request made in a
channel admitted under a key to
ask is answered not known. The rule is so at a contact's door, which is the pair's channel, at a
drive, at a mailbox, and between a person's own devices alike. A request begins with its kind,
two bytes, and then its length, four bytes, the number of bytes that follow; each is written
most significant first, and neither depends on the kind. A request is at most 1,048,576 bytes
after its length, for every kind there will be, so what is larger is sent as more than one
request, and a responder closes on a request that says more, whatever its kind. Every answer
begins with one byte, in the same place in every channel and for every kind, and one value of it
is not known, which the golden encodings fix; the rest of an answer is its kind's own. A
responder that reads a request of a kind it does not know answers it not known, that one byte
and nothing more, and keeps the channel; a mailbox that keeps a door for its person does the
same. The requests a mailbox knows and those a storage knows are two sets, beside the golden
encodings: a mailbox knows a mailbox's and a storage a storage's, so a request for a drive made
of a mailbox, and one for what waits made of a storage, is answered not known by this rule and
by no other. The answer is the same whatever the kind and whatever followed it. The responder
passes over the request by its length, acts on nothing in it, keeps nothing of it, and reads the
request after it as it reads any. Answers are given in the order of the requests they answer, so
the one who asked knows which request was not known. The one who asked takes not known as that
side's answer for that kind on that channel, and for nothing else: it is not a refusal of the
person, and it changes nothing the asker holds of them. So a kind of request added after the
first tag meets a side that does not know it without a second form of any channel, and is added
as VERSIONING.md has a request added. The versions each side states, above, say which meanings
and encodings the two share; a kind one side does not know is not a version, and this answer is
what it gets. A page that adds a kind says what its asker does on not known. Before the
responder has admitted the initiator nothing here applies: a responder closes on a frame that
has no kind byte, or any other, as above, and a recovery claim is answered and closed on as it
is. What the answer tells is told to one the responder admitted, and to no one else: that this
side does not know that kind. Where a person's devices, or their mailbox or storage, differ in
what they know, one who is answered differently at one door at two times can tell that more than
one build answers there.

**Recovery keeps its door, and the door opens less.** A device that holds only a recovery
authority, the phrase or a guardian's, is not among the identity's devices, and cannot write the
rotation that makes it one without the event its rotation is to extend and the sealed copy a
drive keeps. It holds the drive's key, from the line its person gives, and it does not
hold the identity, which no phrase derives. So its payload names no identity and no event, the
drive's first frame asks for its events as it asks any initiator a log does not admit, and the
device answers with an answer of kind 2, which carries a claim in place of events: the kind of
the authority it holds, the key that authority shows, the digest of the key it keeps, and a tag.
The tag is the 32 bytes HKDF-SHA256 yields from an exchange between the Montgomery form of the
key shown and the drive's ephemeral value of this handshake, with the handshake's hash, the 32
bytes Noise calls `h` once the third message is read, as its salt and the ASCII bytes
`kotton-recovery-claim` followed by the 32 bytes of the key shown as its info. Nothing is
signed, and the drive could have made the tag itself, so it holds nothing it can show anyone.
The hash covers both ephemeral values, the drive's key and the device's, so a claim answers one
connection and is of no use on another, from another device or to another drive.

The log already lets a drive check it. An event's recovery commitment is a root over the leaves
of the identity's authorities, and the event that sets a commitment carries what makes them. The
three values a claim carries make one leaf. The drive makes the exchange from its side, closes
as on any refusal if it yields all zeros, and checks the tag. Then it looks in each log it holds
for the event to answer from, among the events it can read: the last event that commits that
leaf, by a path to the commitment itself and not by the list carried beside it, and after which
the log holds no recovery rotation, or holds a first one whose authority that event did not
commit. That is the last event over which a rotation by that authority extends the log the drive
holds or stands over it. An event that commits the leaf and is followed by a first rotation
under an authority it also commits is passed over, since a rotation written there would be left
to the side that holds the log. A claim that passes both is answered with one frame for each
such log: the identity, that event by sequence number and digest, the path that shows the leaf
under that event's commitment, and the sealed copy. Each frame also says the tenancy that
identity holds at the drive: the drive finds what it answers with by the claim alone and reads
no name from the device. The tenancy is the drive's word, and nothing the phrase commits covers
it. The device takes the one in the frame whose sealed copy its phrase opens, as the name to say
to that drive, and keeps none from another frame. Where the device calls anything it keeps by
that name, it does so only once the phrase has opened that frame's copy, and never in place of
what it keeps of another identity. A device may refuse a name it cannot keep, and a refusal
changes nothing. A drive that knows no such field says none, and the device then asks its person
for the name to say to that drive. Then the drive closes. A claim that fails
either is closed on as any initiator the drive does not admit is closed on, having been sent
what each of them is sent and no more; and since the tag is checked first, one who does not hold
the key it claims learns nothing from how long the drive took. With the answer the device writes
its rotation, which names its own key, and connects again as a device that holds an event the
drive lacks; where more than one log answered, its own is the one whose sealed copy its phrase
opens. Once the drive holds the rotation the log admits the device, the drive sends it the rest
of the log, and the device checks from the inception what it could not check before.

A device that holds the identity's log makes the same claim at its drive before it rotates. Where
the drive answers, one of the two logs must be the beginning of the other and the longer is rotated,
under a sealed copy the words open, the drive's or the device's own. Where nothing answers as that
drive, or it answers no claim for the words, the device opens the copy it holds and rotates the log
it holds, and offers the drive the rotation when it next reaches it.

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
  stand at two it writes no event alone. Where the counts stand at one it can write an event of
  its own: where its chain parts from the person's over events that needed as many, the lower
  digest decides, so it may stand; and it can add a recovery authority of its own and rotate
  under it, which stands over a chain that holds no recovery rotation and shuts the person's
  devices out, until the person writes a recovery rotation. An event that is not a recovery
  rotation retires no key against its holder, who can part the chain beneath it. Where the
  person's rotation is under an authority the log committed before that holder added one, and is
  written over an event from before that addition, it counts and the holder's does not, beside
  it or beneath it, whoever moved first. Written over an event that already commits the holder's
  authority it shares that event with them, both count, and which chain a side keeps is its
  version's rule. RFC 0003's `identity rotate` is what a person has against a device in someone
  else's hands, and it is not a race where their phrase was committed before that holder's
  authority and their rotation is written beneath it. Where that holder has added an authority
  and not rotated under it, the event a drive names to a device that holds only a phrase already
  commits that authority, and whether it should name the one before the addition is left open
  (#55).
- What the rule costs is the identity whose recovery authorities were all added by the key that
  was taken: none lies beneath where that key's holder can part the chain, and the rule does not
  help it. The holder parts the chain before the first was added, no rotation counts on either
  side of that parting, and which chain a side keeps is its version's rule. Where the holder's
  own authority lies beneath the person's in a history both share, because it was added first or
  because its event had the lower digest and the person's devices wrote theirs again above it,
  the rule is against the person: the holder's rotation counts and theirs does not, at every
  drive, whoever was shown first. What is left to them is to part the chain beneath that
  addition with their devices' keys, as many as the count there needs, where neither rotation
  counts and a side's version decides, and a person who holds only a phrase cannot do that. An
  authority the inception commits lies beneath every parting, which is why an inception always
  commits one, above; a person who discarded their words is where this bullet began. In the
  reference today an identity is made with no authority and gains its phrase by an event its
  first device signs, so there this is every identity whose first device is taken.
- The rule ranks authorities by when the log committed them. A recovery rotation in the
  reference commits one key and drops every other phrase and guardian, but only from the events
  after it: one committed earlier is not retired against its holder by a rotation under one
  added later, since its holder parts the chain beneath the addition, where the later one counts
  for nothing; RFC 0003's line for `identity rotate` is corrected to say so. And a rotation
  written over an event that already commits another holder's authority shares that event with
  them, so both count; the rotation that ends that holder is written over the last event before
  their authority was added.
- Two rotations of the same standing are not settled by this form: each drive and device keeps
  the chain its version's rule keeps, above, and they may differ. Two that both count are two
  holders of one authority, and a phrase two people hold has two owners, as the threat model
  says of it; or two authorities the last shared event both commits; or one person's two
  rotations, the first over an event that commits another holder's authority and the second
  beneath it to end that holder, where the second stands over the holder's chain and not over
  the person's first. Two that do not count are two authorities each added after the parting. A
  side never ends on a chain that another it was shown stands over, so where two sides differ it
  is between chains the rule leaves to their holders, and nothing a version reads decides more
  than that. A window the log carried, which every holder would apply alike, could decide
  between two of the same standing; form 1 carries none, and one arrives with a form and its
  rule, if it is designed. Version 1's two periods are each side's own and are in no event.
- Whoever holds a recovery authority can shut every device out of every drive at once, by a
  recovery rotation that names only their own. Nothing in form 1 makes a holder wait before it
  acts on a recovery rotation: the form carries no contest window, and whether a side waits is
  its version's rule: in version 1, seven days for a recovery made alone and none for one made
  beside a device that stands. This is a power that holder did not have at a drive before: the
  threat model says a recovery unpairs no device at a node, and that paragraph changes when this
  is built. It is also what taking an identity back from a thief requires, and where the
  person's rotation counts and the thief's does not it takes it back whoever moved first.
- What version 1's rule costs, each of them what a person loses. A person with no device waits
  seven days at each side before anything of theirs opens, however sure they are of their words.
  One who holds the words is handed the sealed copy by a claim before any rotation (above), so
  the seven days keep them from what a storage stores and from standing as the person, and not
  from the keys that copy holds. A person whose words are in another's hands, and who does not
  answer from a device within 30 days of a side acting on that other's recovery, which is 37
  days from when the side was shown it, loses the identity at that side, and keeps what their
  devices hold whole and nothing a storage keeps for them; what the other read in the days
  between the side acting and the answer stays read. A person who holds their words and no
  device, against one who holds the words and a device that stands, loses at once and
  everything: that recovery is made beside a device, is not held, and locks again what was
  filed. A person who recovered with the words alone after a device was lost can be answered
  from that device, by one who has since come by the words, for 30 days after each side acted,
  and loses the identity at that side if so; after the 30 days the device answers nothing. A
  device withdrawn less than 30 days before still backs a recovery a side honours, so a person
  answers one made beside it only within its seven days. A side that is shown the person's
  recovery late counts its own days from then, and a side that first takes a log whole keeps the
  recovery in it against every equal, so a contact paired by a chain keeps that chain. Two
  recoveries made alone are settled by which a side was shown first, and two sides may differ.
  And each period is the side's own to keep: a host that runs other software can act early or
  remove what it was to keep, and the concessions page says what that costs. Where any of these
  ends against the person, what is left is a new identity, said to each contact.
- One whose recovery claim passes learns, before any rotation, that the drive keeps the
  identity, its identifier, one event's sequence number and digest, which bound the length of
  its log, at most how many authorities it commits, by the length of a path, with hashes over
  the others' leaves by which an authority already known can be recognised, and no device's key.
  Asked again it learns whether the log has moved, and no drive counts the asking. The landlord
  learns that a holder of the authority asked and when, the key of the device that asked or, at
  a host found by an ask and not yet proved, a key made for that connection (RFC 0007), and no
  address it asked from but for a device set to dial that storage (RFC 0007), and holds nothing
  that shows any of it to anyone else. A listener on the path can tell a claim's connection from
  another by the lengths of its frames, and learns nothing of whose it is. The claim's exchange
  asks one new thing of a responder: it keeps its ephemeral value until it has read the frame
  that answers its first, and no longer.
- What the claim does not settle. The device extends an event it cannot check until the drive
  sends the rest of the log. A drive names an earlier event than its latest where the rule gives
  one, and the rotation parts the chain there and stands over the ordinary events written since;
  the device cannot tell that from a drive that names the wrong event, an earlier one to drop
  what was written since or a later one where its rotation is left to the side that holds the
  log. A guardian's claim is answered with a sealed copy no guardian opens, since the copy is
  sealed under a phrase. And a device the log admits can replace the sealed copy a drive keeps:
  replacing it is an everyday act, one device's, since the copy is replaced at every change of
  keys and one device has to be able to keep it current. The person is told so where the copy is
  spoken of; what would keep an admitted device from replacing it is left open, below, and the
  stronger rule is not given up.
- A landlord learns the whole history of the person's devices, each key and the order in which
  it was admitted and withdrawn, from the first. Before, it learned the devices introduced to
  it. Two landlords of one person hold the same log and the same device keys, and can tell they
  serve one person. That is true today, since each holds the identity's log from enrolment, and
  it is so of a mailbox's landlord and a storage's alike (RFC 0007).
- A contact who holds the person's log, to check their devices' signatures by it, is to hold the
  roots and the keys that signed: no other device's key, and no salt, without which no key can
  be tried against a root, not one a reach note has shown it either. A root is 32 bytes whether
  it is one leaf or the top of many, so it shows no count, and no two roots are alike, since
  each has its own salt. What the copy does show of the devices is which events name them: that
  the inception and each recovery rotation name some, and how many device events lie between and
  where, each of them one change and not which way. The digests are the same at every holder of
  the log, as the identifier is. A signer's key is shown under a signers' root by a path of six
  values whatever stands, so it shows nothing of how many keys lie under that root; the counts
  show how many of them an act needs. The copy also shows the kind of every event, the recovery
  methods the log commits and the key each shows, as above. What a device gives a contact of the
  log, and when, is not decided here: the seam is a log for each holder, derived from the
  identity's, and it is the recovery copy's question as much as the handshake's.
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
  recovery authority shows is now such a key: it signs beside a device, takes part in a claim's
  exchange and, where its holder asks a network for a host (RFC 0007), answers a handshake as
  its responder's key. The key it keeps does none of these. A device's key and its host's make
  the exchange a knock of that ask is derived from. The known analyses of one key in both uses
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
  one. A person whose words are saved and who loses one of two devices removes it from the other
  with the phrase. One who loses every device recovers by a rotation, as before. A person whose
  words are not yet saved or were discarded is at a count of one and is told so. And a person at
  two with one device and no words left changes nothing of their identity again: the counts ask
  for what they no longer hold, which is said to them before they save.
- A holder of the log reads one value of the counts in this form, whether the acts that change
  the identity need one device or two, and the event at which it changed, and so that the person
  had saved their recovery words by the event at which it went to two, and whether they have
  lowered it since. Each host that holds the log is shown that, alike at every host; a log made
  for one host, where a page builds one, carries the same counts by the same rule, or one device
  would change at a host what two must change in the identity's log. It is conceded, as is a
  contact's holding the keys that signed.
- A signature made before a change of the devices and checked after it is refused, whoever made
  it, since a holder of the roots alone cannot tell a key that still stands from one withdrawn.
  Its signer makes it again. That is so of every device event, an admission as much as a
  removal: what a person's devices signed and had not yet delivered, a reach note among them, is
  refused by a holder of the event until it is shown again under the new root, and one already
  taken is kept. A contact goes on sealing to the receiving keys of the note it took until the
  next arrives (RFC 0007); what this asks of a message sent and collected later is with how a
  message shows its sender, which RFC 0007 leaves open.
- A holder that does not know the form a log has moved to, or a kind of event, of key or of
  authority in it, holds that log as far as the event before, and goes on admitting what that
  much of the log admits, a device withdrawn since among them, until it runs a version that
  knows it, as a drive that lags does today. It is behind, and it keeps the event it cannot
  read, marked, through whatever it settles meanwhile. It takes as many signers to put a holder
  there as it takes to change the identity, each in a kind and a way the holder checks; fewer is
  not valid there and stops nothing. A person's own device in that state writes nothing but a
  recovery rotation over the last event it reads, and an equal event that a device writes beside
  a form event it was not shown does not stand over it. Where what was written is a number no
  version gives, the log goes no further at any holder until a recovery rotation over the event
  before.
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
  rotation on its key is shown. For a phrase's authority that is of no use to anyone without the
  phrase, since the key is a pair and a signature under it rests on the hash as well; a second
  rotation under it over the same event is then another holder of the phrase, of the same
  standing, which each holder settles by its version's rule. For an authority whose kept key
  rests on one algorithm, which a guardians' may be, a shown key is as strong as that algorithm,
  and a holder the person's rotation has not reached can be shown another first should it fail.
  A commitment can hold a digest that opens to no key, which a device checks when it writes and
  a holder cannot. And an authority added after the inception lies above a parting made beneath
  it, as before.
- What no later form or kind gives back. The events a log already holds are checked for ever by
  the keys and the rules they were written under, so should the algorithm of a device's key
  cease to hold, what stands against one who can sign as that device is the kept key of an
  authority committed beneath the event they part the chain at, and a person who discarded their
  words has nothing in the log that outlasts it. A phrase's authority keeps a pair, so its
  rotation stands while either of two algorithms holds, and every inception a device of this
  version writes commits one. What a set of guardians keeps is for the page that builds them,
  and nothing here fixes it. An identifier is the SHA-256 of its inception for as long as it is
  held. And what a holder has been shown, a key, a count, a form, it holds. The page of what the
  first release fixes lists these with what a person can do.
- An event that one key signed alone can be parted from by that key for as long as the log holds
  no recovery rotation above it, whether or not the key has since been withdrawn: its holder
  writes another event over the same one before, and between two that needed as many the lower
  digest decides. Every identity begins with such events: the inception, and whatever its first
  device wrote before the words were saved. The rotation that saving the words makes lies above
  all of them and retires them, and from it on every event takes two signers. A person who
  discarded their words keeps such events for as long as the identity lasts, so for them
  withdrawing a device that signed alone does not retire its key against a parting beneath;
  `device rm` says so, and the page of what is fixed lists it.
- Words not yet saved are kept on the device that made the identity, and while they are, that
  device unlocked is the identity: its holder has an authority beneath every parting, which no
  withdrawal and no rotation takes from them. It is the one loss of a device the log does not
  put right. What bounds it is the person's unlock, a secret in the device's store that is
  deleted with the words, and the person saving them; what tells them is the making of the
  identity and `status`. A phrase is no longer words that were never stored: they are stored on
  one device, sealed, until typed back, and nowhere after.
- A recovery by a phrase carries two signatures, 64 bytes and 29,792, and its kept key is 96
  bytes, once for each recovery, the one that saving the words makes among them. Signing the
  larger takes a device far longer than an Ed25519 signature does, which this page has not
  measured. A version carries SLH-DSA-SHA2-256s for as long as any log holds a rotation under
  it, for an act most people make once or twice. A guardians' authority has no kind until their
  page names one.
- A holder that is shown two chains keeps both and tells its person, a drive through the devices
  it admits, and goes no further. Where two rotations of the same standing are held by two
  people, a drive tells the devices of the chain it took, and the other person learns of it by
  being refused. That is all the first release has in place of a witness: it shows a person a
  second chain only at a holder their own devices reach, and two holders that are never shown
  each other's chain do not learn that they differ. What a holder keeps beside the log is at
  most 16 chains, and of what an initiator it has not admitted shows it, 64 events of each; a
  device the log admits, or a responder the holder checked, can have it keep a chain of any
  length for as long as the chain the holder holds does not stand over it. A device that holds
  only a phrase still takes one drive's word for the event its rotation extends.
- A writer can carry a signers' root that the devices do not make. Every holder still reads the
  same signers from it, and a drive or a device reads no device from the event until a recovery
  rotation names the devices anew; a later device event does not restore it, since its own root
  is over keys such a holder does not take to stand. It takes as many signers as any other event
  of its kind.
- *Not built.* None of the log's form above is built. In the reference today every event carries
  one signature, under an identity's key the first device holds, or under a recovery authority;
  an event's digest covers 216 bytes, that key and a contest window among them, and no signers'
  root, no count and no form; an identifier is carried as its 32 bytes with nothing that says
  how it was made; no event is checked under a device's key, and no key carries a kind or a
  length; the kind that puts a new identity key under the old is still in the form, a recovery
  rotation is two kinds, by its authority, and there is no count event and no form event, and
  there is an event that changes nothing; an authority is one Ed25519 key, shown where it is
  committed, which signs its rotation, and it signs nothing else; a phrase makes one key for a
  rung, under another label; an inception commits no authority, and a phrase's words are shown
  once and kept nowhere; no rotation says how it was made; no side holds a recovery through any
  days, keeps when it was shown one or when a signers' root was replaced, or puts off sealing
  again; no root is filled; a holder that meets what it does not know refuses the event and is
  not behind; a holder keeps nothing of a chain it did not take and reports none; one frame
  holds an initiator's events; the vectors hold the form built and not this one; and nothing
  asks a second device to sign. One kind outside the log is signed by a device's key: a grant to
  an app on a device is signed by its person's device key there, under `kotton-app-grant-v1`
  (RFC 0010), and is checked on that device and nowhere else. The key it is checked by is the
  one the device's own daemon reads, not yet one shown under a signers' root, and the event its
  message names is of the log in the form held today. Everything else a device signs for its
  person outside the log is still signed under the identity's key, and the sealed recovery copy
  is among it: the device that makes a copy signs it there, under `kotton-recovery-copy-v1` (RFC
  0010). A sealed copy still lists an entry it calls the identity key, above: the copy written
  once this is built lists none, and lists the seed of the receiving and sending keys, sealed as
  the device key is, which no copy holds today (RFC 0007).
- Left open, each a follow-up and not a reason to wait: whether a contest window, should one be
  designed, is to decide between two rotations of the same standing; whether a drive should
  name, and `identity rotate` write over, the last event before any authority was added after
  the one the rotation is under, at the cost of the events since, so that a device that holds
  only a phrase is not handed an event where another holder's rotation counts beside its own,
  which is #55; how guardians make a claim together, and what it opens for them; what keeps a
  device the log admits from replacing the sealed copy; the bytes of the payload, of a claim and
  its answer, of the frames that follow and of the log's events, which the golden encodings fix,
  with how a side names the events it holds and cannot make whole; the kinds of request inside a
  channel, and the value that says not known; what a drive keeps of what a device wrote while an
  event that admitted it stood and was then replaced; how a contest window would bear on a
  recovery rotation's reset of the devices; what a device a side has not admitted shows it, and
  what the side keeps of it, when its chain lies more than 64 events past that side's log, or
  past what that side held of a chain it left at a recovery less than 30 days ago, and no other
  device goes first, without which a person with no device a mailbox admits is not shown there,
  nor an answer made beside a device that wrote 64 events or more the side was not shown, or
  more than the door's bound holds, which is #154; how a drive's own key is replaced; rekeying a
  channel that stays up; padding and timing, which the threat model names as not covered;
  whether a responder should remember first messages so a recording tells nothing; a witness or
  a standing that expires, should the wait above prove too long; how one device asks another of
  its person's to sign, and what the second is shown; how guardians sign an event beside a
  device; whether a count should say which devices, and not only how many; how the pairing of a
  gateway, and its end, reach the person's other devices; a version for the pairing payload,
  which #12 asked of this page and which is pairing's to state; a log for each holder, with what
  a device gives a contact of the log, and whether a signer's key need be shown to a contact at
  all; a kind of guardians' authority whose kept key does not rest on the algorithm a device
  signs by; what a holder does with a kind a later version no longer writes; when a device
  offers its person a form event; a kind of event that changes nothing and takes one signer,
  which a later form adds if it is wanted; the bytes by which a drive says how many chains it
  did not take it keeps, and gives them; and how an identifier is written for a person to read.

## Reaches

- `kotton-protocol`: the type crates gain the handshake's messages, the recovery claim and its
  answer, the answer not known, and the log's device event; the golden encodings carry, inside
  one channel, a request of a kind not known, its answer, a request of a known kind answered
  after it, and a request that says more than the bound, closed on; the tenant-device types of
  #20 are not moved in, since the message they carry ends. In this pull request: RFC 0002's
  paragraph on the handshake and RFC 0003's line for `device rm` are corrected as above; the
  threat model's row for a landlord is corrected for what is already true, that it holds the
  identity's log, the keys of the devices it was told of, and the address a device dials it
  from; and `rfcs/README.md` asks of an RFC what #12 asked of this one. The threat model's rows
  for a landlord, for a person holding the phrase and for someone with your device, and the
  processes page's transports, change when the system does. By amendment, for #49, #50 and #53:
  RFC 0003's line for `identity rotate`, RFC 0002's sentence on what a drive accepts and RFC
  0002's Reaches line for `kotton` are corrected. By amendment, for who signs an event: RFC
  0010's row for a log event is corrected, with the length of what a digest covers; the
  concessions page gains a row for the keys a contact holds, a row for the counts and the form a
  holder reads, and a row for what a holder of whole copies reads of devices and recovery
  methods; and `design/fixed.md` lists what the first release fixes, each with why, beside what
  changes with a version and what with a form. By amendment, for what a device signs and opens
  outside the log: this page says what a signature outside the log carries, that a log made for
  one host is signed by devices and carries the same counts, that the sealed copy lists no
  identity key, and what the first release rests the pair on, an implementation that is not
  audited; by amendment, for what the first form fixes of a recovery: this page says that a
  rotation's digest covers how it was made, that an inception commits at least one authority of
  any kind and a commitment at most 255, that committing a kind not known leaves no holder
  behind, that a length is four bytes, and that two rotations of the same standing are left to a
  version's rule held to four things, with RFC 0010's row and `design/fixed.md` corrected for
  each; by amendment, for version 1's rule: this page says how long a side holds a recovery made
  alone, for how long and under which root it takes an answer made beside a device, what it
  keeps beside the chain it holds, what a storage keeps and refuses to remove after a recovery
  it held, and what each side tells, with `design/fixed.md` and the concessions page corrected
  for each; by amendment, for what an event carries: this page says the order and the bytes of
  what is carried beside a digest, and `design/fixed.md` lists it; RFC 0007 says what is signed,
  what a message is sealed to and the three forms the first release fixes beside the log, which
  `design/fixed.md` lists; and the concessions page gains a row for the note a contact is sent,
  a row for the seed a person's devices share and a row for the implementation the pair rests
  on. The threat model's line for a contact changes when this is built. RFC 0003's lines for
  `identity create`, `recovery` and `rotate` are corrected for words kept until saved and for a
  form with no contest window. The vectors, which RFC 0006 holds for events and which are made
  again in this form, carry: each kind of event in its 208 bytes with the list of its fields,
  the digest and the signatures; an event signed by a device, shown in way 1, and one signed by
  an authority beside a device, shown in way 2, each as a whole copy and with the roots alone,
  with the list of what is carried beside the digest; a recovery rotation with the key its
  authority kept; a signature in a way not known, stepped over by its length; a kept key carried
  by an event that is no recovery rotation, bytes after the devices, and authorities or keys out
  of order or twice, each refused; each root from its leaves, one leaf, an odd row and a filled
  row among them, and an empty commitment, refused; a phrase to its three keys and its leaf; a
  rotation whose kept key does not make the leaf, one that commits its own leaf, and an event
  that drops a leaf, each refused; an inception that commits two authorities, one that commits
  255, and one that commits 256, refused; an inception that commits an authority of a kind not
  known, held and not behind, with its leaf from the bytes carried, and a leaf of a kind that
  keeps no key; a rotation under an authority of a kind not known, held behind; a rotation made
  beside a device, with that device's signature, and the same without it, refused; a rotation
  that says 255 and one that says a value not known, each held behind and ranked no better than
  one made alone; an event of another kind with a value there, refused; a key and a signature
  each with a length of four bytes; an identifier with a first byte not known, and two alike but
  for that byte, unequal; an event of a kind not known with enough signers, held behind, and one
  with too few, refused; a kind not known against a count event at a parting; a form event
  against an equal event, and one that names a lower form, refused; a pair with one half
  failing; an event longer than a frame; counts of zero, of three and unequal, refused; a
  rotation that saving makes, and the two ways of replacing the words; and FIPS 205's own
  vectors for SLH-DSA-SHA2-256s, passing, with a signature of each of two implementations
  verified by the other. The threat model changes when this is built: that removing a device
  does not retire its key against a parting beneath and a rotation does; that words not yet
  saved on a device are the identity; what the log holds against a break of the way devices
  sign, and what follows a first recovery; what a contact and a host read of a log; and that a
  device with only a phrase takes one drive's word for the event it extends. It ships in the
  minor version that names this RFC.
- `kotton`: the handshake over QUIC and over a circuit, in place of mutual TLS as the bearer of
  identity, answered in the user daemon with `kquicd` carrying its frames; an operator admitted
  by the operator set of the program it operates, a gateway by pairing and named in no log, a
  contact's door under the pair's keys for the hour, and pairing's socket under a certificate
  made for the connection; a device key for each person on a device; the log's device event, the
  inception and the recovery rotations naming keys under a device root their digests cover, with
  the salt and the keys beside it in a whole copy, which is checked against the root, and the
  root alone in a copy that verifies without them; the rule for two chains, with a recovery
  rotation's digest covering its authority's leaf and an event that sets a commitment refused
  unless what it carries makes it; every event signed by the person's devices, as many as the
  count its predecessor's digest covers for its kind, each signature with its key, blind and
  path under the signers' root, an authority beside a device where one stands in, the count
  event and the form event, no event that changes nothing, one kind of recovery rotation, which
  says how it was made, the form byte in what a digest covers and no contest window, an
  identifier carried with the byte that says how it was made, a kind and a length with every key
  and signature, a signers' root filled to 64, an authority as a shown key and a kept key that a
  phrase derives apart, with its leaf, the kept pair with SLH-DSA-SHA2-256s, an inception that
  commits a phrase's authority, the rotation that saving the words makes and the counts of two
  it writes, the two ways of replacing the words, the words sealed under a secret of their own
  until typed back and what a device keeps and hands on of whether a method is held, a holder
  left behind only by enough signers and keeping what it could not read, the events of chains
  not taken kept and reported, a device that is behind writing nothing, an event and an
  initiator's answer carried across frames, and no key that is the identity's in the log; the
  first frame's wait, and the kind byte of the frame that answers the ask; the recovery claim as
  an exchange and a tag, in place of the signature a certificate carried, checked against the
  event the door answers from and answered with that event's name, a path and the sealed copy in
  place of the whole log; admission by the log at a mailbox, at a storage and at a device, with
  the row for a tenant's device and the message that introduced one removed. Nothing is
  released, so no identity or log is carried over: the inception's digest changes with what it
  names. The reference's issue is opened when this lands, and #64 closes under it.
- `kotton-mailbox` and `kotton-storage`: each admits a device by the log and its operator by its
  own set, and accepts the handshake over whatever it can listen on.
- `kotton-cli`: `device rm` says what the wait is and when to rotate, `identity rotate` says
  when its rotation will not stand, `status` shows a drive whose log is behind and says the
  counts and the form in force, whether the words are saved, not yet saved or discarded and what
  each means, and a second chain where one was shown; the making of an identity says what words
  not yet saved are, `device rm` says what a withdrawal does not retire where the words were
  discarded, `identity recovery replace` replaces the words either way and says what each
  leaves, `identity recovery check` says whether typed words match and keeps nothing, an act
  that leaves one device at counts of two, saving the words there, a withdrawal or a recovery,
  shows its warning and waits for it to be acknowledged, and each verb that two must sign says
  who must sign before it asks.
- `kotton-relay`, `kotton-gateway`, `kotton-portal`, `kotton-dist`: nothing.
