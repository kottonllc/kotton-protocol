# What the first release fixes

A first release decides some things for good. This page lists them, so that each is decided on
purpose and none is found out later.

What is fixed is narrow, and it is two things. The first is the events already written in an
identity's log, and how each is checked (RFC 0005). An event that is written stays written and
is read by the rules it was written under. The second is four forms beside the log, which the
build of another person, or a person's own store, reads (RFC 0007): they are listed after the
log's rows, each with what of it is fixed and what is not. Nothing else of a person's is fixed
by this page: not a document, not what a message or a record says, not what they will file next,
and not what their log will hold next.

What a person can move is wide. Their recovery words, the kind of key a recovery is made by and
the level of that key are each replaced by a later rotation. Their devices' keys are replaced by
an admission and a withdrawal. What future events carry, and the rules they are read by, are
changed by a later form of the log, which the person's own devices raise. The rows below say,
for each thing fixed, why it must be, what a person can still do, and what would have to be true
for it to change. Nothing is on the list without a reason, and a change that would add to it
says so here, in the pull request that makes it.

The list is what the design fixes once RFC 0005 is built as written. The reference does not
build it yet, and nothing is released, so nothing below is fixed today: see *Not built*, at the
end.

## Fixed: the events already written, and how each is checked

| What is fixed | Why it must be | What a person can do | What would have to be true to change it |
| --- | --- | --- | --- |
| An identity's identifier: one byte, the form of its inception, then the SHA-256 digest of that inception, 33 bytes compared whole (RFC 0005) | the identifier is what every contact, drive, grant and record names a person by, and a digest cannot be made again from other bytes. An identifier that changed would be a new identity to everyone who holds the old | nothing is asked of them while SHA-256 holds. For a day on which it does not, nothing is designed and room is left: the events after a form event are a later form's and can cover what it needs of the events before. Past that, a person makes a new identity and tells their contacts | an identifier that exists stays as it is. A later version makes new identities under another first byte, which is why the byte is there |
| The inception as written: the first device's key, through its roots; the recovery authorities it commits, at least one and of any kind, of which a device of this version writes one, a phrase's, of kind 1; and its form | it is what the identifier is the digest of | everything it sets is replaced by later events: the device's key by an admission and a withdrawal, and the recovery words, their kind and their level by a rotation, the first of which saving the words makes. What a rotation does not reach is a parting of the chain beneath itself, which is settled by the authorities committed there. A person who discards their words unseen has no rotation to make, and is told that this is for good | the event stays as written. What it leaves in force is the person's to replace |
| How a recovery by a phrase's authority of kind 1 is checked: that its phrase is 24 words, how the phrase makes its three keys (the 32 bytes BIP-39 gives its words, HKDF-SHA256, the three labels, the kind and the rung), that its kept key is an Ed25519 key and an SLH-DSA-SHA2-256s key, and that a rotation by it counts only if both signatures check (RFC 0005) | words written on paper must, years later, make the keys the log committed; and every holder must agree on whether a rotation already written counts | replace the words, the kind and the level by a rotation: `identity recovery replace`, with the old words or without them. From that rotation on the person's recovery is whatever the version then writes | kind 1 is read as it is for the rotations written under it. Another algorithm, level or way of making keys is another kind, added with a version, and a person moves to it by a rotation |
| How an event already written is checked, by the form it was written in: for form 1 the 208 bytes a digest covers and their order, the byte among them by which a recovery rotation says how it was made, the tag they are signed under, SHA-256, how the device root, the signers' root with its fillers, a commitment and an authority's leaf are made, the numbers of the kinds of event and what each may change, the order of the counts and the values one may take, the four bytes of a length, the order and the bytes of what is carried beside a digest, and the bounds on what an event carries, 255 authorities under a commitment among them | a log is checked from its inception by every holder, for as long as it is held, and two holders that checked one event by two rules would hold two identities under one identifier | raise the form: the events after a form event are read by the later form, and one recovery rotation moves every key to kinds a later version names. The events before stay as they are | a written event is checked as it was written. A later form changes any of these for the events after it |
| How two chains are settled where the last event they share is in form 1, by a holder that knows no later form: the rule, when a holder is behind, and what an event it cannot read weighs. A recovery rotation that counts stands over one that does not, strictly, whatever backed either. Which of two rotations of the same standing a side keeps is not fixed: it is its version's rule, held to four things (RFC 0005) | every holder must settle alike, those that never run a later version among them, or one identifier would name two logs | recover: a recovery rotation whose authority was committed beneath a parting stands over whatever devices wrote there. Raise the form: a later form states how those who hold its form event settle a parting beneath it, which form 1 leaves to it | for a holder that knows only form 1 the rule is form 1's. For holders of a later form's event, that form says |
| A key that signed an event alone can part the chain at that event until a recovery rotation lies above it, withdrawn or not | what was signed cannot be unsigned, and between two events that needed as many signers every holder must choose alike, which is by digest | save the words: the rotation that saving makes lies above every event one key signed before it, the inception's among them, and from it on no event is one key's alone. A person who discarded their words keeps such events, and is told so | a rule that retired a withdrawn key against a parting beneath would be a later form's to state for its holders, as above |
| One state that nothing undoes: one device, counts of two, and the recovery words lost | at two every change to the identity takes a second signer, and that person holds none: no second device and no phrase. Were one device able to lift the rule, the rule would hold nothing against a device in another's hands | before it happens: heed the warning shown before any act that leaves one device at counts of two, check the words with `identity recovery check`, add a second device, or replace the words while two stand. After it: the device goes on acting as it did, and admits no device, replaces no words, lowers no count and raises no form. The person is told this before they save | for a person already in it, nothing: no version and no form reaches them, since raising a form takes what they no longer hold, and a new identity is what is left. The rule that leads there, that saving writes counts of two whatever stands, is a device's in this version and changes with a new version, for those not yet in it. A rescue by waiting is another thing: a rule every holder would apply, with a duration in it, so it would arrive with a later form, and is not designed |
| How a log in form 1 leaves form 1: a form event that names a higher form, signed by as many of the person's devices as a count event, which stands over an equal event where the two are the first events two chains do not share, and nothing that lowers a form along a chain | a holder that knows only form 1 checks the event that leaves it, so that event is form 1's to define; were it open to a host, a build or one device, whoever held that could move a person's log | raise the form while their devices' keys hold. Where a device's key no longer holds, recover by the kept key of an authority committed beneath, and raise it then | for a log in form 1 this is how it leaves. Each later form states how a log leaves it |
| The numbers once given: of a form and its tag, of a kind of event, of key, of authority, of showing a signer and of a way a recovery rotation is made, and an identifier's first byte. Each is one byte with 255 values to give, 255 itself kept back to say that a number goes on in the bytes after. None is given to anything else | a holder that does not know a number must never read it as another, and a log that used one may be shown to a holder years later | nothing is asked of them | a number given stays given. What it costs is a number |
| Every form and every kind under which an event was written is still read, SLH-DSA-SHA2-256s among them | a log that holds one is still someone's identity, and no version can know that none is left | move their keys to the kinds a version writes; a version tells them when a key of theirs is of a kind no longer written | a kind could cease to be read only if no log held an event under it, which nobody can establish. So each form and each kind is added sparingly |
| RFC 0006's rule for which bytes are an Ed25519 key and which a signature under one, for the kinds form 1 names | two holders that differed on one signature would differ on which chain stands | move to another kind of key when a version names one | keys of that kind are read by that rule. A changed rule is a new kind |
| What a holder has been shown, it holds: the keys of the devices that signed toward a contact, the kind of every event, the whole log and when each event arrived at a host, the counts, the form, the key a recovery method shows and, from a recovery on, the key it was made by and how it was made | a copy cannot be called back | withdraw a device and admit it again under a new key; replace the recovery words, which commits new keys; leave a host. None takes back what was held | it is why what the log shows each holder is decided in form 1 and written on the [concessions](concessions.md) page |

## Fixed: four forms beside the log

Each of these is read by a contact's build, which a person cannot change, or by a person's own
store for as long as they keep what is in it. What is fixed of each is its numbers and what
each number means: a number once given is given to nothing else, and a reader that meets one it
does not know refuses it and never reads it as another. So each is extended by a new number,
with a new version, and never by changing what an old one means.


| What is fixed | Why it must be | What a person can do | What would have to be true to change it |
| --- | --- | --- | --- |
| A reach note's list of receiving keys: an entry is a kind in one byte, a length, a key and a span of hours; kind 1 is two X25519 keys, one that is sealed to and one that is sealed by, with how a seal is made between them, and under it a message, a channel copy, a share, an acknowledgement and an answer carry no signature and a grant and a note carry one; an entry of a kind a reader does not know is refused and never read as another; kind 255 carries two more bytes of its number before its length; a span is at most 168 hours; a note names no hour more than 90 days ahead; a reader takes any count and holds at most 32; a note carries a list of the person's door keys for that contact, at most one of a kind, kind 1 an X25519 key; a pair's doors are made from the highest kind both people's standing notes list; a contact passes over an entry of a kind it does not know, and does not take a note in which it knows none; a note, and nothing else, is also taken in a channel at the pair's door, sealed to no receiving key; a contact drops the keys made under an earlier set of a person's devices when it takes a note made under a later; and a sender with no key in span does not send (RFC 0007) | a contact's build reads the list and seals by it, and a key that one build read as one kind and another as a second would be sealed to by a rule its holder does not open by | nothing is asked of them. Their devices choose how the keys are made, how long each lasts within the bound and how often a note goes, and move to another kind by listing it beside the old for as long as a contact of theirs does not know it | kind 1 means what it means for as long as a note lists it. Another algorithm, a key for each device, or a thing its person chose to sign, is another kind, added with a version and listed beside kind 1. A longer span than the bound is a later form of the note, under its next tag |
| The answer that asks a sender to seal again: that it is a kind of thing handed, names a seal by the envelope's own key and by nothing inside it, carries a note, and is sealed as anything handed is and is not signed; and that a sender acts on it only for a message still waiting in its outbox, and seals only to a key of a note it has taken; and that an acknowledgement and an answer are neither acknowledged nor answered, and what either holds names no person (RFC 0007) | both ends are other people's builds to each other: one makes the answer and one acts on it. An answer a sender read more widely would let whoever makes one choose what a sender seals to | nothing is asked of them. A message that is not taken after the bound stays in their outbox and goes again when they say | the kind's meaning stays. How many times a sender seals again, when a device answers and what a person is shown change with a version |
| A message's id: that it is made by the sender, is inside the seal and nowhere outside, is kept through every seal of the message, and is what an acknowledgement names (RFC 0007) | a message sealed twice must be filed once, by a recipient on any version, and an id outside the seal would let a host join the two seals | nothing is asked of them | an id that exists stays as made. Where an id sits inside the seal changes with a version, for messages made afterwards |
| The filed record's form 1: its form in one byte, what it is, the other person's identifier, the id, what was handed as the bytes that were sealed, and one byte that says whether a signature follows, with the signature and what showed its signer where it does; that what was handed unsigned holds none and nothing in its place, and a filed grant keeps its own; that it is sealed under the data keys as every record is, with no transport seal and no receiving secret kept; and that a reader leaves a record of a form or a value it does not know unread and unchanged (RFC 0007) | what a person filed is theirs for as long as they keep it, so a version that could no longer read it would take it from them, and one that rewrote what it could not read would do the same | keep, export or delete what they filed, as any record. Nothing of it is opened by a receiving key, so replacing those takes nothing from their history. A message they filed holds no proof of who sent it, and no version adds one to it | a record filed in form 1 is read as form 1. A later form takes the next number and is written beside it, never in place of a record already filed |

## Changeable only for identities made later

- What an inception commits. An inception is the first event of its log and follows no form
  event, so no version and no form changes it for an identity that exists. Form 1 asks of an
  inception only that it commit at least one authority, of any kind, so a later version writes
  inceptions that commit another kind, or more than one, for identities made afterwards and
  under the same first byte of the identifier. A person whose identity exists moves to another
  kind of recovery key by a rotation, below, and their inception stays as written.

## Changeable by a rotation

A person does these themselves, in the log they have, under the same identifier.

- Their recovery words: new words in place of the old, with the old words or without them.
- The kind of key their recovery is made by, and its level: a rotation commits an authority of
  whatever kind the version then writes.
- Every device's key, and its kind: a recovery rotation names the devices anew.
- The counts, which every recovery rotation writes.

## Changeable with a new version

These are in no digest, or are what a device does and not what a holder checks. A person gets
the change by running the version, and nothing is asked of their log.

- A kind of key for a device, another signature algorithm or a pair of them among them; a kind
  of recovery authority, a guardians' among them, which has no number until its page gives one.
  Each is carried beside what a digest covers and says its kind. A holder on an earlier version
  is behind from the event that first names a device's key of the new kind, or from the
  recovery rotation that an authority of the new kind signs or backs, and is told so. An event
  that only commits an authority of a new kind leaves it where it was.
- A way a recovery rotation is made, which is a further set of those that back one, with its
  number. It is in what a digest covers and needs no form (RFC 0005). A holder on an earlier
  version is behind at a rotation that carries it and ranks it no better than one made alone.
- Which of two recovery rotations of the same standing a side keeps, within the four things RFC
  0005 holds every version's rule to, and how long a side waits before it acts on a recovery. In
  version 1 a recovery made with the words alone is held seven days, an answer made beside a
  device is taken for 30 days after a side acted, and after a recovery a storage held, what was
  filed before is kept under the earlier keys for 30 days. The numbers and the rule are in no
  event, and a version changes them.
- A kind of event that is held to a count event's count, and with one, a way a signer is shown.
- The counts a device writes by default, and when; what a person is told, and where; how a
  device keeps words not yet saved.
- When a device offers its person a form event.
- A kind of receiving key, a key for each device among them, and what is sealed to it by; how a
  person's devices make their receiving keys, share what they are made from and replace it; how
  a person's devices make a door key, keep its secret and replace it; how long a key lasts
  within the bound, how many days are handed ahead and how often a note is sent (RFC 0007).
- How many times a sender seals again, and how many answers a device gives in a day; a later
  form of the filed record, written beside the first; and a thing its person chose to sign, a
  message, a document or a receipt, which nothing in the first release makes and which arrives
  as a kind of receiving key.
- What a holder keeps of a chain it did not take, and how it tells its person.
- The handshake, its frames and its bounds, by its own version byte (RFC 0005), and every
  request inside a channel.
- What a device gives a contact of the log, and when.
- The implementation that signs and checks SLH-DSA-SHA2-256s. What is written is the standard's,
  provided this implementation makes what the standard says, for which the vectors and a second
  implementation are evidence and not proof; so another implementation, an audited one among
  them, takes its place with no event, no words and no identifier changed.

## Changeable with a later form

These are in what a digest covers, or are rules every holder must apply alike. They change for
the events after a form event, which the person's own devices sign, as many as change their
identity; no host and no build raises a form for them, and none is lowered along a chain.

- What a digest covers, in what order, and how long it is; the hash that makes a digest and the
  roots; how a root is made, and so what a root shows one who is shown a path.
- The kinds of event and what each may change: a kind that changes nothing and that one device
  signs, which form 1 does not have; a contest window, with its rule, should one be designed.
- The values a count may take, which kinds are counted alike, and whether a count names which
  devices.
- The rule that settles two chains from that form on, and, for those who hold the form event, a
  parting beneath it.
- How many signatures, keys and authorities an event may carry and how large a copy of it may
  be.
- A witness that a person chooses.
- What the log shows each holder of time and of devices; a later form that would show more says
  so on the concessions page first.

## Not built

None of this is built in the reference, and nothing is released, so no identity yet exists that
any line above binds. In the reference today an identifier is 32 bytes with nothing that says
how it was made; a digest covers 216 bytes with a key that stands for the identity and a contest
window, and no form; an inception commits no recovery authority, and a phrase's words are kept
nowhere; no key says its kind; a recovery authority is one Ed25519 key, shown where it is
committed; and no holder is ever behind. Beside the log: a reach note lists every device's key
and no receiving key; what is sent to a person is sealed to one key for all their contacts; a
message is known by its envelope's key; and a received message is filed in the seal it arrived
in. The migration that builds RFC 0005 starts every identity afresh, once, and it is the last
time that can be done without the cost this page exists to avoid.
