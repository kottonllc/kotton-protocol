# 0010: Every signature says what it is

## Context

A key in this protocol signs more than one kind of thing. An identity's key signs the events of
its log, a publisher's key signs schemas and apps, a device's key signs notes of where it is
reached, and a relay's key and its operator's sign what a relay is asked and answers. RFC 0006
decides whether 64 bytes are a signature under a key over a message. It does not decide what
the message says it is.

RFC 0004 decided that for one kind. Of a schema's signature it says "What is signed says what
it is": 16 ASCII bytes, one zero byte, and the definition's digest, and a signature over the
bare digest is refused, because a key that publishes schemas signs other things too and a
signature it made over anything else is never a schema's. It left the other kinds.

The other kinds are signed in several forms: some begin with a tag and a zero byte as a
schema's does, some with a tag in another spelling, some with a tag and a newline or a tag and
nothing, and some with no tag at all. No page lists them. So that a signature made for one
kind is never taken for another's rests on each kind's care about every other kind, and a new
kind has nothing to be checked against.

## Decision

**Every signature says what it is.** Each message an Ed25519 key signs under this protocol
begins with a registered tag and one zero byte, and what that kind signs follows. An
implementation checks a signature, by RFC 0006's rule, over exactly those bytes and nothing
else, and refuses one over the bytes without the tag and the zero byte, as RFC 0004 says of a
schema's.

**A tag has one form.** It is the ASCII bytes `kotton-<kind>-v<n>`, made of lowercase letters,
digits and hyphens, where `<n>` is a number written in decimal with no leading zero. A zero
byte follows it, and no tag holds one, so no registered kind's message begins the way another
kind's does: of two tags, the first zero byte of a message falls after exactly one of them.
The `v<n>` is the form of the signed message, as RFC 0004 has it, and not a revision of the
thing signed. A kind whose signed message changes takes the next number, and the earlier tag
is never given to anything else.

**What follows the tag is the kind's own**, bytes or a digest, as its row says. A kind that
signs text signs the tag, the zero byte and that text. The rule changes what is signed and not
what is carried: a tag is not sent beside a signature, since both sides know the kind.

**Every key, whoever holds it.** The rule holds for an identity's key, a device's, a recovery
authority's, an org's, a publisher's, a relay's and an operator's, and for a threshold signature
as for one key's (RFC 0006).

**What is not a signature is not covered.** A label inside a hash or a key derivation is not a
tag of this registry and takes no row: the handshake's prologue, the labels of a device root,
and a recovery claim's tag, which is made by an exchange and signs nothing (RFC 0005). Nor are
the ASCII bytes a message authentication code is made over: such a code is made under a key
both sides hold, so it is no signature, and its bytes are no label of a hash or a derivation
either. The tags of a stand, of an open and of an ask to be carried are such codes (RFC 0007).
The handshake itself is not reached, since neither side signs anything in it.

**The registry.** This table is the registry, and no other page registers a tag. A signed kind
is a row here and a vector in the reference that holds the signed bytes and a signature over
them. A row lands before or with the change that makes the kind sign that way, and until that
change it is named under *Not built*. Before the first release of this repository a row is
added by a pull request to this page; after it, by an RFC that says so.

| Tag | What follows the zero byte | Who signs | Who checks |
|---|---|---|---|
| `kotton-schema-v1` | the definition's 32-byte digest (RFC 0004) | the schema's publisher | whoever registers or reads the schema |
| `kotton-kel-event-v1` | the 208 bytes an event's digest covers in form 1, which the golden encodings fix (RFC 0005) | the person's devices that the log admits, as many as the count for the event's kind, one of whom may be a recovery authority the log commits; for a recovery rotation, the authority whose leaf its digest covers, under the key it kept, and beside it a device of the person's where the digest says so (RFC 0005) | every holder of the log |
| `kotton-app-v1` | the 32-byte BLAKE3 of the app's manifest in canonical form, then the 32-byte BLAKE3 of its code | the app's publisher | a device that installs or runs the app |
| `kotton-kdeviced-auth-v2` | the 32-byte challenge, then the person's identifier, or nothing where the caller names no one | a client that logs in at the device daemon's socket | the device daemon |
| `kotton-app-grant-v1` | the 32-byte digest of the latest event of the person's log that the signer holds (RFC 0005), then the UTF-8 bytes of the grant's envelope without its signature, which the row's vector fixes | a device of the person's, by its device key | the device the grant was made on, at the runner's host side |
| `kotton-recovery-copy-v1` | the 32-byte digest of the event of the person's log the copy was made at (RFC 0005), then the 32-byte key of the recovery authority the copy is filed under, or 32 zero bytes where it is filed under none, then the UTF-8 bytes of the sealed copy without its `made` member, as JSON with each object's keys sorted and no whitespace, which the row's vector fixes; `made` holds `event`, that digest, and `signature`, each in hex | the person's identity, by the key the log names at that event | a storage that is handed the copy, and a device that moves a drive from one storage to another (RFC 0002) |

*Not built.* The device daemon's row, and a log event's row for a log in the form held today.
The log that names devices (RFC 0005) is signed under its row: the reference builds a form of
it, refuses a signature over its bare bytes, and commits its vectors, each the covered bytes,
the digest and a signature. No daemon writes or reads that form yet, and the form the reference
builds is not yet the row's: it covers 216 bytes, an identity's key and a contest window among
them and no signers' root, count or form, and is signed under that key, not yet by a device's as
the row says. Every log held today is in the earlier form, which is signed without that tag
until the change that makes the log name devices reaches the daemons. The device daemon's login
signs `kotton-kdeviced-auth-v1`, a zero byte and the challenge, and reads its person beside the
signature, until its own change. An app grant's row is built as far as the log held today
allows: the event its message names is the latest of a log in the earlier form, and the device
that checks takes its person's device key from its own daemon and not by a path under a signers'
root, until the log names devices. The digest signed is kept beside the signature, so a grant is
checked as the log advances, and is believed until it is taken back or the device key there is
replaced.

**A log event's digest is over what is signed.** An event's signed message is the 19 bytes of
its tag, the zero byte and the 208 bytes, 228 bytes in that order, and the event's digest is the
SHA-256 of the same 228 bytes. So an identity's identifier, which is its inception's digest, is
a digest of a message that says it is a log event. The number in the tag is the log's form (RFC
0005): an event of a later form is signed under a later tag, which lands as a row here with the
RFC that states the form, and form 1's row stays for as long as a log holds an event of form 1.

**The device daemon's login names its person inside what is signed.** Its socket is local to
one repository, and its row is here all the same, so that no two repositories register one
tag. Under that row the person the caller acts for is in the signed message, after the
challenge, and is not a field read beside the signature.

**A kind signed before this page keeps its form until its own change lands.** Each such kind
moves to the rule by its own change, which adds its row or builds the one here; a tag in
another spelling moves to the one form then, so the registry holds one form. A kind whose
earlier form begins with bytes its new tag would extend takes a kind name that does not begin
with the earlier form's bytes. Nothing is negotiated: a build from before a kind's change and
one from after do not verify each other's signatures of that kind.

## Consequences

- A signature is a statement by whoever holds the key, and the bytes signed now say which kind
  of statement it is. RFC 0004's promise for a schema holds for every registered kind by one
  rule, and no longer by each kind's care about the others.
- There is one registry to read. A new signed kind is a row and a vector, and a tag that would
  begin as another does cannot be registered, since every tag ends at its zero byte. After the
  first release a row arrives by an RFC, since a merged RFC is then not edited.
- This page adds no message, no field and no value in the clear, and no signature is made that
  was not made before. It decides what the signed bytes begin with. No handshake, key exchange
  or admission is named by it, and no row of `design/threat-model.md` changes.
- The kinds signed today without a row each gain one by their own change: a grant handed to
  another person (RFC 0007), which is not an app grant's row and keeps its own, the notes to a
  rendezvous and to a relay, a guest's token, the two pairings' records, the browser door's
  signatures, a delivery's acknowledgement, a reach note and a message's sender signature; but
  that RFC 0007 has a message and an acknowledgement signed by nothing, so the change that
  builds that takes those two out of the kinds signed and gives them no row. RFC 0007's three
  are among them: what a door's label signs to stand, what a caller's label signs to open, and
  what an operator signs to ask. They begin with ASCII bytes that carry no number and no zero
  byte, and RFC 0007's sentences are corrected by the change that moves each. One kind RFC 0007
  names is signed by nothing today and is owed a row with the change that builds it: a new seed
  for a person's devices. The answer that asks a sender to seal again is not signed (RFC 0007)
  and is owed none.
- No release of this repository is tagged while a kind is signed without a row, or with a row
  not built. After the first release a row is added by an RFC that says so. Until every kind
  has moved, a holder of two kinds of signature under one key relies, for the kinds not yet
  moved, on what it relied on before.
- A person's devices move together across a kind's change, as they do across the change that
  makes the log name devices (RFC 0005): nothing made before the first release is carried into
  it.
- Left open: the tag of an extension's code, which the reference decides with what an
  extension's signature covers; and whether a later signature suite keeps these tags, which
  this page neither helps nor hinders.

## Reaches

- `kotton`: one change for each signed kind, each with a vector and a test that a signature
  over the untagged bytes is refused, and a check that no signing site builds a message outside
  a registered builder. The log's event comes first, with the change that makes the log name
  devices (RFC 0005); then a grant, the notes to a rendezvous and to a relay, the device
  daemon's login, a guest's token, and the kinds whose tags are respelled.
- `kotton-relay`: its three signed kinds, with `kotton`'s change for each.
- `kotton-protocol`: this page. RFC 0004's sentence stands, and its tag is the first row.
  Before the first release a row is added here by a pull request, before or with its kind's
  change; after it, by an RFC. It ships in the minor version that names this RFC.
- `kotton-mailbox`, `kotton-storage`, `kotton-cli`, `kotton-gateway`, `kotton-portal`,
  `kotton-dist`: nothing of their own; they take `kotton`'s changes.