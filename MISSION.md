# Mission: OOO Midcore Architecture

## Why
I want to build a practical mental model of modern out-of-order, multi-issue CPU cores so I can read XiangShan Kunminghu V2/V3 backend designs and the corresponding XS-GEM5 source with engineering judgment. The goal is not just to recite pipeline stage names, but to understand the key performance, timing, area, and power tradeoffs that decide whether a core design can actually close timing and run fast.

## Success looks like
- Explain the lifecycle of one instruction from decode through commit, including where the machine is in-order and where it becomes out-of-order.
- Read XiangShan Kunminghu backend documentation and map a design block to the equivalent XS-GEM5 model code.
- Compare a midcore-style design point with a large commercial performance core in terms of width, window size, physical register files, issue queues, bypassing, and recovery cost.
- Reason about why a seemingly "bigger" structure can hurt frequency, area, power, or verification even when it improves peak IPC.
- Debug or discuss backend bottlenecks using terms like ROB, RAT, free list, issue queue, wakeup/select, LSQ, writeback, redirect, and commit.

## Constraints
- Prefer Chinese explanations with English terms kept where they match code and papers.
- Anchor lessons in trusted sources first: XiangShan design docs, the local XS-GEM5 checkout, gem5 O3 documentation, and official vendor optimization/manual material.
- Lessons should be short and reusable, with durable reference pages rather than one-off chat explanations.
- Treat commercial processor details carefully: exact structures are often proprietary, so distinguish official claims, measured behavior, reverse engineering, and inference.

## Out of scope
- Frontend branch predictor internals beyond what is needed to understand backend redirects.
- Full physical design flow and SRAM/compiler implementation details, except where they directly explain backend timing and area constraints.
- Full ISA semantics, OS boot, cache-coherence protocol design, or vector arithmetic algorithms unless a backend lesson needs them.
