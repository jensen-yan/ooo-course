# Notes

- User prefers Chinese by default.
- Teaching focus: core concepts, key design tradeoffs, and how high performance is achieved under timing/area constraints.
- Treat "midcore" as a working term for a middle design point on the performance-area-power curve: wider and more speculative than an in-order or tiny efficiency core, but less extreme than a flagship commercial performance core. Revisit this definition if the user means a specific XiangShan or commercial-core taxonomy.
- Prefer lessons that map concept -> XiangShan doc -> XS-GEM5 source path -> design tradeoff.
- Do not overwhelm with every module at once. Start with the instruction lifecycle and the bottleneck model, then zoom into Rename, direct placement / dispatch action, IssueQueue, DataPath, LSQ, Redirect, and Commit one at a time.
- User has read the first lesson/reference material and wants to keep focusing on concepts before diving into GEM5 code details.
- Important correction from user: current KMHV3 has removed the dedicated Dispatch stage / dispatchQueue. Keep "dispatch" as a conceptual action only: allocating/enqueuing work into ROB/LSQ/IQ still exists, but it should not be taught as an independent KMHV3 pipeline stage.
- User says the initial lessons are fairly easy. Increase density: include more design scenarios, bottleneck reasoning, and timing/area tradeoff exercises while still staying concept-first.
- User learned that ROB/LSQ allocation must happen before issue: loads/stores need ordered LQ/SQ identities when they enter the backend waiting structures, not after they are selected for execution.
- User completed the IssueQueue wakeup/select lesson and found it valuable. Continue at similar or slightly higher density.
- User continued to Lesson 0006 after DataPath. Keep exercises challenging enough to connect performance knobs together, not just define module names.
- Lesson 0007 should preserve the user's correction: current KMHV3 has no independent Dispatch stage, so LSQ allocation should be taught as direct-placement / rename-boundary allocation even when upstream docs use "Dispatch" terminology.
- User completed Lesson 0007 and asked for the next lesson to be committed. Lesson 0008 focuses on execution units as time resources: latency, throughput, pipelining, writeback ports, and issue feedback.
- User completed Lesson 0008 and asked about total course length. Tentative answer: 12-14 lessons, with Lessons 1-9 forming the main OOO backend loop and later lessons consolidating frontend/backend coupling, vector/fp scaling, commercial core comparison, and XS-GEM5 code reading.
- User asked to fill in the rest of the course in one batch. Final course structure is 14 lessons: 1-9 core OOO loop, 10 throughput coupling, 11 vector/fp scaling, 12 commercial comparison, 13 XS-GEM5 reading, 14 capstone design.
- User found the final batch too short, especially vector/fp, commercial core comparison, and XS-GEM5 code reading. Add deeper supplement lessons rather than forcing every concept into the original 14-lesson arc. Current structure is 14 core lessons plus 3 deep dives: 0015 vector/fp deep dive, 0016 commercial-core deep comparison, 0017 XS-GEM5 reading trails.
