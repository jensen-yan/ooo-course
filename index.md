---
layout: default
title: OOO Midcore Course
---

# OOO Midcore Course

这是一组面向乱序多发射处理器后端的概念课程，重点关注 XiangShan Kunminghu V3、XS-GEM5 配置锚点，以及高性能设计在时序、面积、功耗约束下的关键权衡。

课程适合从后端流水线的整体地图开始读，然后逐步进入 Rename、IssueQueue、DataPath、ROB/Commit、LSQ 等模块。每一讲都是独立 HTML 页面，可以直接在浏览器中打开。

## Lessons

1. [OOO Core Backend Map](lessons/0001-ooo-core-backend-map.html)  
   Decode、Rename、Issue、Execute、Writeback、Commit 的整体地图。

2. [Rename and Physical Registers](lessons/0002-rename-physical-registers.html)  
   RAT、FreeList、物理寄存器、RAW/WAR/WAW、move elimination。

3. [Direct Placement without Dispatch Stage](lessons/0003-direct-placement-without-dispatch-stage.html)  
   KMHV3 删除独立 Dispatch stage 后，ROB/IQ/LSQ 入队与资源检查如何前移。

4. [IssueQueue Wakeup and Select](lessons/0004-issuequeue-wakeup-select.html)  
   ready、age matrix、wakeup/select、推测唤醒、未来写回冲突。

5. [DataPath and Register File Ports](lessons/0005-datapath-register-file-ports.html)  
   后读寄存器堆、OG0/OG1、读写口仲裁、Reg Cache、BypassNetwork。

6. [ROB, Commit, and Redirect](lessons/0006-rob-commit-redirect.html)  
   顺序提交、精确异常、物理寄存器释放、redirect、snapshot/walk 恢复。

7. [LSQ, Memory Ordering, and Replay](lessons/0007-lsq-memory-ordering-replay.html)  
   LoadQueue、StoreQueue、store-to-load forwarding、RAW violation、LoadQueueReplay。

8. [Execute, FU Latency, and Writeback](lessons/0008-execute-fu-latency-writeback.html)  
   ExuBlock、ExuUnit、FU latency、pipelined/non-pipelined、WbFuBusyTable、写回冲突。

9. [Branch Redirect and Prediction Recovery](lessons/0009-branch-redirect-recovery.html)  
   BPU、FTQ、redirect、RAS/history 恢复、frontend refill、总 flush penalty。

10. [Frontend/Backend Throughput Coupling](lessons/0010-frontend-backend-throughput-coupling.html)  
    fetch、decode、rename、issue、commit、ROB/LSQ 共同决定 sustained IPC。

11. [Vector/FP Resource Scaling](lessons/0011-vector-fp-resource-scaling.html)  
    vset/vtype/vstart、宽 RF、向量访存、长延迟和拆分 uop。

12. [Commercial Core Comparison](lessons/0012-commercial-core-comparison.html)  
    顶尖商用核、移动大核、midcore、小核的设计取向和权衡。

13. [XS-GEM5 Code Reading](lessons/0013-xs-gem5-code-reading.html)  
    从 `kmhv3.py`、`FUScheduler.py`、`BaseO3CPU.py` 到 C++ 细节。

14. [Midcore Capstone Design](lessons/0014-midcore-capstone-design.html)  
    综合设计一个 8-wide midcore 后端，并解释资源配平。

15. [Vector/FP Deep Dive](lessons/0015-vector-fp-deep-dive.html)
    深入 RF 端口、vtype/vl/vstart、FP/Vec FU、向量访存、精确异常和时序面积约束。

16. [Commercial Core Deep Comparison](lessons/0016-commercial-core-deep-comparison.html)
    用证据分层和瓶颈迁移方法比较旗舰商用核、移动大核、midcore、小核。

17. [XS-GEM5 Reading Trails](lessons/0017-xs-gem5-reading-trails.html)
    按 Rename、Issue/FU、LSQ/Replay、Commit/Recovery 四条线读 XS-GEM5 代码。

## Reference Sheets

- [Pipeline reference](reference/0001-ooo-backend-map.html)
- [XS-GEM5 code map](reference/0002-xs-gem5-code-map.html)
- [Direct placement tradeoffs](reference/0003-direct-placement-tradeoffs.html)
- [IssueQueue wakeup/select](reference/0004-issuequeue-wakeup-select.html)
- [DataPath / RF ports](reference/0005-datapath-register-file-ports.html)
- [ROB / Commit / Redirect](reference/0006-rob-commit-redirect.html)
- [LSQ / Memory Ordering / Replay](reference/0007-lsq-memory-ordering-replay.html)
- [Execute / FU Latency / Writeback](reference/0008-execute-fu-latency-writeback.html)
- [Branch Redirect / Prediction Recovery](reference/0009-branch-redirect-recovery.html)
- [Throughput Coupling](reference/0010-throughput-coupling.html)
- [Vector / FP Scaling](reference/0011-vector-fp-scaling.html)
- [Commercial Core Comparison](reference/0012-commercial-core-comparison.html)
- [XS-GEM5 Code Reading Map](reference/0013-xs-gem5-code-reading-map.html)
- [Midcore Design Checklist](reference/0014-midcore-design-checklist.html)
- [Vector / FP Deep Dive Checklist](reference/0015-vector-fp-deep-dive-checklist.html)
- [Commercial Core Reading Framework](reference/0016-commercial-core-reading-framework.html)
- [XS-GEM5 Reading Trails](reference/0017-xs-gem5-reading-trails.html)

## Planned Arc

这门课现在是一条 14 讲核心路径，加 3 讲深水区补充。前 9 讲建立乱序后端主闭环；第 10-14 讲完成系统级吞吐、向量/浮点资源缩放、顶尖商用核对比、XS-GEM5 代码导读，以及综合设计题；第 15-17 讲把 Vector/FP、商用核比较、XS-GEM5 代码阅读扩展到更适合组内深入讨论的版本。

## Source Notes

- [Mission](MISSION.md)
- [Resources](RESOURCES.md)
- [Learning records](learning-records/)

## Deployment

For GitHub Pages, enable Pages for this repository and choose the `main` branch root as the source. GitHub Pages will render this `index.md` as the course landing page, while lesson and reference HTML files are served as static pages.
