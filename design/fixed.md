# What the first release fixes

A first release decides some things for good. This page lists them, so that each is decided on
purpose and none is found out later. A thing is *fixed* here only if it cannot be changed
afterwards for an identity that already exists, whatever version its person runs. Everything
else is *changeable*, and the page says by what: a new version of the software, or a later form
of the log, which a person's own devices raise (RFC 0005). Nothing is on the fixed list without
the reason it must be there, what a person can still do about it, and what would have to be true
for it to change. A change that would add to the list says so here, in the pull request that
makes it.

The list is what the design fixes once RFC 0005 is built as written. The reference does not
build it yet, and nothing is released, so nothing below is fixed today: see *Not built*, at the
end.

## Fixed for ever

| What is fixed | Why it must be | What a person can do | What would have to be true to change it |
| --- | --- | --- | --- |
| An identity's identifier: one byte, the form of its inception, then the SHA-256 digest of that inception, 33 bytes compared whole (RFC 0005) | the identifier is what every contact, drive, grant and record names a person by, and a digest cannot be made again from other bytes. An identifier that changed would be a new identity to everyone who holds the old | nothing is asked of them while SHA-256 holds. For a day on which it does not, nothing is designed and room is left: the events after a form event are a later form's and can cover what it needs of the events before. Past that, a person makes a new identity and tells their contacts | nothing changes an identifier that exists. A later version makes new identities under another first byte, which is why the byte is there |
| What an inception covers: the first device's key, through its roots; the one recovery authority it commits, a phrase's, of kind 1; and its form | it is what the identifier is the digest of, and the authority it commits is the only one that lies beneath every later event: that identity's deepest anchor for good | every other value it sets is changed by a later event. Of the anchor a person chooses once: to save its words, which ends the weaker state in which the device that made the identity is the identity; or to discard them unseen, which is for good, since a method set later lies above the events before it | nothing. It is the reason an inception always commits one, and the reason its kept key is a pair |
| A phrase's authority, kind 1: that a phrase is 24 words, how it makes its three keys (the 32 bytes BIP-39 gives its words, HKDF-SHA256, the three labels, the kind and the rung), that its kept key is an Ed25519 key and an SLH-DSA-SHA2-128s key, and that a recovery by it counts only if both signatures check (RFC 0005) | a phrase is written on paper, and years later it must make the keys the log committed; and every holder must agree on whether a recovery counts | a recovery rotation commits an authority of another kind, by a new phrase where the kind asks for one, which the person writes down again. The inception's authority stays what it was for a parting beneath that rotation | nothing for kind 1. Another algorithm, parameter set or way of making keys is another kind, added with a version |
| How an event already written is checked, by the form it was written in: for form 1 the 208 bytes a digest covers and their order, the tag they are signed under, SHA-256, how the device root, the signers' root with its fillers, a commitment and an authority's leaf are made, the numbers of the kinds of event and what each may change, the order of the counts and the values one may take, and the bounds on what an event carries | a log is checked from its inception by every holder, for as long as it is held, and two holders that checked one event by two rules would hold two identities under one identifier | raise the form: the events after a form event are read by the later form, and one recovery rotation moves every key to kinds a later version names. The events before stay as they are | nothing changes how a written event is checked. A later form changes any of these for the events after it |
| How two chains are settled where the last event they share is in form 1, by a holder that knows no later form: the rule, when a holder is behind, and what an event it cannot read weighs | every holder must settle alike, those that never run a later version among them, or one identifier would name two logs | recover: a recovery rotation whose authority was committed beneath a parting stands over whatever devices wrote there. Raise the form: a later form states how those who hold its form event settle a parting beneath it, which form 1 leaves to it | for a holder that knows only form 1, nothing. For holders of a later form's event, that form says |
| A key that once signed an event alone can part the chain at that event for as long as no recovery rotation lies above it, withdrawn or not. The first device's key always can, at the inception | what was signed cannot be unsigned, and between two events that needed as many signers every holder must choose alike, which is by digest | rotate after removing a device that signed alone; `device rm` says so. A person whose counts stand at two leaves no new such event | a rule that retired a withdrawn key against a parting beneath would be a later form's to state for its holders, as above; nothing changes it for a holder of form 1 alone |
| How a log in form 1 leaves form 1: a form event that names a higher form, signed by as many of the person's devices as a count event, which stands over an equal event where the two are the first events two chains do not share, and nothing that lowers a form along a chain | a holder that knows only form 1 checks the event that leaves it, so that event is form 1's to define; were it open to a host, a build or one device, whoever held that could move a person's log | raise the form while their devices' keys hold. Where a device's key no longer holds, recover by the kept key of an authority committed beneath, and raise it then | nothing, for a log in form 1. Each later form states how a log leaves it |
| The numbers once given: of a form and its tag, of a kind of event, of key, of authority and of showing a signer, and an identifier's first byte. Each is one byte with 255 values to give, 255 itself kept back to say that a number goes on in the bytes after. None is given to anything else | a holder that does not know a number must never read it as another, and a log that used one may be shown to a holder years later | nothing is asked of them | nothing. What it costs is a number |
| Every form and every kind ever written is read for good, SLH-DSA-SHA2-128s among them | a log that holds one is still someone's identity, and no version can know that none is left | move their keys to the kinds a version writes; a version tells them when a key of theirs is of a kind no longer written | a kind could cease to be read only if no log held an event under it, which nobody can establish. So each form and each kind is added sparingly |
| RFC 0006's rule for which bytes are an Ed25519 key and which a signature under one, for the kinds form 1 names | two holders that differed on one signature would differ on which chain stands | move to another kind of key when a version names one | nothing for keys of that kind. A changed rule is a new kind |
| What a holder has been shown, it holds: the keys of the devices that signed toward a contact, the kind of every event, the whole log and when each event arrived at a host, the counts, the form, the key a recovery method shows and, from a recovery on, the key it was made by | a copy cannot be called back | withdraw a device and admit it again under a new key; recover, which commits new authorities; leave a host. None takes back what was held | nothing. It is why what the log shows each holder is decided in form 1 and written on the [concessions](concessions.md) page |

## Changeable with a new version

These are in no digest, or are what a device does and not what a holder checks. A person gets
the change by running the version, and nothing is asked of their log.

- A kind of key for a device, another signature algorithm or a pair of them among them; a kind
  of recovery authority, a guardians' among them, which has no number until its page gives one.
  Each is carried beside what a digest covers and says its kind. A holder on an earlier version
  is behind from the event that first names the new kind, and is told so.
- A kind of event that is held to a count event's count, and with one, a way a signer is shown.
- The counts a device writes by default, an inception's among them, and when it raises them;
  what a person is told, and where; how a device keeps words not yet saved.
- When a device offers its person a form event.
- What a holder keeps and reports of a chain it did not take.
- The handshake, its frames and its bounds, by its own version byte (RFC 0005), and every
  request inside a channel.
- What a device gives a contact of the log, and when.

## Changeable with a later form

These are in what a digest covers, or are rules every holder must apply alike. They change for
the events after a form event, which the person's own devices sign, as many as change their
identity; no host and no build raises a form for them, and none is lowered along a chain.

- What a digest covers, in what order, and how long it is; the hash that makes a digest and the
  roots; how a root is made, and so what a root shows one who is shown a path.
- The kinds of event and what each may change, an interaction's place among them; a contest
  window, with its rule, should one be designed.
- The values a count may take, which kinds are counted alike, and whether a count names which
  devices.
- The rule that settles two chains from that form on, and, for those who hold the form event, a
  parting beneath it.
- How many signatures, keys and authorities an event may carry and how large a copy of it may
  be.
- A witness the person names.
- What the log shows each holder of time and of devices; a later form that would show more says
  so on the concessions page first.

## Not built

None of this is built in the reference, and nothing is released, so no identity yet exists that
any line above binds. In the reference today an identifier is 32 bytes with nothing that says
how it was made; a digest covers 216 bytes with a key that stands for the identity and a contest
window, and no form; an inception commits no recovery authority, and a phrase's words are kept
nowhere; no key says its kind; a recovery authority is one Ed25519 key, shown where it is
committed; and no holder is ever behind. The migration that builds RFC 0005 starts every
identity afresh, once, and it is the last time that can be done without the cost this page
exists to avoid.
