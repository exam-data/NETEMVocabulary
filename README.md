# 考研英语词汇数据 · NETEMVocabulary

按《2025 年全国硕士研究生招生考试英语（一）考试大纲》附录 1 整理，共 **5532 个主词**。附英式音标、释义、[其他拼写](docs/sources.md#其他拼写)、语义分类、CEFR 等级、学术 / 高级词汇标记和例句。

词频按考研英语、大学英语四级和六级、英语专业四级和八级五类真题的总出现次数计算。统计时合并同一单词的不同词形。共有 **2444** 个词出现了至少 40 次。

词表浏览、Word / SQL 导出等工具见 [vocabulary-tools](https://github.com/exam-data/vocabulary-tools)，PDF 版本见 [Releases](https://github.com/exam-data/NETEMVocabulary/releases)。

## 选择词表

| 词表 | 词数 | JSON | MySQL SQL |
| --- | ---: | --- | --- |
| 完整词表 · 词频顺序 | 5532 | [netem_full_list.json](netem_full_list.json) | [SQL](data/sql/netem_full_list.sql) |
| 完整词表 · 智能重排 | 5532 | [netem_reranked.json](netem_reranked.json) | [SQL](data/sql/netem_reranked.sql) |
| 高中课标以外词汇 · 词频顺序 | 2699 | [netem_beyond_ks3000.json](netem_beyond_ks3000.json) | [SQL](data/sql/netem_beyond_ks3000.sql) |
| 高中课标以外词汇 · 智能重排 | 2699 | [netem_beyond_ks3000_reranked.json](netem_beyond_ks3000_reranked.json) | [SQL](data/sql/netem_beyond_ks3000_reranked.sql) |
| 真题核心词汇 · 词频顺序 | 3051 | [netem_core.json](data/core/netem_core.json) | [SQL](data/sql/netem_core.sql) |
| 真题核心词汇 · 智能重排 | 3051 | [netem_core_reranked.json](data/core/netem_core_reranked.json) | [SQL](data/sql/netem_core_reranked.sql) |

- **词频顺序**：按试卷文本中的出现频次排列。
- **智能重排**：综合词频、CEFR 难度、学术词汇（NAWL）和高级词汇（C1/C2）调整学习顺序。
- **高中课标以外词汇**：去掉《普通高中英语课程标准（2017 年版 2020 年修订）》3000 词后剩余的词。
- **真题核心词汇**：从完整词表中选出的考研真题核心词。

[data/catalog.json](data/catalog.json) 登记了每份词表的路径、词数、JSON 列表键和 SQL 表名。

## 快速读取

在仓库根目录运行，无需额外依赖：

```python
import json
from pathlib import Path

catalog = json.loads(Path("data/catalog.json").read_text(encoding="utf-8"))
dataset = next(item for item in catalog["datasets"] if item["id"] == "core")
document = json.loads(Path(dataset["json"]).read_text(encoding="utf-8"))
words = document[dataset["list_key"]]
print(len(words), words[0]["单词"], words[0]["释义"])
```

不同版本的顶层列表键不同，请按清单读取。SQL 文件使用 MySQL 语法，导入时会重建同名表。

每个词附英式音标（字段 `英式音标`，SQL 列 `ipa_uk`），多个读音以 `; ` 分隔，例如 `lead` 为 `/liːd/; /led/`。来源见 [来源说明](docs/sources.md#英式音标)。

## 例句

5532 词中，5115 词配真题例句，279 词配新闻例句，137 词取自其他语料，1 词未注明出处。例句译文由机器翻译，供参考。

| 单词 | 例句来源 |
| --- | --- |
| `choice` | 2013 英语二 · 阅读四 · 37题 C项 |
| `question` | 2022 英语二 · 完形填空 · 8题 |
| `cereal` | 2019.12 四级 · 卷二 · Section B |

[来源说明](docs/sources.md)列出试卷、语料库和例句选取规则。[原始出处](data/source-originals.json)按单词索引，保留完整篇名、选项和语料编号。

## 目录

```text
NETEMVocabulary/
├── netem_*.json                   # 完整与超课标词表，各含词频 / 重排版
├── data/
│   ├── catalog.json               # 6 份词表的机器可读清单
│   ├── source-originals.json      # 按单词查原始出处
│   ├── core/                      # 真题核心词表 JSON
│   └── sql/                       # 全部 MySQL 导入文件
├── docs/
│   ├── data-dictionary.md         # 字段与版本说明
│   ├── sources.md                 # 数据与例句来源
│   └── maintenance.md             # 校验与更新
├── CONTRIBUTING.md
└── LICENSE                        # 数据许可
```

校验、智能重排及 Word / SQL 导出工具位于 [vocabulary-tools](https://github.com/exam-data/vocabulary-tools)。

## 许可与参与

数据按 [CC BY-NC-SA 4.0](LICENSE) 共享；例句原文另遵循各自来源的许可，见 [来源说明](docs/sources.md#许可)。欢迎通过 Issue 或 Pull Request 反馈问题，参与方式见 [CONTRIBUTING.md](CONTRIBUTING.md)。
