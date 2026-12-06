# English Sentence Learning Resources · 英语学习开源参考库

[English](./README.md) · 简体中文

> 由 **[句会了 (Juhuile)](https://www.juhuile.com/?utm_source=github)** 整理 —— 一个通过句子拆解、语序重组、听写和口语反馈来学英语的独立在线平台。

面向开发者、老师和学习者的免费英语学习结构化数据，全部以 CC BY 4.0 开源。下面的在线工具**免登录即可使用**，数据文件在 [`data/`](./data) 目录。

## 免费在线工具（免注册）

| 工具 | 说明 | 链接 |
| --- | --- | --- |
| 英文句子打字与听写试练 | 新概念二册 Lesson 1 整课打字与听写练习 | [juhuile.com/dazi-lianxi](https://www.juhuile.com/dazi-lianxi?utm_source=github) |
| AI 英文长难句结构分析器 | 自动解析主谓宾、从句与搭配 | [juhuile.com/sentence-analyzer](https://www.juhuile.com/sentence-analyzer?utm_source=github) |
| 48 个国际音标在线发音表 | 20 元音 + 28 辅音，含发音要点与最小对立对 | [juhuile.com/tools/phonetics](https://www.juhuile.com/tools/phonetics?utm_source=github) |
| 英语不规则动词表（120 词） | AAA/ABB/ABC 等变化模式，自测遮挡与 A4 打印 | [juhuile.com/tools/irregular-verbs](https://www.juhuile.com/tools/irregular-verbs?utm_source=github) |
| 英语语序常见错误 20 题 | 6 类中式英语语序陷阱，含可打印练习题 | [juhuile.com/tools/sentence-order-quiz](https://www.juhuile.com/tools/sentence-order-quiz?utm_source=github) |
| 英语 16 种时态对照表 | 4 个时间轴上的 16 种时态，情景对照 + 练习 | [juhuile.com/tools/tenses](https://www.juhuile.com/tools/tenses?utm_source=github) |
| 英语词根词缀速查表 | 96 个词族（前缀 / 词根 / 后缀）及例词 | [juhuile.com/tools/word-roots](https://www.juhuile.com/tools/word-roots?utm_source=github) |
| 英语冠词用法（a / an / the / 零冠词） | 16 条规则、零冠词对比与四类练习 | [juhuile.com/tools/articles](https://www.juhuile.com/tools/articles?utm_source=github) |
| 英语短语动词手册 | 24 个动词族，按小品词方向感归类 | [juhuile.com/tools/phrasal-verbs](https://www.juhuile.com/tools/phrasal-verbs?utm_source=github) |
| 英语介词用法速查 | 时间 / 地点 / 移动三类共 24 个介词 + 易混对比 | [juhuile.com/tools/prepositions](https://www.juhuile.com/tools/prepositions?utm_source=github) |
| 英语连贯语流（连读 / 弱读 / 省音） | 6 类现象、30 个示例与听辨练习 | [juhuile.com/tools/connected-speech](https://www.juhuile.com/tools/connected-speech?utm_source=github) |

## 数据集

全部为 [`data/`](./data) 下的纯 JSON 文件，与上述工具同源。字段说明与代码示例见 [数据字典](./data/README.md)。

| 文件 | 数量 | 内容 |
| --- | --- | --- |
| [`phonetics.json`](./data/phonetics.json) | 48 音标 + 8 组对立对 | 音标、口型提示、例词、最小对立对 |
| [`irregular-verbs.json`](./data/irregular-verbs.json) | 120 动词 | 原形 / 过去式 / 过去分词、变化模式、例句 |
| [`sentence-order-quiz.json`](./data/sentence-order-quiz.json) | 20 题 | 中式英语语序陷阱、正确语块与解析 |
| [`tenses.json`](./data/tenses.json) | 16 时态 + 24 题 | 时态时间轴、情景变体、对比、练习 |
| [`word-roots.json`](./data/word-roots.json) | 96 词族 / 576 词 | 前缀、词根、后缀及例词 |
| [`articles.json`](./data/articles.json) | 16 规则 + 练习 | a/an/the/零冠词规则、对比、练习 |
| [`phrasal-verbs.json`](./data/phrasal-verbs.json) | 24 族 | 小品词方向感与常用短语动词 |
| [`prepositions.json`](./data/prepositions.json) | 24 介词 | 时间 / 地点 / 移动分组、易混对比、练习 |
| [`connected-speech.json`](./data/connected-speech.json) | 30 项 | 连读、弱读、省音分类与示例 |

直接读取：

```js
import { readFileSync } from "node:fs";
const { symbols } = JSON.parse(readFileSync("./data/phonetics.json", "utf8"));
console.log(symbols.length); // 48
```

更多语言与用法见 [数据字典](./data/README.md)。

## 关于句会了

- **官网**：https://www.juhuile.com
- **核心模式**：整句听写、语法语块排序、填空、读打字练习
- **AI 与音频**：原版教材音频、单词级口语评测、句中 AI 辅导
- **课程**：440+ 官方课程包（新概念英语 1–4、K12 教材、高考 3500、雅思、日常 8000 句）

> 说明：句会了（www.juhuile.com）是独立的英语学习平台，与 Julebu 或其他名称相近的工具无关。

## 授权

[CC BY 4.0](./LICENSE) —— 可用于课堂、博客和学习 App，但请保留署名并链接回 https://www.juhuile.com 。
