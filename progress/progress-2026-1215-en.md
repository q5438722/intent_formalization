# Weekly Progress & Future Plan (2026-12-15)

## Summary

- OpenVMM devices: The last testing run found 98 bugs in the callee crates of snapshot/virtio-fs. 94 remain on main/dev branch: 11 severe, 18 medium and 65 low (11 / 17 / 66 on dev). The 11 severe ones were submitted (#2736–#2746).
- Theorem provers: We found 36 soundness bugs (prove `False`) in Lean 4 and its external checkers. 23 were reported, 14 confirmed and 10 fixed. On Verus, our method found and reported 4 verifier crashes, and 3 of them is confirmed.
- arXiv paper: Working through three bug-related TODOs.

## 1. Testing and verification

Our results: we target testing mainly on the TCB, for example the top-level spec, the bottom-level TCB, and the theorem prover.

Results on OpenVMM. The targets are all the callee crates of snapshot/virtio-fs (outside the functionalities that has been proved, but the guest can reach it directly).

| Metric | Count |
|---|---|
| Found | 98 (about 200 in OpenVMM in total) |
| Fixed upstream on its own within two weeks | 5 |
| Still present on main / dev | 94 |
| Severe / medium / low | main 11 / 18 / 65 |
| Reported | 11, i.e. all the severe ones |

The 11 severe bugs fall under 3 general properties:

| Property | Count  |
|---|---|---|
| Guest input must not abort the VMM | 6 |
| Save and restore must not abort the VMM or break a device | 3 |
| IOMMU isolation: DMA that should be blocked must be blocked | 2 |

## 2. Bugs in theorem provers: Lean and Verus

Why we work on this:
- a. It is the TCB of verification. We trust theorem provers while it might have soundness bugs.
- b. It matters a lot (especially Lean now). 

### Lean 4

- Scope: the official kernel and compiler, the `.olean` (library) parser, and the external checkers nanoda, con-leche and con-ron.
- Method: fuzzing with differential testing, with three kinds of comparison: between different kernels; between interpreted and compiled execution; and LLM-synthesized test cases by auditing kernel's TCB code.
- Results: 36 soundness-related bugs found (accepting `False` or proving `0 = 1`). 23 reported, 14 confirmed and 10 fixed, 8 of the fixes merged in under 2 hours.

### Verus (4 issues found by our method)

| Issue | Problem |
|---|---|---|---|
| [#3487](https://github.com/verus-lang/verus/issues/3487) | `reveal_with_fuel(f, 2)` in a recursive spec fn makes Verus generate ill-typed AIR and panic |
| [#3488](https://github.com/verus-lang/verus/issues/3488) | After another field of the struct has been accessed, `has_resolved(s.g)` panics the verifier |
| [#3489](https://github.com/verus-lang/verus/issues/3489) | Calling a `spec const` of `spec_fn` type directly, as in `F(0)`, panics the verifier |
| [#3627](https://github.com/verus-lang/verus/issues/3627) | `call_requires` on an `async fn` makes Verus generate ill-typed AIR and panic |

We fuzzed for about 10 hours and found 4 crash bugs.

## 3. arXiv paper

Working through these three TODOs:

1. #12 (L306, page 11), on the number of bugs Paver found (Opus found 215 and fixed 184; Neon found 140 and fixed 125).
   - Reasons of not-fixed bugs.
   - Overlap between the bugs found by Neon and Opus.
2. #13 (L345, page 11), on "of 50 randomly sampled OpenVMM bugs, 38 are directly related to the verification goal and must be fixed before verification can pass".
   - Overlap between the bugs found by Paver 1.0 and 8.0/8.1
3. #14 (L404, page 12).
   - Report more OpenVMM bugs.
   - Update the numbers of reported and confirmed bugs in the paper.

## 4. Future plan

1. Finish reviewing the remaining bugs, then file issues.
2. Needs discussion: what's you suggestion in finding bugs in theorem provers?
