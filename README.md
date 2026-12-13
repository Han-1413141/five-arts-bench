# 五术 AI 基准集

这里汇集 **9 个独立的 AI 评测项目**，覆盖山、医、命、相、卜及相关的历算和古籍整理。每个仓库都说明模型能看到什么、需要交什么答案，以及用什么记录评分。

## 全种类命理与占卜

### [全种类 AI 命理基准集](https://github.com/Han-1413141/mingli-paired-bench)

**同一道题，换一种命盘，AI 会改哪些答案？** 八字、紫微斗数、七政四余、人类图、西洋占星、印度占星、韩国唐四柱等可以按题比较。

- [赛事百题](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/papers.md)来自香港四届比赛，有各届冠军的成绩作参照。
- [18 组命盘与算法对照](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/step-hk30-six-case-results.md)使用相同的 6 个命例、30 道题，可以逐题看模型改了哪些答案。
- [千题卷](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/thousand-archive-v1.1.md)包括 695 道赛事题和 305 道真实人物档案题。
- [命理资料目录](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/coverage-index.md)有 159 个条目，涵盖体系、具体方法、地方分支和文献。

### [全种类 AI 占卜基准集](https://github.com/Han-1413141/divination-arena-bench)

**只给 AI 看当时的问题和卦、盘或牌，用后来记录的结果核对它的判断。** 收录六爻、奇门遁甲、大六壬、梅花易数、塔罗、卢恩符文、卜问占星等。

- [按术数选题](https://github.com/Han-1413141/divination-arena-bench/tree/main/questions)可查 **2,214 宗**去重后的现代实占，保留 37 个原始术数标签，其中 16 类各有至少 100 宗。
- [天机六爻联赛百题](https://github.com/Han-1413141/divination-arena-bench/tree/main/benchmarks/study_resources/tianji_strict_100)保留各期冠军原答。冠军在对应的 100 道原题上合计答对 71 题。
- [模型实测](https://github.com/Han-1413141/divination-arena-bench/tree/main/results)按试卷列成绩。另有 [476 道知识题](https://github.com/Han-1413141/divination-arena-bench/tree/main/knowledge)，按原文另行评分。

## 其他专题

| 专题 | 任务举例 | 公开内容 |
| --- | --- | --- |
| 山 · [太极拳与健身气功](https://github.com/Han-1413141/taichi-qigong-bench) | 根据选手过去的成绩，估计下一场的得分 | 2,727 道实测题与 275 道知识题的来源、题量和程序结果 |
| 医 · [中医医案](https://github.com/Han-1413141/tcm-case-bench) | 遮去方名，用选方前的病情摘要还原文献所载选方 | 25 例医案、18 道医籍题，均可本地评分。仅供文献研究 |
| 命 · [人生大事发生在几岁？](https://github.com/Han-1413141/life-event-age-bench) | 估计一位运动员第一次参加奥运会时的年龄 | 305 人，默认测试卷 93 题，提供三种输入与评分程序 |
| 相 · [手相与面相](https://github.com/Han-1413141/palm-face-bench) | 看历史掌印和照片，回顾当事人曾有的经历 | 7 个历史案例、137 道知识题，公开 2 个案例和 70 道知识题的答案 |
| 相 · [风水选址与建筑布局](https://github.com/Han-1413141/fengshui-bench) | 看地形和宅院记录，判断一座建筑实际朝向哪里 | 840 道实测题、279 道知识题，75 道开发题可评分 |
| 历算 · [天象预报](https://github.com/Han-1413141/astro-calendar) | 预报某地当晚能否看见新月 | 11,132 道观测预报题，另有历史天象、历算和知识题，提供试卷与完整研究包 |
| 古籍 · [残片拼合与文字复原](https://github.com/Han-1413141/text-witness-bench) | 从候选甲骨残片中找出能沿断口拼合的一片 | 261 项实测任务、324 幅图、217 道知识题，可导出试题和检查答卷格式 |

## 从哪里开始

想先试一道题，可以打开[原刊手部照片](https://github.com/Han-1413141/palm-face-bench#readme)或[四合院入口题](https://github.com/Han-1413141/fengshui-bench#readme)。想看模型和真人同卷比较，可以直接看[紫微斗数百题成绩](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/ziwei-100.md)。

专题之间会共用同一批人物或事件。例如，出生时辰实验用的 305 人都在命理千题卷中。各卷分开报告，题量不相加。实测按比赛揭晓、档案或观测结果评分，知识题按指定文献评分。

[全部仓库清单](index.json) · [拆分前的版本](https://github.com/Han-1413141/five-arts-bench/tree/combined-2026-12-13)
