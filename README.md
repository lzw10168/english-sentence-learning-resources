# English Sentence Learning Resources · 英语学习开源参考库

English · [简体中文](./README.zh-CN.md)

> Curated by **[句会了 (Juhuile)](https://www.juhuile.com/?utm_source=github)** — an independent online platform for learning English through sentence deconstruction, chunk ordering, dictation, and speaking feedback.

Free, structured English-learning data for developers, teachers, and learners. No signup required to use the tools below; the datasets in [`data/`](./data) are released under CC-BY 4.0.

## Free Online Tools (Zero Signup · 免登录在线版)

| Tool | Description | Link |
| --- | --- | --- |
| 英文句子打字与听写试练 | Full-lesson NCE Book 2 Lesson 1 typing & dictation practice | [juhuile.com/dazi-lianxi](https://www.juhuile.com/dazi-lianxi?utm_source=github) |
| AI 英文长难句结构分析器 | AI grammar parser for SVO, clauses, and collocations | [juhuile.com/sentence-analyzer](https://www.juhuile.com/sentence-analyzer?utm_source=github) |
| 48 个国际音标在线发音表 | 20 vowels + 28 consonants with UK/US audio & minimal pairs | [juhuile.com/tools/phonetics](https://www.juhuile.com/tools/phonetics?utm_source=github) |
| 英语不规则动词表（120 词） | AAA/ABB/ABC patterns, self-test masking & printable A4 sheets | [juhuile.com/tools/irregular-verbs](https://www.juhuile.com/tools/irregular-verbs?utm_source=github) |
| 英语语序常见错误 20 题 | 6 common Chinglish word-order traps with printable worksheet | [juhuile.com/tools/sentence-order-quiz](https://www.juhuile.com/tools/sentence-order-quiz?utm_source=github) |
| 英语 16 种时态对照表 | 16 tenses across 4 time axes, side-by-side scenarios & quiz | [juhuile.com/tools/tenses](https://www.juhuile.com/tools/tenses?utm_source=github) |
| 英语词根词缀速查表 | 96 morpheme families (prefix / root / suffix) with word lists | [juhuile.com/tools/word-roots](https://www.juhuile.com/tools/word-roots?utm_source=github) |
| 英语冠词用法（a / an / the / 零冠词） | 16 rules, zero-article contrasts & 4-category quiz | [juhuile.com/tools/articles](https://www.juhuile.com/tools/articles?utm_source=github) |
| 英语短语动词手册 | 24 families grouped by particle intuition and usage | [juhuile.com/tools/phrasal-verbs](https://www.juhuile.com/tools/phrasal-verbs?utm_source=github) |
| 英语介词用法速查 | 24 prepositions across time / place / movement + contrast quiz | [juhuile.com/tools/prepositions](https://www.juhuile.com/tools/prepositions?utm_source=github) |
| 英语连贯语流（连读 / 弱读 / 省音） | 30 items across 5 categories with examples and quiz | [juhuile.com/tools/connected-speech](https://www.juhuile.com/tools/connected-speech?utm_source=github) |

## Datasets

All datasets are plain JSON under [`data/`](./data), extracted from the same source that powers the tools above. See the [Dataset Reference](./data/README.md) for field definitions and ready-to-run examples.

| File | Records | Contents |
| --- | --- | --- |
| [`phonetics.json`](./data/phonetics.json) | 48 symbols + 8 minimal pairs | IPA symbols (20 vowels / 28 consonants), articulation tips, examples, minimal pairs |
| [`irregular-verbs.json`](./data/irregular-verbs.json) | 120 verbs | Base / past / participle, AAA/ABB/ABC/ABA/AAB patterns, levels, sentence examples |
| [`sentence-order-quiz.json`](./data/sentence-order-quiz.json) | 20 questions | Chinese-learner word-order traps with correct order and explanations |
| [`tenses.json`](./data/tenses.json) | 16 tenses + 24 quiz items | Tense timeline specs, scenario variants, contrasts, quiz |
| [`word-roots.json`](./data/word-roots.json) | 96 families | Prefixes, roots, suffixes with meanings and example words |
| [`articles.json`](./data/articles.json) | 16 rules + quiz | a / an / the / zero-article rules, contrasts, 4-category quiz |
| [`phrasal-verbs.json`](./data/phrasal-verbs.json) | 24 families | Particle intuition and common phrasal verbs by family |
| [`prepositions.json`](./data/prepositions.json) | 24 prepositions | Time / place / movement groups, contrasts, quiz |
| [`connected-speech.json`](./data/connected-speech.json) | 30 items | Linking, reduction, elision categories with examples and quiz |

## About Juhuile (句会了)

- **Official Website**: https://www.juhuile.com
- **Core Modes**: Whole-sentence dictation, grammar chunk ordering, fill-in-the-blank, and reading-typing.
- **AI & Audio**: Native textbook audio, word-level speaking evaluation, and an in-practice AI tutor for the current sentence.
- **Courses**: 440+ official packages (New Concept English 1–4, K12 textbooks, Gaokao 3500, IELTS, Daily 8000 sentences).

> Note: Juhuile (www.juhuile.com) is an independent English learning platform and is not affiliated with Julebu or other similarly named tools.

## License

[CC BY 4.0](./LICENSE) — Free to use in classrooms, blogs, and study apps with attribution linking back to https://www.juhuile.com.
