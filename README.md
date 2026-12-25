# kotton-protocol

This repository is the contract between the parts of Kotton: what crosses between its
processes and what it means. It holds the RFCs that decide it, the design pages that describe
the whole as it is, the record schemas, and the first release's fixed points. For what Kotton
is and why, see the [organization page](https://github.com/kottonllc).

**Pre-alpha. Unversioned. No tag yet.** Nothing here is stable, and nothing should be built
against a commit as if it were a release. The first tag follows the versioning check.

Kotton exists so that the people who generate data are the people who own it. The system that
makes that true is several processes, each holding exactly the authority it acts on, talking
over channels. This repository is the contract between them: every request and reply, what
crosses with it, what each side must verify, and the surface an app sees. Anyone may
implement it — a compositor, a desktop, a mailbox, a storage, a client — and the reference
implementations exist to prove it, not to be mandatory.

- [`rfcs/`](rfcs/README.md): the decisions that bind more than one repository, and how one lands.
  [RFC 0001](rfcs/0001-the-product-is-repositories-along-process-boundaries-joined-by-the-protocol.md)
  is the shape of the whole. Numbers 0008 and 0009 are not in use.
- [`schemas/`](schemas/README.md): the record schemas of Kotton's core set, one file each.
- [`VERSIONING.md`](VERSIONING.md): how this repository is versioned and depended on.
- [`design/`](design/): the pages that describe the whole as it is — [the principles](design/principles.md),
  [the threat model](design/threat-model.md), [processes and crates](design/processes.md),
  [what the first release fixes](design/fixed.md), and [the concessions](design/concessions.md).
- [`papers/`](papers/): what the platform is for ([the ownership thesis](papers/ownership-thesis.md))
  and how it is achieved ([the confinement thesis](papers/confinement-thesis.md)).

The code of the reference implementation is in [`kotton`](https://github.com/kottonllc/kotton).
This repository holds prose and the record schemas; the protocol and type crates are not here
yet. RFC 0001 gives the order of the cuts. This is where the code of each repository in
RFC 0001's table is today:

| Repository | Where its code is today |
|---|---|
| `kotton-protocol` | the RFCs, the pages and the record schemas here; the wire and client crates in `kotton` |
| `kotton` | in `kotton`, but for the sandbox host, which is not a process of its own there |
| `kotton-cli`, `kotton-relay` | in `kotton` |
| `kotton-mailbox`, `kotton-storage` | in `kotton`, as one program, `kvaultd`; the two programs are not built |
| `kotton-dist` | in `kotton-dist` |
| `kotton-infer` | the backend trait in `kotton`, in `core/infer`; the runtime in the reference tree, `kotton-ahead` |
| `kotton-gateway`, `kotton-portal`, `kotton-compositor`, `kotton-desktop`, `kotton-files`, `kotton-sdk` | in the reference tree, `kotton-ahead` |
| `kotton-kernel` | reserved, and empty |

## Licence

The protocol and its bindings are [Apache-2.0](LICENSE), so that anyone may implement them.
The pages and the papers are prose under [CC BY-SA 4.0](papers/LICENSE). Contributions arrive
under the [Developer Certificate of Origin](DCO.md).
