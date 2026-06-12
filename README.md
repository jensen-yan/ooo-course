# OOO Midcore Course

This is a stateful teaching workspace for learning out-of-order, multi-issue CPU backend architecture through XiangShan Kunminghu V2/V3, XS-GEM5, and commercial processor comparisons.

## Start Here

- GitHub Pages entry: [index.md](./index.md)
- Mission: [MISSION.md](./MISSION.md)
- Resources: [RESOURCES.md](./RESOURCES.md)
- First lesson: [lessons/0001-ooo-core-backend-map.html](./lessons/0001-ooo-core-backend-map.html)
- Second lesson: [lessons/0002-rename-physical-registers.html](./lessons/0002-rename-physical-registers.html)
- Third lesson: [lessons/0003-direct-placement-without-dispatch-stage.html](./lessons/0003-direct-placement-without-dispatch-stage.html)
- Fourth lesson: [lessons/0004-issuequeue-wakeup-select.html](./lessons/0004-issuequeue-wakeup-select.html)
- Fifth lesson: [lessons/0005-datapath-register-file-ports.html](./lessons/0005-datapath-register-file-ports.html)
- Sixth lesson: [lessons/0006-rob-commit-redirect.html](./lessons/0006-rob-commit-redirect.html)
- Seventh lesson: [lessons/0007-lsq-memory-ordering-replay.html](./lessons/0007-lsq-memory-ordering-replay.html)
- Eighth lesson: [lessons/0008-execute-fu-latency-writeback.html](./lessons/0008-execute-fu-latency-writeback.html)
- Ninth lesson: [lessons/0009-branch-redirect-recovery.html](./lessons/0009-branch-redirect-recovery.html)
- Tenth lesson: [lessons/0010-frontend-backend-throughput-coupling.html](./lessons/0010-frontend-backend-throughput-coupling.html)
- Eleventh lesson: [lessons/0011-vector-fp-resource-scaling.html](./lessons/0011-vector-fp-resource-scaling.html)
- Twelfth lesson: [lessons/0012-commercial-core-comparison.html](./lessons/0012-commercial-core-comparison.html)
- Thirteenth lesson: [lessons/0013-xs-gem5-code-reading.html](./lessons/0013-xs-gem5-code-reading.html)
- Fourteenth lesson: [lessons/0014-midcore-capstone-design.html](./lessons/0014-midcore-capstone-design.html)
- Fifteenth lesson: [lessons/0015-vector-fp-deep-dive.html](./lessons/0015-vector-fp-deep-dive.html)
- Sixteenth lesson: [lessons/0016-commercial-core-deep-comparison.html](./lessons/0016-commercial-core-deep-comparison.html)
- Seventeenth lesson: [lessons/0017-xs-gem5-reading-trails.html](./lessons/0017-xs-gem5-reading-trails.html)
- Pipeline reference: [reference/0001-ooo-backend-map.html](./reference/0001-ooo-backend-map.html)
- XS-GEM5 code map: [reference/0002-xs-gem5-code-map.html](./reference/0002-xs-gem5-code-map.html)
- Direct placement reference: [reference/0003-direct-placement-tradeoffs.html](./reference/0003-direct-placement-tradeoffs.html)
- IssueQueue reference: [reference/0004-issuequeue-wakeup-select.html](./reference/0004-issuequeue-wakeup-select.html)
- DataPath reference: [reference/0005-datapath-register-file-ports.html](./reference/0005-datapath-register-file-ports.html)
- ROB / Commit / Redirect reference: [reference/0006-rob-commit-redirect.html](./reference/0006-rob-commit-redirect.html)
- LSQ / Memory Ordering / Replay reference: [reference/0007-lsq-memory-ordering-replay.html](./reference/0007-lsq-memory-ordering-replay.html)
- Execute / FU Latency / Writeback reference: [reference/0008-execute-fu-latency-writeback.html](./reference/0008-execute-fu-latency-writeback.html)
- Branch Redirect / Prediction Recovery reference: [reference/0009-branch-redirect-recovery.html](./reference/0009-branch-redirect-recovery.html)
- Throughput Coupling reference: [reference/0010-throughput-coupling.html](./reference/0010-throughput-coupling.html)
- Vector / FP Scaling reference: [reference/0011-vector-fp-scaling.html](./reference/0011-vector-fp-scaling.html)
- Commercial Core Comparison reference: [reference/0012-commercial-core-comparison.html](./reference/0012-commercial-core-comparison.html)
- XS-GEM5 Code Reading Map: [reference/0013-xs-gem5-code-reading-map.html](./reference/0013-xs-gem5-code-reading-map.html)
- Midcore Design Checklist: [reference/0014-midcore-design-checklist.html](./reference/0014-midcore-design-checklist.html)
- Vector / FP Deep Dive Checklist: [reference/0015-vector-fp-deep-dive-checklist.html](./reference/0015-vector-fp-deep-dive-checklist.html)
- Commercial Core Reading Framework: [reference/0016-commercial-core-reading-framework.html](./reference/0016-commercial-core-reading-framework.html)
- XS-GEM5 Reading Trails: [reference/0017-xs-gem5-reading-trails.html](./reference/0017-xs-gem5-reading-trails.html)

## Suggested Sequence

1. Lesson 0001: instruction lifecycle and the first performance/timing tradeoff map.
2. Lesson 0002: Rename, physical registers, move elimination, free-list recovery, and why WAR/WAW disappear but RAW remains.
3. Lesson 0003: direct Rename-to-IQ placement in KMHV3, including why deleting the dedicated Dispatch stage can reduce flush penalty.
4. Lesson 0004: IssueQueue wakeup/select and age matrix design.
5. Lesson 0005: DataPath, register file read/write ports, bypass, and Reg Cache.
6. Lesson 0006: ROB, commit, redirect, precise exception, snapshot/walk recovery, and why recovery bandwidth is a performance parameter.
7. Lesson 0007: LSQ, memory ordering, store commit, replay, store-to-load forwarding, and load/store violation recovery.
8. Lesson 0008: Execute / FunctionUnit latency model, pipelined vs non-pipelined FU behavior, writeback pressure, and FU-specific replay paths.
9. Lesson 0009: Branch redirect, prediction recovery, frontend refill, and total misprediction penalty.
10. Lesson 0010: frontend/backend bandwidth coupling and sustained IPC bottleneck analysis.
11. Lesson 0011: vector/fp resource scaling, vset/vtype/vstart, and wide RF pressure.
12. Lesson 0012: commercial-core comparison and midcore positioning.
13. Lesson 0013: XS-GEM5 code-reading route from configuration to C++ detail.
14. Lesson 0014: capstone design exercise for an 8-wide midcore backend.
15. Lesson 0015: deeper Vector/FP scaling across RF ports, FU latency, vector state, memory, and precise exceptions.
16. Lesson 0016: deeper commercial-core comparison with source confidence levels and bottleneck migration.
17. Lesson 0017: XS-GEM5 code-reading trails for Rename, Issue/FU, LSQ/Replay, and Commit/Recovery.

## Planned Length

The course is now a 14-lesson core path plus 3 deep-dive supplements. Lessons 1-9 build the main out-of-order backend control loop; Lessons 10-14 consolidate system-level throughput, vector/fp scaling, commercial comparison, XS-GEM5 code reading, and a capstone design exercise; Lessons 15-17 deepen the areas that need more engineering judgment for group discussion.
