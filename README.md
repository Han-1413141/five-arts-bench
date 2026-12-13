# 五术 AI 基准集 · Five Arts Bench

![五术、历算与古籍共 10 个评测项目，按赛事、档案、观测与文献分别核对](assets/overview.svg)

**[命理双盘](https://github.com/Han-1413141/mingli-paired-bench)　·　[占卜实案](https://github.com/Han-1413141/divination-arena-bench)　·　[十个项目](#按任务选卷)　·　[复现实验](#从哪份材料开始)　·　[机器可读目录](index.json)**

在香港六例的历史实验中，Step-5/max 看八字和紫微斗数各答对 **9/30**。两份首答有 **21 题**选择不同，其中 12 题一对一错，9 题都选错了。

这套基准把传统术数和相关史料里的问题整理成可以逐题核对的任务。读者能沿着一道题查到模型看见了什么、哪些条件发生了变化，以及答案取自哪次比赛、哪份档案、哪条观测或哪一种底本。

## 两组可以直接查证的对照

| [命理 · 同一命例换盘](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/step-hk30-six-case-results.md) | [占卜 · 同一次问事换输入](https://github.com/Han-1413141/divination-arena-bench/tree/main/questions/44) |
| --- | --- |
| 2013 年的学历题中，八字组选择「预科毕业」，紫微组选择「大学以上」。赛事认可哪一项，可以按原题号 `Q047` 查询。[查看逐题答案](https://github.com/Han-1413141/mingli-paired-bench/blob/main/data/sources/step-hk30-six-case-items.csv) | 截至二月中旬回访，失主报告找回手机了吗？保留同一次提问，分别提供原盘、删去查表资料的盘面、仅有时刻的问题等六种输入。换序和重排产生 960 份输入，仍是同一百宗问事。[查看试卷设计](https://github.com/Han-1413141/divination-arena-bench/blob/main/questions/44/README.md) |

## 按任务选卷

| 专题 | 评测任务 | 在公开仓库里可以做什么 |
| --- | --- | --- |
| 命 · [命理赛事双盘对照](https://github.com/Han-1413141/mingli-paired-bench) | 用八字和紫微斗数回答同一组人生经历题 | 对照 206 道双盘题，另查 83 道原盘题、588 道知识题和[历次实测](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/benchmark-guide.md) |
| 命 · [人生事件定年](https://github.com/Han-1413141/life-event-timing-bench) | 从候选年份或年龄段选出事件发生时间 | 查看 15 个命例、26 道题的清单，配合命理主库出卷、评分 |
| 卜 · [占卜实案与同案对照](https://github.com/Han-1413141/divination-arena-bench) | 看提问时的盘、卦或牌，用事后记录核对判断 | 检索 2,214 宗实占与 556 道知识题，查看[赛事冠军原答统计](https://github.com/Han-1413141/divination-arena-bench/blob/main/docs/modern100/HUMAN_REFERENCE.md)。正式评分另需裁判卷 |
| 相 · [风水选址与建筑朝向](https://github.com/Han-1413141/fengshui-bench) | 还原选址决定、实地朝向和建筑布局 | 读取 811 道实测题与 305 道知识题，离线评分 70 道开发题 |
| 相 · [历史手相与面相 · 轻量版](https://github.com/Han-1413141/palm-face-bench-lite) | 从原刊征答入手，匹配经历和年龄 | 查看 7 位当事人、137 道知识题，试评 2 案和 70 道知识题 |
| 相 · [历史手相与面相 · 研究版](https://github.com/Han-1413141/historical-palm-face-bench) | 复核人物经历、相书、问卷与掌图修复 | 查阅 30 人的 120 项事件、153 道知识题、11 道问卷题和 66 道修复题，复现四卷评分 |
| 山 · [太极拳与健身气功](https://github.com/Han-1413141/taichi-qigong-bench) | 预测下一场得分、名次或随访观测值 | 查阅 2,727 道实测题和 275 道知识题的分布、来源及程序成绩。逐题记录未公开 |
| 医 · [医案与医学文献复现](https://github.com/Han-1413141/medical-case-literature-bench) | 核对原刊选方、病例记载与医籍著录 | 下载全部 1,198 题、答案和离线评分器，分别评阅五卷。仅供文献研究 |
| 历算 · [天象观测预报与历算](https://github.com/Han-1413141/astronomy-forecast-bench) | 预报新月可见性、掩星站点和食甚时刻 | 下载 11,132 道观测预报题及历史、历表、古历与知识卷，使用完整研究包核分 |
| 古籍 · [甲骨缀合与古籍复原](https://github.com/Han-1413141/manuscript-reconstruction-bench) | 拼合断口、编联残简、复原缺字 | 导出 261 项实测任务和 217 道知识题，下载 324 幅题图并检查答卷。正式答案分开保管 |

## 从哪份材料开始

**亲手试一道题**　从[皇陵选址](https://github.com/Han-1413141/fengshui-bench#readme)或[四枚历谱残简](https://github.com/Han-1413141/manuscript-reconstruction-bench#readme)开始。前者能当场揭晓，后者可以直接导出模型输入。

**复核一份成绩**　[命理旧版紫微百题](https://github.com/Han-1413141/mingli-paired-bench/blob/main/docs/ziwei-100.md)保留同题模型与冠军的成绩。[太极拳得分预测](https://github.com/Han-1413141/taichi-qigong-bench/blob/main/data/shan/practice-results.json)同时记录误差与作答覆盖率，可以检查程序少答了多少题。

**设计一轮对照**　先固定题号、模型版本、工具权限和作答次数，再改变盘面、题图或资料范围。新做命理主卷时，每次只给模型一道题。参考答案、研究索引和同案其他答卷留在评分端，首答、弃答和技术补测分别记录。

### 哪些数据有重合

定年专项的 26 题均取自命理主卷。相学轻量版的 7 个案例和 137 道知识题也收录在研究版中。研究版公开了答案，两版适合复现和对照，不能互作未见测试集。各项目按原题、事件、人物或观测组报告成绩，跨库不合计总题数或总分。

[项目清单与入口](index.json) · [拆分前的归档版本](https://github.com/Han-1413141/five-arts-bench/tree/combined-2026-12-13)
