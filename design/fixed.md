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
| An identity's identifier: one byte that says how it was made, then the SHA-256 digest of its inception (RFC 0005) | the identifier is what every contact, drive, grant and record names a person by, and a digest cannot be made again from other bytes. An identifier that changed would be a new identity to everyone who holds the old | nothing is asked of them while SHA-256 holds. Should it cease to, a form event of a later form states the inception's digest under that form's hash, and every holder that held the log before then holds both for the one identity. Past that, a person makes a new identity and tells their contacts | nothing changes an identifier that exists. A later version makes new identities under another first byte, which is why the byte is there |
| What an inception covers: the first device's key, through its roots; counts of one; the recovery authority it commits, or none; and form 1 | it is what the identifier is the digest of | every value it sets is changed by a later event, but one: whether a recovery authority lies beneath every later event. A person who declined one adds one later, which is weaker, and is told so, or makes a new identity while they have few contacts | nothing. It is the reason an inception commits an authority unless its person declines |
| The events a log already holds, read by the form they were written in: for form 1 the 217 bytes a digest covers and their order, the tag they are signed under, SHA-256, how the three roots and an authority's leaf are made, the kinds of event and what each may change, the values a count may take, and the rule that settles two chains | a log is checked from its inception by every holder, for as long as it is held, and two holders that read one event by two rules would hold two identities under one identifier | raise the form: the events after a form event are read by the later form, and one recovery rotation moves every key to kinds a later version names. The events before stay as they are | nothing changes how a written event is read. A later form changes any of these for the events after it |
| How a log in form 1 leaves form 1: a form event that names a higher form, signed by as many of the person's devices as a count event, and nothing that lowers a form | a holder that knows only form 1 checks the event that leaves it, so that event is form 1's to define; were it open to a host, a build or one device, whoever held that could move a person's log | raise the form while their devices' keys hold. Where a device's key no longer holds, recover by the kept key of an authority committed beneath, and raise it then | nothing, for a log in form 1. Each later form states how a log leaves it |
| The numbers once given: of a form and its tag, of a kind of event, of key, of authority and of showing a signer, and an identifier's first byte. None is given to anything else | a holder that does not know a number must never read it as another, and a log that used one may be shown to a holder years later | nothing is asked of them | nothing. What it costs is a number |
| Every form and every kind ever written is read for good | a log that holds one is still someone's identity, and no version can know that none is left | move their keys to the kinds a version writes; a version tells them when a key of theirs is of a kind no longer written | a kind could cease to be read only if no log held an event under it, which nobody can establish. So each form and each kind is added sparingly |
| RFC 0006's rule for which bytes are an Ed25519 key and which a signature under one, for the kind of key form 1 names | two holders that differed on one signature would differ on which chain stands | move to another kind of key when a version names one | nothing for keys of that kind. A changed rule is a new kind |
| How a phrase makes the keys of its authority, for each kind of authority | a phrase is written on paper, and years later it must make the keys the log committed | a recovery rotation commits an authority of another kind, by a new phrase where the kind asks for one, which the person writes down again | nothing for a kind that exists. Another way of making keys is another kind |
| What a holder has been shown, it holds: the keys of the devices that signed toward a contact, the whole log at a host, the counts, the form, the key a recovery authority shows | a copy cannot be called back | withdraw a device and admit it again under a new key; recover, which commits new authorities; leave a host. None takes back what was held | nothing. It is why what the log shows each holder is decided in form 1 and written on the [concessions](concessions.md) page |

**Fixed in form 1 without a reason, and flagged.** A recovery rotation covers a contest window,
nine bytes, and form 1 gives it no rule: no holder acts on it. It binds no later form, and it is
the one place in what a digest covers that nothing reads. Either the first release gives it a
rule or its place is given up before the release; RFC 0005 leaves that open, and this line goes
when it is settled.

## Changeable with a new version

These are in no digest, or are what a device does and not what a holder checks. A person gets
the change by running the version, and nothing is asked of their log.

- A kind of key for a device, another signature algorithm or a pair of them among them; a kind
  of recovery authority; a way a signer is shown. Each is carried beside what a digest covers
  and says its kind. A holder on an earlier version is behind from the first event that needs
  the new kind, and is told so.
- The counts a device writes by default, and when it raises them; that an inception commits a
  recovery authority unless its person declines; what a person is told, and where.
- When a device offers its person a form event.
- The handshake, its frames and its bounds, by its own version byte (RFC 0005), and every
  request inside a channel.
- What a device gives a contact of the log, and when.

## Changeable with a later form

These are in what a digest covers, or are rules every holder must apply alike. They change for
the events after a form event, which the person's own devices sign, as many as change their
identity; no host and no build raises a form for them, and none is lowered.

- What a digest covers, in what order, and how long it is; the hash that makes a digest and the
  roots; how a root is made, and so what a root shows one who is shown a path.
- The kinds of event and what each may change, but for a kind held to a count event's count,
  which a version may add.
- The values a count may take, which kinds are counted alike, and whether a count names which
  devices.
- The rule that settles two chains.
- How many signatures an event may carry and how large a copy of it may be.
- What the log shows each holder of time and of devices; a later form that would show more says
  so on the concessions page first.

## Not built

None of this is built in the reference, and nothing is released, so no identity yet exists that
any line above binds. In the reference today an identifier is 32 bytes with nothing that says
how it was made; a digest covers 216 bytes with a key that stands for the identity, and no form;
an inception commits no recovery authority; no key says its kind; and a recovery authority's key
is shown where it is committed. The migration that builds RFC 0005 starts every identity afresh,
once, and it is the last time that can be done without the cost this page exists to avoid.
