# onde-license-issuer

> ⚠️ **DECOMMISSIONED 2026-05-15.** Onde was retired as a product line; its
> architectural ideas and byte-identity cross-implementation harness were
> carried forward into [CarveTrace](https://github.com/aryamind-tech/carvetrace).
> This repo is preserved read-only for git-archaeology. No new work.

Operator-side licence issuer for the Onde product line. Generated Ed25519
signatures over a canonical licence JSON; the signed `licence.json` was
distributed to customers and verified offline by the Onde engine.

Superseded by the CarveTrace licensing pipeline, which uses the same
Ed25519-over-canonical-JSON scheme with a stricter release-build lockdown
(ProGuard + physical-absence assertions on dev override hooks).
