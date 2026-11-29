# Roadmap

## Vision

1. An independent, production‑grade transparency ledger that never takes
   custody of keys, payloads or history.
2. Built on, and contributing to, the IETF SCITT standards:
   [RFC 9943][rfc9943] (architecture), [RFC 9942][rfc9942] (COSE Receipts),
   [COSE Receipts for MMRs][mmr-profile] and [SCRAPI][scrapi].

## Current focus

- **A reliable production platform** — hardening
  [canopy](https://github.com/forestrie/canopy) and
  [arbor](https://github.com/forestrie/arbor) into production‑quality
  ingestion, sequencer and attestor services on cloud‑vendor‑neutral object
  storage.
- **Split‑view protection, on chain** —
  [univocity](https://github.com/forestrie/univocity): an EVM smart contract
  as the single source of truth for the verified history of log checkpoints,
  proven out on a public network.
- **Self‑custodied sealing** — [mandate](https://github.com/forestrie/mandate):
  bring‑your‑own‑key instances with delegated and self‑hosted sealers, so
  receipts are signed by keys the log owner controls.
- **COSE Receipts for MMRs -01** — the SCITT working group has adopted the MMR
  profile. Forestrie is moving its ledger, receipts and contracts to -01, and
  will interoperate with the other implementations the draft lists.
- **SCRAPI -11** — serving `/.well-known/scitt-keys` and the SCRAPI receipt
  paths alongside Forestrie's per‑forest routes.
- **Permissionless network economics** — early designs for attestor
  accountability, staking and checkpoint fees.

## Ledger format

The ledger is a binary‑encoded Merkle Mountain Range (MMR), stored as a
linear sequence of tiles ("massifs") so that every proof stays local to a
single storage object. Receipts and checkpoints are COSE/CBOR, as specified by
[COSE Receipts for MMRs][mmr-profile], a profile of [RFC 9942][rfc9942].

## Further reading

- [Relation to Certificate Transparency and Sunlight tiles](https://github.com/robinbryce/mmriver-supplimental/blob/main/if-you-go-down-to-the-woods-today.md)
- [1‑D↔2‑D Merkle tree equivalences](https://github.com/robinbryce/draft-bryce-cose-merkle-mountain-range-proofs/blob/main/1d-2d-tree-equivalences.md) (archived predecessor draft)
- [Python reference algorithms](https://github.com/ietf-wg-scitt/draft-ietf-scitt-receipts-mmr-profile/tree/main/tools): the draft's python blocks, run against known-answer vectors in CI
- [TypeScript minimal implementation](https://github.com/robinbryce/mmriver-tiles-ts/blob/main/README.md)

[rfc9942]: https://www.rfc-editor.org/rfc/rfc9942.html
[rfc9943]: https://www.rfc-editor.org/rfc/rfc9943.html
[mmr-profile]: https://datatracker.ietf.org/doc/draft-ietf-scitt-receipts-mmr-profile/
[scrapi]: https://datatracker.ietf.org/doc/draft-ietf-scitt-scrapi/
