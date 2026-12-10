# 2026-10-01: TSC Minutes

## Attendees
TSC members:
* [ ] Manuel Barbosa
* [X] Hanno Becker
* [ ] Basil Hess
* [X] Matthias J. Kannwischer
* [ ] Franziskus Kiefer
* [ ] Jake Massimo
* [ ] Tiago Oliveira
* [ ] Markku-Juhani Saarinen

Other attendees:
* Roger Grimes

## Minutes

* TSC meetings move to a monthly cadence.
* SLOTHY: no update.
* mlkem-native/mldsa-native v2.1 targeted for mid/end of October, including the mldsa-native RV32IM backend and constant-time proofs for rejection sampling.
* Discussions regarding accepting future backends: mlkem-native and mldsa-native intend to not merge further backends without a path towards verification in s2n-bignum. Merging a PPC, RV64, MVE model into s2n-bignum would allow verifying the existing backends. We will not accept further backends written in intrinsics.
