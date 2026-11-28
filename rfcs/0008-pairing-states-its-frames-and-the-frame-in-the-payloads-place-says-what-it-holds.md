# 0008: Pairing states its frames, and the frame in the payload's place says what it holds

## Context

Pairing is the ceremony by which a person's device admits another party to that person's set: a
second device, a co-signer, a gateway or a vault. RFC 0002 says what it is for, and RFC 0005,
which gave the handshake an admitted device is met by afterwards, left pairing its own ceremony,
its own frames and its own version, and named a version for the pairing payload as pairing's to
state. No page states any of them. The reference runs both sides of the ceremony from one
repository, so its two sides agree by being one program. A gateway and a vault are built in
repositories of their own (RFC 0001) and run the joining side there, and two programs agree only
by a page.

Three things about the ceremony as the reference runs it are not what a page could hold.

- **The frame in the payload's place has two readings.** The admitting device sends there what
  it hands the joiner, or, where it will not record the joiner, a refusal. Nothing in the frame
  says which. The joiner reads it as a payload and, when that fails, as a refusal, so what the
  frame means rests on no payload ever reading as a refusal: a property of every kind and field
  a later version adds, held by a test in one implementation.
- **The payload has no stated version.** The ceremony's first frame carries a number, and no
  page says whether it speaks for what is handed.
- **How a side's key crosses depends on the transport.** Over a relay's circuit each side sends
  a signed record of its key inside the sealed channel; over QUIC the reference reads the key
  from a certificate and sends no record. RFC 0005 decided that pairing's socket presents a
  certificate that carries no identity, and that the key crosses inside the sealed channel.

This page states the ceremony that admits a device, a co-signer, a gateway or a vault: its
frames, in order, with what each side checks and what each end means. The frames before the six
digits are stated as they are, because the frames after them are sealed under what those derive
and one of them is signed over their transcript.

## Decision

**Two sides, and the joiner speaks first.** The admitting device is a device of the person that
holds the identity's key. The joiner is the party being admitted. Whichever side opened the
transport, the joiner sends the first frame. A transport carries the frames as one stream of
bytes in each direction, in order and without loss: QUIC, a relay's circuit, a WebSocket, or a
link such as Bluetooth. On the QUIC path the certificate is the one RFC 0005 gives pairing's
socket, made for the connection, checked by nobody, and read by neither side.

**A frame is a length and its bytes.** Every frame is four bytes of length, most significant
first, and then that many bytes. A side refuses a length over 10485760 and closes. A frame in
the clear is its JSON. A sealed frame is the ChaCha20-Poly1305 sealing of its content under the
channel's key, with no associated data: the ciphertext and then its 16-byte tag. The nonce is
four zero bytes and then eight bytes, most significant first, of twice the count of sealed
frames that side has sent before this one, plus one when the sender is the joiner. So the
admitting device's nonces are even, the joiner's are odd, and the key is made for one ceremony.
A frame that does not open ends the ceremony at the side that read it.

In JSON, a value given below as bytes is an array of that many numbers from 0 to 255, and text
is a string. A value is one JSON value and nothing follows it. A member's name occurs once in an
object. A member this page gives is present, but where this page says it may be absent. Where
this page gives an object's members and no more, a reader ignores a member it does not know,
which is how a later patch adds a field (`VERSIONING.md`). Where it gives a value's cases, a
value that is none of them, one that names a member twice, and one that lacks a member this page
gives are each no frame of this ceremony, and the side that read it keeps nothing and ends; how
a joiner ends on such a handing is said where its checks are, below.

**The frames before the six digits.** Frames 2 to 5 run only where the ceremony has a code.

```text
joiner                                      admitting device
1. -> {"v":1,"sid":16 bytes}
   with a code:
2. -> {"msg":bytes}
3.                                          <- {"msg":bytes}
4.                                          <- {"mac":32 bytes}
5. -> {"mac":32 bytes}
   always:
6.                                          <- {"commit":32 bytes}
7. -> {"eph_pub":32 bytes,"nonce":32 bytes}
8.                                          <- {"eph_pub":32 bytes,"nonce":32 bytes}
9.                                          <- sealed: {"label":text}
   each side shows six digits
10. -> {"mac":32 bytes}                     <- {"mac":32 bytes}
```

`sid` is the 16 bytes that name the offer the joiner answers. An offer is answered by one
ceremony. The first frame 1 that names it closes it to every other, however that ceremony ends.
An admitting device that does not speak `v`, or holds no open offer of that name, closes and
sends nothing. Each side draws a fresh X25519 key and 32 fresh bytes, its nonce, for the
ceremony. The commitment is the SHA-256 of the admitting device's fresh public value and then
its nonce, sent before it has seen the joiner's. The joiner closes if frame 8 does not open the
commitment. Either side closes if the exchange of the two fresh keys yields all zeros.

The transcript is 190 bytes: the ASCII bytes `kotton:pair:v1`, then `sid`, the commitment, the
admitting device's public value, the joiner's, the admitting device's nonce, and the joiner's.
The keys are HKDF with SHA-256. The salt is the SHA-256 of the transcript. The input is the
exchange's 32 bytes, followed, with a code, by the ASCII bytes `kotton:contact-pair:v1:` and the
code's key. Four outputs are expanded, each under its own label: the channel's key, 32 bytes,
under `kotton:pair:enc:v1`; the admitting device's confirmation key, 32 bytes, under
`kotton:pair:conf-issuer:v1`; the joiner's, 32 bytes, under `kotton:pair:conf-joiner:v1`; and 8
bytes under `kotton:pair:sas:v1`. The six digits are those 8 bytes read as a number, most
significant first, modulo 1000000, shown with leading zeros.

Frame 9 is the first sealed frame, the admitting device's count zero. Its label is the name the
admitting device gives itself, and it may be empty; to a vault it is empty. Whoever holds the
offer's 16 bytes, and the code where the ceremony has one, and completes the exchange reads the
label before any comparison. The joiner trims it, keeps at most 64 characters, and shows it
beside the digits where it is not empty. Frame 10's `mac` is HMAC-SHA256 under that side's
confirmation key over the ASCII bytes `issuer-confirmed`, or `joiner-confirmed`, and then the
transcript. Each side checks the other's and closes if it does not check.

**Who is asked about the six digits.** A side sends frame 10 once its person has said the digits
on the two screens are the same, and unasked only as this paragraph says. The admitting device
sends frame 10 unasked only where it holds, by another way than the offer came, a pin of the
joiner's key; it has then learned nothing of who answered until frame 11 has held under that
pin, and but for frame 10 it sends nothing after frame 9 before it. A joiner that is handed
nothing that opens anything, a vault or a gateway, may send frame 10 unasked where the ceremony
ran with a code, and shows the six digits all the same, since the admitting device's person
compares against them. A device or a co-signer that joins asks its person. A code alone excuses
no admitting device, and a pin a joiner holds is a further check and excuses no comparison.

With a code, frames 2 and 3 are the two messages of SPAKE2 over the Ed25519 group, as version
0.4 of the RustCrypto project's `spake2` computes it, with the code's bytes as the password, the
admitting device as its side A under the identity `kotton:contact-pair:issuer:v1`, and the
joiner as side B under `kotton:contact-pair:joiner:v1`. The code's key is its 32-byte output.
Frames 4 and 5 are HMAC-SHA256 under that key over the ASCII bytes `issuer-pake`, or
`joiner-pake`, and then `sid`. Each side checks the other's and closes if it does not check, so
a wrong code ends the ceremony before any digit is shown, and the offer is closed by then. The
golden encodings hold the exchange's bytes, and with them each message's length.

**The frames after the six digits.** Every one is sealed. They run in this order on every
transport, and no frame is left out on any.

```text
joiner                                      admitting device
11. -> its key's record
12.                                         <- its key's record
13. -> its key for the join, 32 bytes
14. -> its name, text
15. -> where it listens, text
16.                                         <- where it listens, text
17.                                         <- the handing: handed, or refused
18.                                         <- the attestation
19. -> the answer: kept, or refused
20.                                         <- heard
```

**Each side proves the key it will be met under.** A record is an object of three members:
`pubkey`, 32 bytes; `relay_url`, text; and `sig`, 64 bytes. `pubkey` is the Ed25519 key the side
is admitted under and dials with afterwards. `relay_url` is the relay it stands at, or empty.
`sig` is that key's signature over the ASCII bytes `kotton:pair-opkey:v1`, then the transcript,
then the bytes of `relay_url`. The reader holds `pubkey` to RFC 0006's rule for a key and `sig`
to its rule for a signature, and closes if either fails, or if `pubkey` is its own key. A pin is
a key a side holds from elsewhere before the ceremony: of the other side's key, or, at a joiner,
of the identity's key. A side that holds a pin of the other side's key closes if the record's
key is another. The admitting device checks frame 11, and its pin, before it sends frame 12. The
joiner checks frame 12, and its pin, before it sends frame 13. To a gateway or a vault the
admitting device's record names no relay: a vault dials no device, and a gateway is handed the
relay in what it is handed. No other message this protocol signs under a device's key or an
identity's key begins with `kotton:pair-opkey:v1` or `kotton:pair-attest:v1`, and that is what a
record and an attestation rest on to be read as nothing else, and nothing else as them.

**The joiner says what it brings.** Frame 13 is 32 bytes, in no JSON: an Ed25519 public key the
joiner made for this join, which the delegation handed to a device or a co-signer names. Every
joiner sends one, and an admitting device that hands no delegation reads nothing from it. One
that names it in a delegation holds it to RFC 0006's rule first, and sends the refusal below if
it is no key. Frame 14 is the joiner's name for itself, UTF-8 and in no JSON. The admitting
device trims it and keeps at most 64 characters, and ends the ceremony if it is not UTF-8. A
name or a label that is empty once trimmed is no name, and its reader names the other side
itself. Frames 15 and 16 are each side's listening address, UTF-8 and in no JSON: an IP address
and a port as `address:port`, an IPv6 address in square brackets, or nothing. An address that is
all zeros says the port alone, and the reader completes it with the address the connection came
from; where the transport has none, it is read as nothing. Bytes that are not UTF-8, and text
that is no such address, are read as nothing. To a gateway or a vault the admitting device sends
nothing in frame 16. A name and an address are hints: nothing is admitted by either.

**The handing says which it is.** Frame 17 is one JSON object with exactly one member, and the
member's name is the frame's meaning.

```text
{"handed":{<kind>:{...}}}        what the joiner is handed, below
{"refused":{"why":text}}         the admitting device will not record the joiner
```

An object with both members, with neither, or with any other member beside the one is no
handing. The joiner reads the member's name and makes one reading of the frame. The admitting
device sends `refused` where its own records would refuse the joiner's key, where it could not
read them, or where the key of frame 13 is no key and a delegation would name it. It decides
before it makes anything to hand: no share is split and nothing that opens anything crosses.
`why` is one sentence for the joiner's person. It names nothing in the admitting device's
records. A reader acts on the member and never on the text, keeps at most 1024 characters of it,
and shows it as another device's words.

**What is handed is one of three kinds.** `handed` holds an object with exactly one member,
named for the kind. No kind carries the identity's seed or its recovery phrase, and no frame of
this ceremony does.

| Kind | Handed to | Members |
|---|---|---|
| `FrostShare` | a device, or a co-signer | `share`, text: the joiner's share of the identity's key. `warm_key_delegation`, an object: `warm_did`, text; `warm_pubkey`, 32 bytes; `expires_at`, a number of seconds; `root_did`, text; `quorum_signature`, text. `quorum_certificate`, text. `data_keys`, null for a co-signer, and for a device an object: `cek`, 32 bytes; `cek_epoch`, a number; `master_secret`, 32 bytes. `pubkey_package`, text: the public half of the identity's key. `kel`: the identity's log. `drives`, a list, empty for a co-signer: of each drive `vault_key`, 32 bytes; `tenancy`, text; and `node`, the device the drive is reached through, with `id`, `device_did`, `public_key`, `paired_at`, `addresses` and, where known, `relay_url` and `posture` |
| `Gateway` | a gateway | `user_id`, text of at most 256 bytes that the admitting device chose to name whom the gateway serves; the gateway repeats it and reads nothing from it. A `user_id` over 256 bytes is no handing. `relay_url`, text: the relay the admitting device stands at. `node_label`, text: the admitting device's name |
| `BlindRelay` | a vault | `kel`: the identity's log. `recovery_bundle`, text, present where the person has a recovery phrase: the copy sealed under that phrase, which the vault keeps and no key of the vault opens |

`kel` is a list of the log's events, oldest first, each as the golden encodings of RFC 0005's
log fix it. `recovery_bundle`, and a `node`'s `relay_url` and `posture`, may be absent; every
other member is present. What a share, a delegation and a certificate are, with their own bytes
and checks, is not stated on this page; it is left open below.

**The attestation follows the handing, whichever it held.** Frame 18 is
`{"identity_pubkey":32 bytes,"signature":64 bytes}`: the identity's Ed25519 key, and its
signature over the ASCII bytes `kotton:pair-attest:v1` and then the transcript. The joiner holds
the key and the signature to RFC 0006's rule. Where it holds a pin of the identity's key, the
attested key is that key or the ceremony ends. The joiner believes nothing of frame 17 before
this: not what was handed, and not a refusal, whose text it shows nobody until the attestation
and the pin have held.

**What the joiner checks of what it was handed.** It reads frame 18 first, whatever frame 17
held. The kind is the one it came to be: a gateway keeps `Gateway` and nothing else, a vault
`BlindRelay`, a device a `FrostShare` whose `data_keys` is an object, and a co-signer a
`FrostShare` whose `data_keys` is null and whose `drives` is empty. A log has at least one
event, replays by RFC 0005's rules, and resolves to the attested key. A delegation names the key
of frame 13 and the attested identity and has not expired, and the share's public key is the
attested key. A joiner that finds otherwise, or is handed a kind this page does not give, keeps
nothing, and answers `refused` or closes.

**The joiner answers, and the admitting device says it heard.** The joiner first writes what it
keeps: the admitting device's key from frame 12, its name, where it is reached, and what was
handed. Frame 19 is then the JSON string `"kept"`, or the object `{"refused":{"why":text}}` with
exactly that one member, held as frame 17 is held. Its `why` is one sentence for the admitting
device's person, read as `why` is read above. The admitting device waits 120 seconds for it from
when it sent frame 18. Only on `kept` does it record the joiner, keep its own half of what it
made, and make the joiner known anywhere else. To `kept` it sends frame 20, the JSON string
`"heard"`, and to nothing else. The joiner waits 120 seconds for it. Each wait is one value at
every implementation, written beside the golden encodings.

**Each side reads to the other's end before it lets go.** After `heard` the admitting device
ends its sending half and reads until the joiner's ends, for at most 120 seconds, and the joiner
reads until the admitting device's ends before it closes. After a refusal in frame 17 and its
attestation the admitting device does the same, and the joiner sends nothing and closes. The end
of a transport is nobody's word: a relay closes a circuit of its own accord. Only a sealed frame
says anything.

**What each end means.**

| What a side saw last | The admitting device | The joiner |
|---|---|---|
| The ceremony ended before frame 17 | keeps nothing | keeps nothing |
| `refused` in frame 17, attested | keeps nothing; its person is told why, in its own words | keeps nothing, having been handed nothing; its person is shown `why` |
| `refused` in frame 17, and no attestation that holds | keeps nothing | keeps nothing, and shows no text |
| `refused` in frame 19 | keeps nothing and makes the joiner known nowhere; its person is shown `why` | keeps nothing |
| No answer in 120 seconds, a close, or an answer that is no answer | keeps nothing and makes the joiner known nowhere | has kept, if it had written; its person is told the other device may not have |
| `kept`, then `heard` | keeps | keeps; the join is complete |
| `kept`, and no `heard` | keeps, if it read `kept` | has kept; its person is told to look at the other device, since this side cannot tell which happened |

What stays uncertain is the last frame: a `heard` lost after it was sent leaves a joiner told to
look at a device that did keep it, and never the reverse.

**One version, in the first frame.** The ceremony's version is the number in frame 1, and it is
1. It names every frame on this page, the handing and what it holds among them, so the payload
carries no version of its own. A change to what any frame means, or to its bytes, is a later
number in frame 1 by a later RFC, with labels that end in that number in place of `v1`, so that
no key or signature of one version checks in another. An addition a reader may ignore is a patch
and keeps the number.

**What crosses in the clear** is each frame's length, and frames 1 to 8 and 10: the version, the
offer's 16 bytes, the two messages and two tags of the code's exchange, the commitment, each
side's fresh public value and nonce, and the two confirmation tags. Every value among them but
the offer's 16 bytes is made for the one ceremony. Those 16 bytes name one offer, which one
ceremony answers; to whom an offer is shown before it is answered is the offer's to state, and
is left open. No durable key is among them, and no signature. Each side's key and its record,
the identity's key, the attestation, the log, both names, both addresses, and everything handed
cross sealed, under a key made from two fresh values the two sides exchanged. A relay's operator
and the network a device is on see lengths, times and those values, and their rows in
`design/threat-model.md` read as they did.

**What each joiner is shown.** A vault that joins is shown the identity's key and log, the
admitting device's key, and the sealed copy, and it holds that device's signature and the
identity's over the ceremony's transcript. It is sent no name, no relay and no listening address
of that device. Over a relay's circuit it sees no address of the device. A direct transport,
which is for a device whose person set it to dial that vault directly (RFC 0007), shows it the
address the device connects from. A gateway that joins is shown the identity's key, `user_id`,
the admitting device's name, its key and the relay it stands at, and holds the same two
signatures. A co-signer that joins is shown the identity's key and log, its share, the admitting
device's name, key, relay and listening address, and holds the two signatures. A gateway or a
co-signer reached over a relay's circuit sees no address of the device. A direct transport,
which RFC 0007 allows on the device's own network or where its person set it to dial directly,
shows it the address the device connects from. In `design/threat-model.md` the row for a vault's
landlord gains what a vault is shown, and one who runs a gateway and one who keeps a co-signer
each gain a row.

**The golden encodings cover every frame here.** They are kept in this repository, with the
ceremony's frames as types beside them, and land with the check `VERSIONING.md` names; the
reference generates each and none is invented. Each is made from fixed values: both fresh keys,
both nonces, the offer's 16 bytes, and the keys that sign. The set holds:

- A ceremony without a code and one with: frames 1 to 10 as bytes, the transcript, the four
  outputs of the schedule, and the six digits.
- Frames 11 to 20 of one ceremony, in the clear and sealed, with each nonce: both records, the
  key for the join, a name, an address, an address of all zeros and no address, the attestation,
  `"kept"` and `"heard"`; and frame 9 with a label and with none.
- A handing of each kind: `FrostShare` for a device and for a co-signer, `Gateway`, and
  `BlindRelay` with the sealed copy and without.
- `refused` in frame 17 and in frame 19.
- What is refused: a handing with both members, one with neither, one with a third member, and
  one whose kind is not on this page; a `handed` whose bytes are a refusal's with the member
  renamed; a record and an attestation each signed over another ceremony's transcript; a record
  under a value that is no key by RFC 0006, and one under the reader's own key; a log that
  resolves to a key other than the attested one; an object that names a member twice; a frame 19
  with a second member; a `FrostShare` with data keys at a co-signer; and a sealed frame opened
  at another count.

## Consequences

- A frame's meaning is in the frame. The joiner makes one reading of the handing, and a kind or
  a field added later changes no reading of a refusal. The cost is one more level of JSON around
  what is handed.
- The payload's version is the ceremony's. There is one number to state, and none that could
  disagree with it. A change to one kind alone still takes a new number for the whole ceremony,
  which is the cost; a kind is handed nowhere but in this ceremony, so nothing else reads it.
- The key each side is met under is proved the same way on every transport, by a signature over
  the ceremony's own transcript, and no certificate is read. The cost is two frames.
- Each side ends holding the other's signature over the transcript: the two records, and the
  attestation. RFC 0005's handshake signs nothing, because a signature over an exchange is a
  proof a third party could check that two keys met. Pairing makes that proof. The two records
  and the attestation are over one transcript, so together they show a third party that the
  identity's key, the admitting device's key and the joiner's key ran one ceremony. That links a
  device's key to an identity by signature, which RFC 0005's log does not do for one who is
  shown no path. A record covers `relay_url` too, so it shows the relay its key stood at. The
  transcript holds only values made for the ceremony, so the signatures say nothing of when.
  They are what a pin's check rests on. An exchange can show a key to a side that did not hold
  it before, as RFC 0005's does, and that is the seam back. It is real for the two records. For
  the attestation it holds only while one device holds the identity's key whole.
  `design/concessions.md` carries the row.
- A device is handed the person's data keys, sealed under the channel's key and nothing else.
  That key is made from two fresh values, so a recording of a ceremony and a key stolen later
  open nothing. `design/threat-model.md`'s sentence on what pairing carries says so: no seed,
  and no key but under a seal made for the one ceremony. What the sealing rests on is the
  person's comparison of six digits, or the pin of the joiner's key that stands in for it.
- JSON carries bytes as arrays of numbers, about four bytes for each, and a name, a key for the
  join and an address cross as bare bytes while the rest cross as JSON. The cost is accepted:
  the frames are few, and the largest is bounded by the log.
- Every name and byte on this page is fixed once the first tag exists (`rfcs/README.md`): the
  kinds' names, and what a gateway and a co-signer are shown, among them.
- The ceremony is no pattern of *The Noise Protocol Framework* and takes nothing from it, so
  none of that framework's rules is leaned on. A commitment sent before the other side's fresh
  value is the shape ZRTP (RFC 6189) and Bluetooth's numeric comparison give six compared digits
  their worth by: neither side can choose its value after seeing what the digits would be.
- This page gives frames 1 to 20 of a ceremony without a code. A joiner needs more than this
  page. A gateway's needs the offer, which is left open. A vault's needs the offer, and the
  log's events as RFC 0005's golden encodings fix them, since it replays the log. A ceremony
  with a code needs the exchange, which this page names by an implementation and whose bytes the
  golden encodings hold. A device or a co-signer needs, besides, what a share, a delegation and
  a certificate are.
- Left open: the offer, which is how one is made known and to whom, how a joiner comes to hold
  its 16 bytes, a code or a pin, and what a code's bytes are once a person has typed it; what a
  share, a delegation and a certificate are, their bytes and their checks; the exchange under a
  code in this repository's own words; how two sides that speak several versions settle on one,
  which nothing asks while there is one; whether a record should name more than one relay, since
  a device may stand at several (RFC 0007); what ends a sending half on a relay's circuit and on
  a WebSocket; the frames after the six digits of the ceremony two contacts run, and of the
  browser's door; and how the pairing of a gateway or a co-signer, and its end, reach the
  person's other devices, which RFC 0005 leaves open too.

## Reaches

- `kotton-protocol`: this page. In this pull request: RFC 0005's list of what it leaves open no
  longer holds a version for the pairing payload, and RFC 0007's sentence on the ceremony names
  this page; `design/threat-model.md` gains what a vault is shown in the row for a vault's
  landlord, a row for one who runs a gateway and a row for one who keeps a co-signer, and its
  sentence on what pairing carries is made exact; `design/concessions.md` gains the row for
  pairing's signatures. The ceremony's frames as types, and their golden encodings, land with
  the check `VERSIONING.md` names. It ships in the minor version that names this RFC.
- `kotton`: the handing as one object with one member, written and read by its name; the records
  of frames 11 and 12 on every transport, with the certificate RFC 0005 gives pairing's socket,
  each side's pin held at them, and a record under the reader's own key refused; an offer closed
  by the first frame 1 that names it; frame 10 sent unasked by the admitting device only under a
  pin of the joiner's key; to a vault an empty label, and to a vault or a gateway no relay in
  the record and no address; the frames' types where the check of the wire reads them; no kind
  that carries a seed; a joiner held to the kind it came to be, a co-signer to no data keys and
  no drives, and a log with no event refused; a key for the join held to RFC 0006 where a
  delegation names it; and the golden encodings above, generated there and held in its tests.
- `kotton-gateway`, `kotton-vault`: the joiner, by this page and what it leaves open.
- `kotton-relay`, `kotton-cli`, `kotton-portal`, `kotton-dist`: nothing.
