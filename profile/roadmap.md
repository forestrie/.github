# Roadmap

## Project vision

1. Be an independent, production‑grade, interoperable transparency ledger.
2. Maintain compatibility with the IETF SCITT specifications:
   - `draft-ietf-scitt-receipts-mmr-profile` (COSE Receipts for MMRs, a SCITT working group draft)
   - RFC 9942 (COSE Receipts)
   - RFC 9943 (SCITT architecture)
3. Maintain **veracity** as a vendor‑neutral tool for working with Forestrie logs.

## Current focus

- **IETF SCITT conformance** — the SCITT working group has adopted the MMR profile as [draft-ietf-scitt-receipts-mmr-profile](https://datatracker.ietf.org/doc/draft-ietf-scitt-receipts-mmr-profile/); bringing Forestrie up to its -01 revision and to [SCRAPI](https://datatracker.ietf.org/doc/draft-ietf-scitt-scrapi/).
- **A reliable production platform** — hardening [canopy](https://github.com/forestrie/canopy) and [arbor](https://github.com/forestrie/arbor) into production‑quality ingestion, sequencer, and attestor services on cloud‑vendor‑neutral object storage.
- **Split‑view protection, on chain** — [univocity](https://github.com/forestrie/univocity): an EVM smart contract as the single source of truth for the verified history of log checkpoints, proven out on a public network.
- **Self‑custodied sealing** — [mandate](https://github.com/forestrie/mandate): bring‑your‑own‑key instances with delegated and self‑hosted sealers, so receipts can be signed by keys the log owner controls.
- **Permissionless network economics** — early designs for attestor accountability, staking, and checkpoint fees.

## Ledger format and standards

The Forestrie ledger uses binary‑encoded Merkle Mountain Ranges (MMRs), organized as a linear set of "tiles" — proofs stay local to a single storage object. Receipts and checkpoints are COSE/CBOR, per the IETF specifications:

- MMR profile, COSE Receipts for MMRs (SCITT working group draft): <https://datatracker.ietf.org/doc/draft-ietf-scitt-receipts-mmr-profile/>
- COSE Receipts, RFC 9942 (the registry it profiles): <https://www.rfc-editor.org/rfc/rfc9942.html>
- SCITT architecture, RFC 9943 (which requires COSE Receipts): <https://www.rfc-editor.org/rfc/rfc9943.html>

Format documentation:

- Navigating the format: <https://docs.datatrails.ai/developers/developer-patterns/navigating-merklelogs/>
- Peak stack / offset tables: <https://docs.datatrails.ai/developers/developer-patterns/massif-blob-offset-tables/>

## Further reading

- Relation to Certificate Transparency and Sunlight tiles: <https://github.com/robinbryce/mmriver-supplimental/blob/main/if-you-go-down-to-the-woods-today.md>
- 1‑D↔2‑D Merkle tree equivalences (archived predecessor draft): <https://github.com/robinbryce/draft-bryce-cose-merkle-mountain-range-proofs/blob/main/1d-2d-tree-equivalences.md>
- Python reference algorithms: the draft's python blocks, run against known-answer vectors in CI: <https://github.com/ietf-wg-scitt/draft-ietf-scitt-receipts-mmr-profile/tree/main/tools>
- TypeScript minimal implementation: <https://github.com/robinbryce/mmriver-tiles-ts/blob/main/README.md>
