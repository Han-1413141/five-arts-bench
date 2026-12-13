# 五术 AI 基准集

这里汇集 **9 个 AI 评测仓库**，覆盖山、医、命、相、卜及相关的历算和古籍整理。每个仓库都说明模型能看到什么、需要交什么答案，以及用什么记录评分。

## 全种类命理与占卜

### [全种类 AI 命理基准集](https://github.com/Han-1413141/mingli-paired-bench)

**实测 289 题，知识 588 题。** 比如命主在哪年结婚，给模型看八字盘和紫微盘，它会作出相同判断吗？

- [国内主卷](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/china-time.md)有 94 道题，来自 34 个命例，可以按比赛公布的出生资料重建命盘。主卷之外还有 35 道原报时辰题、77 道二手答案题和 83 道其他赛事原盘题。
- [逐题审查记录](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/contest-review.md)说明如何从 716 道赛事原题中选出 289 道。每道题只算一次。
- [18 组命盘与算法实验](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/step-hk30-six-case-results.md)使用同一批香港命例，对比八字、紫微斗数、七政四余、人类图、唐四柱等不同输入。成绩按原实验的 30 题报告。
- [命理体系目录](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/coverage-index.md)列出 159 个体系、方法、地方分支和文献条目。

### [全种类 AI 占卜基准集](https://github.com/Han-1413141/divination-arena-bench)

**只给 AI 看当时的问题和卦、盘或牌，用后来记录的结果核对它的判断。** 收录六爻、奇门遁甲、大六壬、梅花易数、塔罗、卢恩符文、卜问占星等。

- [按术数选题](https://github.com/Han-1413141/divination-arena-bench/tree/main/questions)可查 **2,214 宗**去重后的现代实占，保留 37 个原始术数标签，其中 16 类各有至少 100 宗。
- [天机六爻联赛百题](https://github.com/Han-1413141/divination-arena-bench/tree/main/benchmarks/study_resources/tianji_strict_100)保留各期冠军原答。冠军在对应的 100 道原题上合计答对 71 题。
- [模型实测](https://github.com/Han-1413141/divination-arena-bench/tree/main/results)按试卷列成绩。另有 [556 道知识题](https://github.com/Han-1413141/divination-arena-bench/tree/main/knowledge)，按原文另行评分。

## 其他专题

| 专题 | 任务举例 | 公开内容 |
| --- | --- | --- |
| 山 · [太极拳与健身气功](https://github.com/Han-1413141/taichi-qigong-bench) | 根据选手过去的成绩，估计下一场的得分 | 2,727 道实测题与 275 道知识题的来源、题量和程序结果 |
| 医 · [中医医案](https://github.com/Han-1413141/tcm-case-bench) | 遮去方名，用选方前的病情摘要还原文献所载选方 | 25 例医案、18 道医籍题，均可本地评分。仅供文献研究 |
| 命 · [人生大事发生在哪一年？](https://github.com/Han-1413141/life-event-age-bench) | 给出命盘和候选年份，判断首次结婚、迁居等事件发生的时间 | 命理主卷中的 26 道定年题，15 个命例 |
| 相 · [手相与面相](https://github.com/Han-1413141/palm-face-bench) | 看历史掌印和照片，回顾当事人曾有的经历 | 7 个历史案例、137 道知识题，公开 2 个案例和 70 道知识题的答案 |
| 相 · [风水选址与建筑布局](https://github.com/Han-1413141/fengshui-bench) | 看地形和宅院记录，判断一座建筑实际朝向哪里 | 811 道实测题、305 道知识题，70 道开发题可评分 |
| 历算 · [天象预报](https://github.com/Han-1413141/astro-calendar) | 预报某地当晚能否看见新月 | 11,132 道观测预报题，另有历史天象、历算和知识题，提供试卷与完整研究包 |
| 古籍 · [残片拼合与文字复原](https://github.com/Han-1413141/text-witness-bench) | 从候选甲骨残片中找出能沿断口拼合的一片 | 261 项实测任务、324 幅图、217 道知识题，可导出试题和检查答卷格式 |

## 从哪里开始

想先试一道题，可以打开[原刊手部照片](https://github.com/Han-1413141/palm-face-bench#readme)或[皇陵选址题](https://github.com/Han-1413141/fengshui-bench#readme)。想看模型和真人同卷比较，可以直接看[旧版紫微斗数百题成绩](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/ziwei-100.md)。

人生事件定年专项取自命理主卷，26 题不再重复计数。各专题的实测题按比赛揭晓、档案或观测结果判分，知识题按指定文献另计。

[全部仓库清单](index.json) · [拆分前的版本](https://github.com/Han-1413141/five-arts-bench/tree/combined-2026-12-13)
