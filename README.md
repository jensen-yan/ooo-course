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
- Pipeline reference: [reference/0001-ooo-backend-map.html](./reference/0001-ooo-backend-map.html)
- XS-GEM5 code map: [reference/0002-xs-gem5-code-map.html](./reference/0002-xs-gem5-code-map.html)
- Direct placement reference: [reference/0003-direct-placement-tradeoffs.html](./reference/0003-direct-placement-tradeoffs.html)
- IssueQueue reference: [reference/0004-issuequeue-wakeup-select.html](./reference/0004-issuequeue-wakeup-select.html)
- DataPath reference: [reference/0005-datapath-register-file-ports.html](./reference/0005-datapath-register-file-ports.html)
- ROB / Commit / Redirect reference: [reference/0006-rob-commit-redirect.html](./reference/0006-rob-commit-redirect.html)
- LSQ / Memory Ordering / Replay reference: [reference/0007-lsq-memory-ordering-replay.html](./reference/0007-lsq-memory-ordering-replay.html)
- Execute / FU Latency / Writeback reference: [reference/0008-execute-fu-latency-writeback.html](./reference/0008-execute-fu-latency-writeback.html)
- Branch Redirect / Prediction Recovery reference: [reference/0009-branch-redirect-recovery.html](./reference/0009-branch-redirect-recovery.html)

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
10. Then: frontend/backend bandwidth coupling, vector/fp resource scaling, commercial core comparison, and XS-GEM5 code reading.

## Planned Length

The course is currently planned as roughly 12-14 lessons. Lessons 1-9 build the main out-of-order backend control loop. The remaining lessons should consolidate system-level performance tradeoffs and connect the concepts to commercial designs and XS-GEM5 code.
