# OOO Midcore Architecture Resources

## Knowledge

- [XiangShan Kunminghu V3 backend overview](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/)
  Primary source for the V3 backend map and headline specs: decode/rename/dispatch width, physical register counts, ROB size, retirement width, ROB compression, snapshots, RAB, and writeback/commit support.
- [XiangShan Kunminghu V3 BPU](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/frontend/BPU/)
  Primary source for the frontend branch predictor hierarchy and BPU configuration context.
- [XiangShan Kunminghu V3 FTQ](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/frontend/FTQ/)
  Use for prediction-block lifecycle, redirect recovery, BPU training, RAS/history recovery state, and frontend/backend redirect timing.
- [XiangShan Kunminghu V3 CtrlBlock](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/CtrlBlock/)
  Primary source for Decode, FusionDecoder, Rename, Dispatch, ROB, Redirect, Snapshot, and the statement that most CtrlBlock stages are in-order while issue queue is the first out-of-order structure.
- [XiangShan Kunminghu V3 Rename](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/CtrlBlock/Rename/)
  Use for RAT/free-list behavior, physical register allocation, move elimination, redirect recovery, and re-rename.
- [XiangShan Kunminghu V3 Scheduler](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/Schedule_And_Issue/Scheduler/)
  Use for the four scheduler families: integer, floating point, vector, and memory; also useful for Dispatch-to-IQ readiness behavior.
- [XiangShan Kunminghu V3 IssueQueue](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/Schedule_And_Issue/IssueQueue/)
  Use for issue queue responsibilities: enqueue, age maintenance, oldest-ready selection, speculative wakeup, and writeback conflict prediction.
- [XiangShan Kunminghu V3 DataPath](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/DataPath/DataPath/)
  Use for post-issue operand generation, register-file read/write arbitration, Reg Cache, OG0/OG1, and why post-issue register reads create port pressure.
- [XiangShan Kunminghu V3 ExuUnit](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/ExuBlock/ExuUnit/)
  Use for FU composition, ExuUnit busy behavior, deterministic vs uncertain latency, writeback aggregation, and clock gating.
- [XiangShan Kunminghu V3 vector function units](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/FunctionUnit/VecFunctionUnit/)
  Use for vector FU taxonomy: vset, vipu, vialu, vppu, vimac, vidiv, vfalu, vfma, vfdiv, vfcvt, and vector uop behavior.
- [XiangShan Kunminghu V3 floating-point function units](https://docs.xiangshan.cc/projects/design/zh-cn/kunminghu-v3/backend/FunctionUnit/FpFunctionUnit/)
  Use for FP FU taxonomy and long-latency floating-point execution context.
- [gem5 O3CPU documentation](https://www.gem5.org/documentation/general_docs/cpu_models/O3CPU)
  Primary source for upstream gem5's O3 model stages and the IEW stage, including how dispatch, issue, execute, and writeback are grouped in gem5.
- [Intel 64 and IA-32 architecture manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
  Official Intel reference hub. Use for architectural behavior, performance-monitoring events, and optimization manuals when comparing commercial x86 cores from the software-observable side.
- [Apple M4 official announcement](https://www.apple.com/newsroom/2024/05/apple-introduces-m4-chip/)
  Official Apple product-level source. Use only for public product positioning and high-level performance/efficiency claims, not for private backend structures.
- Local: [/Users/yanyue/Downloads/后端上手指南.md](file:///Users/yanyue/Downloads/%E5%90%8E%E7%AB%AF%E4%B8%8A%E6%89%8B%E6%8C%87%E5%8D%97.md)
  User-provided onboarding guide. Use for the course sequence: normal instruction flow, redirect path, debug orientation, ROB index tracing, and module-as-black-box learning strategy.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/README.md](file:///Users/yanyue/workspace/cursor-test/GEM5/README.md)
  XS-GEM5 overview. Use to understand the repository's claim that it is a XiangShan-calibrated full-system RISC-V simulator with Kunminghu V2/V3 configuration variants.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/src/cpu/o3/BaseO3CPU.py](file:///Users/yanyue/workspace/cursor-test/GEM5/src/cpu/o3/BaseO3CPU.py)
  XS-GEM5 O3 parameter source: fetch/decode/rename widths, dispatch stage knobs, writeback/commit widths, ROB entries, LSQ entries, physical registers, squash width, and ROB compression policy.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/configs/common/FUScheduler.py](file:///Users/yanyue/workspace/cursor-test/GEM5/configs/common/FUScheduler.py)
  Scheduler/IQ/FU mapping source for Kunminghu and KMHV3 scheduler variants.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/configs/common/xiangshan.py](file:///Users/yanyue/workspace/cursor-test/GEM5/configs/common/xiangshan.py)
  XiangShan core configuration entry point that maps RiscvO3CPU to KunminghuScheduler and defines smaller ECore variants.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/configs/example/kmhv3.py](file:///Users/yanyue/workspace/cursor-test/GEM5/configs/example/kmhv3.py)
  Current KMHV3 configuration. Use for the important dispatch-stage nuance: this config sets `enableDispatchStage = False`, so direct Rename-to-IEW/IQ placement must be discussed separately from the conceptual dispatch action.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/src/cpu/o3/iew.cc](file:///Users/yanyue/workspace/cursor-test/GEM5/src/cpu/o3/iew.cc)
  XS-GEM5 dispatch/writeback implementation. Use for concrete code-level lifecycle tracing after Rename.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/src/cpu/o3/rename_map.cc](file:///Users/yanyue/workspace/cursor-test/GEM5/src/cpu/o3/rename_map.cc)
  XS-GEM5 rename-map implementation, including free-list allocation, bypass rename for move elimination/constant folding, and physical-register reference count handling.
- Local: [/Users/yanyue/workspace/cursor-test/GEM5/src/cpu/FuncUnit.py](file:///Users/yanyue/workspace/cursor-test/GEM5/src/cpu/FuncUnit.py)
  XS-GEM5 function-unit abstraction. Use for `opLat`, `pipelined`, and FU descriptor semantics in execute/writeback and vector/fp deep dives.

## Wisdom (Communities)

- [OpenXiangShan GitHub organization](https://github.com/OpenXiangShan)
  Best public entry point for XiangShan-related repositories, issues, and discussions.
- [gem5 documentation and community](https://www.gem5.org/documentation/)
  Use when simulator behavior is unclear or when XS-GEM5 needs to be compared against upstream gem5.
- Internal/local XS-GEM5 checkout notes
  Use local commit history, README, ARCHITECTURE.md, and existing scripts before assuming upstream gem5 behavior applies directly.

## Gaps

- Commercial Apple/AMD/Arm core internals need a carefully curated source pack. Lesson 0016 now teaches source confidence explicitly, but exact backend structures should still be treated as official only when vendor documentation says so.
- Kunminghu V2 RTL documentation should be indexed separately if a stable local or public copy is available. For now, the local XS-GEM5 README and V3 docs are the stable anchors.
