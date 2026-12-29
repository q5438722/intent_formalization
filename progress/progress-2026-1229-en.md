# Bugs found by testing and the specs written afterwards: progress (2026-12-29)

## Summary

- The 6 OpenVMM Paver runs have 294 bugs in total. Reverting a bug's fix and re-running verification catches 129 of them. Of the 245 bugs found by testing (classified by the discovery method in each bug record), 99 are caught.
- Of these 99, 5 are caught by a spec that existed before the bug was found, and 17 by Verus's built-in checks (e.g., overflow/underflow). The remaining 77 all rely on specs written or changed after the bug.
- For 54 of these 77, the logs of the later spec writing or changes explicitly mention the bug's ID (called "mentioned" below). Another 48 bugs are mentioned, but their reverts are not caught.

## 1. Main table: all 294 bugs, of which 245 were found by testing

| Layer | Bugs |
|---|---|
| **All bugs in the 6 runs** | **294** |
| **Of which found by testing** | **245** |
| 　Of which caught on revert | 99 |
| Caught on revert; the catching spec existed before the bug | 5 |
| Caught on revert by Verus's built-in checks | 17 |
| **Caught on revert; spec written after the bug fix; a later spec mentions this bug** | **54** |
| Caught on revert; spec written after the bug fix; not mentioned | 23 |
| Not caught on revert, but a later spec mentions it | 48 |
| Not caught on revert, not mentioned | 98 |

The rows from "Caught on revert; the catching spec existed before the bug" onward count only the 245 bugs found by testing.

| Run | All bugs | Testing | Testing, caught | Caught · pre-existing | Caught · built-in | Caught · spec after fix · mentioned | Caught · spec after fix · not mentioned | Not caught · mentioned | Not caught · not mentioned |
|---|---|---|---|---|---|---|---|---|---|
| virtio-fs Opus | 27 | 25 | 7 | 0 | 2 | 3 | 2 | 5 | 13 |
| virtio-fs Neon | 28 | 26 | 10 | 1 | 3 | 3 | 3 | 0 | 16 |
| snapshot Opus | 108 | 86 | 42 | 2 | 5 | 20 | 15 | 15 | 29 |
| snapshot Neon | 58 | 50 | 11 | 2 | 4 | 3 | 2 | 7 | 32 |
| network Opus | 54 | 39 | 15 | 0 | 2 | 12 | 1 | 17 | 7 |
| network Neon | 19 | 19 | 14 | 0 | 1 | 13 | 0 | 4 | 1 |
| **Total** | **294** | **245** | **99** | **5** | **17** | **54** | **23** | **48** | **98** |

Notes:

1. **Caught · spec after fix · not mentioned (23 bugs)**:
   - When the spec was written, the fix had already been merged, so what was verified was the fixed code.
   - The logs for writing the spec do not mention the bug, its witness, or its regression test.
2. **Not caught · mentioned (48 bugs)**:
   - For 25, the spec did not change at all; the logs merely mention these bugs.
   - For the other 23, the spec did change, but the change itself cannot rule out the revert, for example moving it into the TCB, or strengthening only the natural-language spec (8 bugs).
3. **Not caught · not mentioned (98 bugs)**, in two cases:
   - the bug is out of scope, or in the TCB;
   - the corresponding property is not mentioned in the spec and is unrelated to the top-level spec.

## 2. Case A: the PIT's restore accepts a control word with no read/write mode (perhaps view overdesign)

This bug was caught in both snapshot Opus and snapshot Neon; both belong to the 54 "caught · spec after fix · mentioned" bugs in the main table.

- **The bug**:
  - Each counter's control word has a 2-bit read/write mode `rw`, whose legal values are 1–3.
  - `restore` accepts a saved control word with `rw = 0` and returns Ok; the next time the guest accesses that counter's port, `Timer::read/write` reaches `unreachable!()` and the VMM panics.
  - This bug is related to the top-level spec.
- **Neon** added only one open spec fn, `control_rw_valid`, and put it into the PIT's inv (`forall i<3. timers[i].control_rw_valid()`).
- **Opus** added `ControlWordView`, with a spec fn `has_rw_mode()` in the view that requires `rw() != 0`.
  - The redundant part of Opus's fix: the view is only a wrapper around `ControlWord: u8` and abstracts nothing; its wf is true, its inv is also true, and a pile of open spec fns was put into it, for example:

    ```rust
    /// Whether the word sets a read/write mode (1, 2 or 3): the only kind a
    /// counter keeps as its control word.
    pub open spec fn has_rw_mode(self) -> bool {
        self.rw() != 0
    }

    pub open spec fn bcd(self) -> bool {
        self.bits & 1 != 0
    }

    /// The counting mode field (bits 1 to 3).
    pub open spec fn mode(self) -> u8 {
        (self.bits >> 1u8) & 7
    }
    ```

## 3. Case B: after the restore is acknowledged, the input gate's timeout is not cleared (perhaps view underdesign)

This bug was found in both snapshot Opus and snapshot Neon, but its revert is caught in Opus and not in Neon.

- **The bug**:
  - After a restore there is an input gate that blocks external input during recovery; `gate_deadline` is its timeout.
  - After the guest acknowledges the restore, `SnapshotRestore::restore_acknowledged` forgets to clear `gate_deadline`.
- **The original views of Opus and Neon**: in the provided spec, `SnapshotRestoreView` has no `gate_deadline`.
- **After seeing the bug, Opus added it to the view**: `gate_armed` (i.e., `gate_deadline is Some`) and `input_gated`, and then added the corresponding check to wf.
- **Neon saw the bug but did not change the spec**: its inv is always true and never mentions `gate_deadline`.
  - Neon's fix only changed the source code and added a regression test.
  - The log says "rejected by: … gate lifecycle | checked: passed". This field is supposed to record whether the spec can reject this bug. It claims "yes" with only regression tests.

## 4. Data sources

The data come from 6 OpenVMM runs of ISP 8.x Paver, all in `noah-verification/experiments`. Each link below points to the commit used for the revert experiment:

- snapshot Opus (`isp-8.0/claude/openvmm-snapshot`): [358cb39](https://github.com/noah-verification/experiments/commit/358cb391811cc5f55a5d01b3e34002c5d5f8471d)
- snapshot Neon (`isp-8.2/neon/openvmm-snapshot`): [0792a34](https://github.com/noah-verification/experiments/commit/0792a349ed9fb57405335a2cf30c139a6fe6a611)
- virtio-fs Opus (`isp-8.1/claude/openvmm-virtiofs`): [f170cae](https://github.com/noah-verification/experiments/commit/f170caec193efa83e37ba813622b45aabb8b5385)
- virtio-fs Neon (`isp-8.2/neon/openvmm-virtiofs`): [33375d7](https://github.com/noah-verification/experiments/commit/33375d735f39a7612c4e989032335e89d2f3a755)
- network Opus (`isp-8.3/claude/openvmm-net/conditional`): [3d0161f](https://github.com/noah-verification/experiments/commit/3d0161f1e6fcd0e460837fc69193ec2ea6481c49)
- network Neon (`isp-8.3/neon/openvmm-net`): [a924ac8](https://github.com/noah-verification/experiments/commit/a924ac82271ef9309bc69c6c885532c5a6e982e7)
