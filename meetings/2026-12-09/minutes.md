# 2026-12-09: TSC Minutes

## Attendees
TSC members:
* [ ] Manuel Barbosa
* [X] Hanno Becker
* [X] Basil Hess
* [X] Matthias J. Kannwischer
* [ ] Franziskus Kiefer
* [ ] Jake Massimo
* [ ] Tiago Oliveira
* [ ] Markku-Juhani Saarinen

## Action items

* Matthias: Open an issue asking TSC members who have not attended meetings whether they wish to remain on the TSC

## Minutes

* New releases: mlkem-native [v2.1.0](https://github.com/pq-code-package/mlkem-native/releases/tag/v2.1.0) and mldsa-native [v2.1.0](https://github.com/pq-code-package/mldsa-native/releases/tag/v2.1.0); PRs into liboqs ([#2743](https://github.com/open-quantum-safe/liboqs/pull/2743), [#2744](https://github.com/open-quantum-safe/liboqs/pull/2744)) and Pavona ([#743](https://github.com/pavona/pavona/pull/743)) are open. The liboqs PowerPC PR ([#2464](https://github.com/open-quantum-safe/liboqs/pull/2464)) will be rebased after the liboqs release.
* Formal verification of remaining and new assembly backends:
  * New backends (e.g. the open mldsa-native PowerPC PR [#1570](https://github.com/pq-code-package/mldsa-native/pull/1570)) must be written in well-documented assembly; intrinsics are not accepted.
  * Assembly is ideally only accepted with a path to formal verification using HOL Light and s2n-bignum. The proofs themselves can follow after the initial merge.
  * Architecture models (e.g. PowerPC) would live in s2n-bignum. Work on deriving HOL Light models from Sail specifications is ongoing in s2n-bignum. Basil may help with PowerPC verification next year.
* RISC-V 64-bit assembly backends with correctness proofs are in progress for mlkem-native ([#1981](https://github.com/pq-code-package/mlkem-native/pull/1981), replacing the RVV intrinsics backend) and mldsa-native ([#1534](https://github.com/pq-code-package/mldsa-native/pull/1534)), not yet merged.
* Hanno is working on Rust crates for mlkem-native/mldsa-native, starting with C-only bindings for mlkem-native ([#2037](https://github.com/pq-code-package/mlkem-native/pull/2037)).
* TSC membership: members who have missed three consecutive meetings will be contacted and marked inactive per the charter.
* slhdsa-c remains neglected due to lack of maintainers.
