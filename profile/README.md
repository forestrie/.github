**Forestrie is a custody‑free transparency ledger.** The operator sequences
and stores entries but never holds your keys, your payloads or your history.
Everything the ledger produces is public as soon as it is written, and a
contract on a public chain, not the operator, guarantees that everyone sees the
same history.

Forestrie uses the IETF SCITT standards wherever a participant touches it.
Signed Statements go in through a [SCRAPI][scrapi]‑shaped API, and
[COSE Receipts][rfc9942] come out over a Merkle Mountain Range, as specified by
[COSE Receipts for MMRs][mmr-profile]. A Forestrie maintainer co‑authors that
SCITT working group draft, and Forestrie is one of the implementations it
lists.

**Implementation status, December 2026.** Receipts: since 6 December both
public deployments, dev and stage, issue receipts to
[draft ‑01][mmr-profile-01] of COSE Receipts for MMRs, which
[`@forestrie/receipt-verify`][receipt-verify] verifies offline. Receipts issued
before then follow draft ‑00 and still verify with its 3.3 releases. API: the
register, registration‑status and receipt operations of
[SCRAPI draft ‑05][scrapi-05], and its transparency configuration. Admission: a
Signed Statement, tagged or untagged, registers only under a grant that
authorises its signer, the Registration Policy below. Still open: the `vds`
value 3 awaits IANA assignment, and interoperability with other ‑01
implementations is untested. The protocol's
[implementation status][impl-status] lists every known gap.

## Forestrie in SCITT terms

| [RFC 9943][rfc9943] | Forestrie |
|:--|:--|
| Transparency Service | split in two: an operator that sequences and stores, and a log owner whose own key authorises every checkpoint signature, one short‑lived delegation at a time |
| Registration Policy | grants: Signed Statements registered in an authority log and verified like any other entry, so the policy is itself transparent |
| Receipt | COSE Receipts of inclusion and consistency, which anyone can derive offline from public tiles and a checkpoint |
| Non‑equivocation | a Univocity contract on a public chain accepts a checkpoint only with a valid consistency proof |
| Replayability | tiles and checkpoints are publicly readable, without authentication, as soon as they are written |

See the [architecture](./architecture.md) for how it fits together and the
[roadmap](./roadmap.md) for where it is going.

## Status

| | |
|:--|:--|
| Public endpoints | [![status][endpoints-badge]][endpoints] |
| Qualification: dev (lane A) | [![status][lane-a-badge]][lane-a] |
| Qualification: stage (lane B) | [![status][lane-b-badge]][lane-b] |

*Public endpoints* checks that the public SCRAPI endpoints answer.
*Qualification* runs the end‑to‑end system suites that gate a release. Each
badge goes red on failure and on silence ([how the badges work][badges]).

| Repository | CI | |
|:--|:--|:--|
| [canopy][canopy] | [![status][canopy-ci-badge]][canopy-ci] | SCRAPI registration and receipts, grant registration |
| [arbor][arbor] | [![status][arbor-ci-badge]][arbor-ci] | sequencing, checkpoint sealing and on‑chain publishing |
| [univocity][univocity] | [![status][univocity-ci-badge]][univocity-ci] | split‑view protection: the on‑chain checkpoint contract |
| [mandate][mandate] | [![status][mandate-ci-badge]][mandate-ci] | bring‑your‑own‑key instances: operator console, delegation, provisioning |
| [forestrie-cli][forestrie-cli] | [![status][forestrie-cli-ci-badge]][forestrie-cli-ci] | participant CLI: sign, register, verify |
| [go-merklelog][go-merklelog] | [![status][go-merklelog-ci-badge]][go-merklelog-ci] | MMR ledger format and proofs |

[Other repositories](./extras.md) · [IETF 126 walkthrough][ietf-126-demo] ·
[Acknowledgements](./acknowledgements.md)

[rfc9942]: https://www.rfc-editor.org/rfc/rfc9942.html
[rfc9943]: https://www.rfc-editor.org/rfc/rfc9943.html
[mmr-profile]: https://datatracker.ietf.org/doc/draft-ietf-scitt-receipts-mmr-profile/
[scrapi]: https://datatracker.ietf.org/doc/draft-ietf-scitt-scrapi/
[mmr-profile-01]: https://datatracker.ietf.org/doc/html/draft-ietf-scitt-receipts-mmr-profile-01
[scrapi-05]: https://datatracker.ietf.org/doc/html/draft-ietf-scitt-scrapi-05
[receipt-verify]: https://www.npmjs.com/package/@forestrie/receipt-verify
[impl-status]: https://github.com/forestrie/protocol/blob/main/spec/implementation-status.md
[badges]: https://github.com/forestrie/.github#public-status-badges

[endpoints]: https://github.com/forestrie/.github/actions/workflows/status-endpoints.yml
[endpoints-badge]: https://github.com/forestrie/.github/actions/workflows/status-endpoints.yml/badge.svg
[lane-a]: https://github.com/forestrie/.github/actions/workflows/status-lane-a.yml
[lane-a-badge]: https://github.com/forestrie/.github/actions/workflows/status-lane-a.yml/badge.svg
[lane-b]: https://github.com/forestrie/.github/actions/workflows/status-lane-b.yml
[lane-b-badge]: https://github.com/forestrie/.github/actions/workflows/status-lane-b.yml/badge.svg

[canopy]: https://github.com/forestrie/canopy
[arbor]: https://github.com/forestrie/arbor
[univocity]: https://github.com/forestrie/univocity
[mandate]: https://github.com/forestrie/mandate
[forestrie-cli]: https://github.com/forestrie/forestrie-cli
[go-merklelog]: https://github.com/forestrie/go-merklelog
[ietf-126-demo]: https://github.com/forestrie/ietf-126-demo
[canopy-ci-badge]: https://github.com/forestrie/canopy/actions/workflows/ci.yml/badge.svg
[canopy-ci]: https://github.com/forestrie/canopy/actions/workflows/ci.yml
[arbor-ci-badge]: https://github.com/forestrie/arbor/actions/workflows/go-test.yml/badge.svg
[arbor-ci]: https://github.com/forestrie/arbor/actions/workflows/go-test.yml
[univocity-ci-badge]: https://github.com/forestrie/univocity/actions/workflows/test.yml/badge.svg
[univocity-ci]: https://github.com/forestrie/univocity/actions/workflows/test.yml
[mandate-ci-badge]: https://github.com/forestrie/mandate/actions/workflows/test.yml/badge.svg
[mandate-ci]: https://github.com/forestrie/mandate/actions/workflows/test.yml
[forestrie-cli-ci-badge]: https://github.com/forestrie/forestrie-cli/actions/workflows/ci.yml/badge.svg
[forestrie-cli-ci]: https://github.com/forestrie/forestrie-cli/actions/workflows/ci.yml
[go-merklelog-ci-badge]: https://github.com/forestrie/go-merklelog/actions/workflows/ci.yml/badge.svg
[go-merklelog-ci]: https://github.com/forestrie/go-merklelog/actions/workflows/ci.yml
