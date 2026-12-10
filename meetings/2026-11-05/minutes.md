# 2026-11-05: TSC Minutes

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

## Minutes

* Next meeting moved to Wednesday 2026-12-09.
* SLOTHY: no update.
* mlkem-native/mldsa-native: [v2.1 milestone](https://github.com/pq-code-package/mlkem-native/milestone/9) cleaned up and working towards the release.
* Hanno presented work based on [HOLTrace](https://holtrace.cr.yp.to/) to reduce the trusted computing base of the HOL Light proofs (now [merged into mlkem-native](https://github.com/pq-code-package/mlkem-native/blob/main/proofs/hol_light/hol_trace/README.md)):
  * HOL Light proofs are OCaml scripts; nothing prevents them from bypassing the kernel, adding axioms, or redefining standard constants. This is hard to spot in large, AI-generated proofs.
  * The proof scripts are run once to record every kernel inference into a trace. The trace is then replayed in a separate kernel (HOL Light or HolLean) that loads no proof code.
  * The replay checks that no axioms beyond HOL Light's own are used, and that the resulting definitions and theorems match reviewed reference files, including the HOL Light and s2n-bignum base definitions, the specifications and the proved machine code.
  * The proof scripts are thereby largely removed from the trusted computing base. Recording is expensive (hours and over 100 GB of memory per proof).
