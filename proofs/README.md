# Proofs of authorship and date

## OpenTimestamps

Each `.ots` file is an [OpenTimestamps](https://opentimestamps.org) receipt for the document of the same name at the root of this repository. Only the document's SHA-256 hash was submitted, and it is anchored in the Bitcoin blockchain.

| Receipt | Document |
|---|---|
| `rfc-v0.2.md.ots` … `rfc-v0.6.md.ots` | `rfc-v0.2.md` … `rfc-v0.6.md` |
| `rfc-v0.6.1.md.ots`, `matching-note-rina.md.ots` | `rfc-v0.6.1.md`, `matching-note-rina.md` |
| `README-at-7c678b6.md.ots` | `README.md` as of commit `7c678b6` (`git show 7c678b6:README.md`) |

The expected hashes are in [SHA256SUMS](SHA256SUMS).

To verify, install the client (`pip install opentimestamps-client`, or `brew install opentimestamps-client`) and run:

```
ots verify proofs/rfc-v0.6.md.ots -f rfc-v0.6.md
```

A receipt proves that the document existed no later than the Bitcoin block it is anchored in.

## INPI e-Soleau

The documents up to v0.6 (not v0.6.1 nor the matching note) were also deposited with the French Institut National de la Propriété Industrielle on 2026-12-13 at 00:10:31 UTC: deposit **DSO2026050293**, kept until 2046-12-13.
