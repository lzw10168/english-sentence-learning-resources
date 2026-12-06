# Dataset Reference · 数据字典

All files are UTF-8 JSON. Every dataset is a plain object; the top-level keys are listed below. Text fields such as `zh`, `title`, `summary`, `tip`, `explanation` are in Simplified Chinese unless noted.

所有文件均为 UTF-8 编码的 JSON。下列每个文件都是一个顶层对象；未特别说明时，`zh` / `title` / `summary` / `tip` / `explanation` 等文本字段为简体中文。

| File | Records | Top-level keys |
| --- | --- | --- |
| `phonetics.json` | 48 IPA + 8 pairs | `symbols`, `minimalPairs` |
| `irregular-verbs.json` | 120 verbs | `verbs`, `patterns`, `examples` |
| `sentence-order-quiz.json` | 20 questions | `questions` |
| `tenses.json` | 16 tenses | `tenses`, `contrasts`, `quiz`, `times`, `aspects`, `scenarios` |
| `word-roots.json` | 96 families / 576 words | `families`, `kindMeta`, `totalWords` |
| `articles.json` | 16 rules | `rules`, `zeroContrasts`, `quiz`, `choices`, `groupMeta` |
| `phrasal-verbs.json` | 24 families | `families`, `particleIntuition` |
| `prepositions.json` | 24 prepositions | `prepositions`, `contrasts`, `quiz`, `groupMeta` |
| `connected-speech.json` | 30 items | `categories`, `items`, `quiz` |

---

## phonetics.json · 国际音标

- `symbols[]` — 48 个音标（20 元音 + 28 辅音）
  - `id` 唯一标识，`symbol` 音标（如 `/iː/`）
  - `category`: `vowel` | `consonant`
  - `group` 音标分组（如「前元音」），`name` 名称
  - `mouthTip` 发音口型提示，`commonMistake` 常见错误
  - `examples[]`: `{ word, ipa, zh }`
- `minimalPairs[]` — 8 组最小对立对
  - `pairLabel`, `leftSymbol` / `rightSymbol`, `leftWord` / `rightWord`, `leftIpa` / `rightIpa`, `leftZh` / `rightZh`, `tip`

## irregular-verbs.json · 不规则动词

- `verbs[]` — 120 个动词：`base`, `past`, `participle`, `zh`, `pattern`, `level`
  - `pattern`: `AAA` | `ABB` | `ABC` | `ABA` | `AAB`
  - `level`: `core` | `advanced`
- `patterns` — 五种变化模式的说明，键为模式名
- `examples` — 以动词原形为键，值为该词的语境例句集

## sentence-order-quiz.json · 英语语序题

- `questions[]` — 20 道中式英语语序陷阱题
  - `id`, `category`, `chinese` 中文原句
  - `wrongExample` 常见错误语序
  - `correctChunks[]` 正确语序的语块，`shuffledChunks[]` 打乱后的语块
  - `correctSentence`, `explanation`

## tenses.json · 16 种时态

- `tenses[]` — 16 个时态
  - `id`, `time` (`present` | `past` | `future` | `past-future`), `aspect`, `tier` (`core` | `extended`)
  - `nameZh`, `nameEn`, `formula`, `usage`, `signalWords`, `pitfall`
  - `timeline` 时间轴示意，`scenarios[]` 各情景下的句子变体
- `contrasts[]` — 6 组时态对比，含 `leftTenseId` / `rightTenseId` 指向 `tenses[].id`
- `quiz[]` — 24 道填空题，`before` + `answer` + `after` 拼成完整句
- `times[]`, `aspects[]`, `scenarios[]` — 筛选维度，各含 `id` / `label` / `en`（或 `verb`）

## word-roots.json · 词根词缀

- `families[]` — 96 个词族
  - `id`, `morpheme`（如 `un-`）, `kind` (`prefix` | `suffix` | `root`)
  - `category`, `meaning`, `tip`
  - `words[]`: `{ word, highlight, pos, zh, breakdown, exampleEn, exampleZh }`
- `kindMeta` — 三类词素的说明，键为 `prefix` / `suffix` / `root`
- `totalWords` — 词族下所有单词总数（当前 576）

## articles.json · 冠词

- `rules[]` — 16 条规则：`id`, `group` (`a` | `an` | `the` | `zero`), `title`, `formula`, `summary`, `pitfall`, `examples[]`
- `zeroContrasts[]` — 8 组零冠词对比，含 `leftEn` / `rightEn` 及其中文与标签
- `quiz[]` — 28 道选择题：`before` + `answer` + `after`，附 `options[]`、`decisionPath`、`explanation`
- `choices[]` — 四个选项的展示文案
- `groupMeta` — 规则分组说明

## phrasal-verbs.json · 短语动词

- `families[]` — 24 个动词族：`id`, `verb`, `verbZh`, `category`, `tip`
  - `items[]`: `{ phrase, particle, particleHint, zh, exampleEn, exampleZh }`
- `particleIntuition[]` — 8 个小品词的方向感说明：`{ particle, zh }`

## prepositions.json · 介词

- `prepositions[]` — 24 个介词：`id`, `word`, `group` (`time` | `place` | `movement`), `coreZh`, `rule`, `pitfall`, `examples[]`
- `contrasts[]` — 5 组易混对比，每组含 `items[]`（`label` / `en` / `zh`）
- `quiz[]` — 30 道选择题，`options[]` 为候选项
- `groupMeta` — 三个分组的说明

## connected-speech.json · 连贯语流

- `categories[]` — 6 类语音现象：`id`, `label`, `en`, `symbol`, `summary`, `tip`
- `items[]` — 30 个示例
  - `id`, `category`, `phrase`, `segments[]`
  - `segments[]`: `{ text, kind? }`，`kind` 可为 `link` / `weak` 等
  - `slowGuide` 慢速读音，`fastGuide` 快速读音，`ruleNote`
  - `sentenceEn`, `sentenceZh`
- `quiz[]` — 24 道听辨题：`audioText`, `promptZh`, `answer`, `options[]`, `segments[]`, `sentenceZh`, `explanation`

---

## Quick start · 快速上手

JavaScript / TypeScript (Node 18+):

```js
import { readFileSync } from "node:fs";

const read = (name) => JSON.parse(readFileSync(new URL(`./${name}`, import.meta.url), "utf8"));

const { symbols } = read("phonetics.json");
console.log(symbols.length); // 48

const longVowels = symbols.filter((s) => s.category === "vowel");
console.log(longVowels.map((s) => s.symbol).join(" "));
```

Python 3:

```python
import json
from pathlib import Path

data = json.loads((Path(__file__).parent / "phonetics.json").read_text(encoding="utf-8"))
print(len(data["symbols"]))  # 48
print([s["symbol"] for s in data["symbols"] if s["category"] == "vowel"])
```

Fetch from a CDN (jsDelivr), once this repo is public:

```js
const res = await fetch(
  "https://cdn.jsdelivr.net/gh/lzw10168/english-sentence-learning-resources@main/data/irregular-verbs.json",
);
const { verbs } = await res.json();
console.log(verbs.filter((v) => v.pattern === "ABB").length);
```

## License · 授权

CC BY 4.0 — 可用于课堂、博客和学习 App，但请保留署名并链接回 https://www.juhuile.com 。详见仓库根目录的 `LICENSE`。
