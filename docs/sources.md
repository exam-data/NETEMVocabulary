# 词表与例句来源

## 基础词表与词频

主词和其他拼写取自 2025 年英语（一）考试大纲附录 1 的[词汇表转录稿](https://github.com/DzmingLi/kaoyan-english1-official-resources/blob/a12e4f4b11c44908747804244c0b10a70df597f7/%E8%AF%8D%E6%B1%87%E8%A1%A8.org)。原表 5533 条。`resume` 和 `resume / résumé` 合并为一条，词表共收 5532 词。

- **词频**合计考研英语、四级、六级、专四和专八真题中的出现次数。同一单词的不同词形合并统计。原词库约含 200 套试卷。
- **真题次数**只统计 2005—2023 年考研真题词表中的出现次数。

## 其他拼写

148 个单词另有拼写或并列形式，共 154 种。只收考纲同一条中列出的形式，保留原有顺序、大小写和重音符号。

- `colo(u)r` 拆为 `color` 和 `colour`，`analyse / -yze` 拆为 `analyse` 和 `analyze`。
- `cheque` 条下列出 `check`。考纲另列的 `check` 条下没有其他拼写。
- 考纲也并列简称和相关词，如 `television / TV`、`actor / actress`。使用时需看语境。

## 例句

下表按选用顺序排列。词数按主词统计，同一句话可用于多个词条。

| 来源 | 词数 | 资料 |
| --- | ---: | --- |
| 考研英语 | 4196 | 1998—2025 年统考英语、英语一和英语二，[structured-kaoyan-english](https://github.com/LIziak112/structured-kaoyan-english) |
| 四六级 | 699 | [CET46-Resources](https://github.com/0609x/CET46-Resources)、[english-exem-md](https://github.com/wamich/english-exem-md) |
| 专四专八 | 220 | 恒星英语、新东方在线、[English-past-papers](https://github.com/Aron0525/English-past-papers)（`3d9a092`） |
| 新闻 | 279 | BBC、路透社、Brown、中国日报 |
| 其他公开语料 | 137 | Tatoeba、Brown、古登堡计划、官方英文文本和有道双语例句 |
| 未注明 | 1 | 留空 |

### 真题

优先选题干和正确选项，其次选文章和听力原文。例句可为短语，允许词形变化及英美异拼。原文仅调整标点和排版。

完形填空按正确答案还原原句。题干或选词填空原文填入正确答案后，出处标“补全”。保留的空位用 `______` 表示。

不收干扰项、解析和作文范文。专四、专八另排除回忆版、改错文本和年份存疑的试卷。

### 新闻与其他公开语料

每条摘录最多 36 词，省略处用“…”标出。

| 来源 | 类别 | 词数 | 文本范围与定位 |
| --- | --- | ---: | --- |
| [BBC / UCD](http://mlg.ucd.ie/datasets/bbc.html) | 新闻 | 129 | 2004—2005 年新闻，按主题和文档编号查找 |
| [Reuters-21578 / NLTK](https://www.nltk.org/nltk_data/) | 新闻 | 67 | 1987 年报道，按 training 或 test 和编号查找 |
| [Brown / NLTK](https://www.nltk.org/nltk_data/) | 新闻 81，语料 18 | 99 | 1961 年多体裁样本，类别和文档编号 |
| 中国日报 | 新闻 | 2 | [海洋技术报道](https://www.chinadaily.com.cn/a/202212/21/WS63a23f55a31057c47eba559c.html)、[经济评论](https://www.chinadaily.com.cn/a/202206/10/WS62a29d89a310fd2b29e61d94.html) |
| [Tatoeba](https://tatoeba.org/en/downloads) | 语料 | 109 | 英文 CC0 子集，句子 ID |
| [Gutenberg / NLTK](https://www.nltk.org/nltk_data/) | 语料 | 6 | 公版文学，作品文件名 |
| 有道双语例句 | 语料 | 1 | 词条 `radioactive` |
| 官方英文文本 | 语料 | 3 | [《中国共产党章程》（2017）](https://www.idcpc.org.cn/english2023/tjzl/cpcjj/PartyConstitution/)、[《中国新型政党制度》白皮书（2021）](https://english.www.gov.cn/archive/whitepaper/202106/25/content_WS60d68273c6d0df57f98dbea5.html) |

## 来源字段格式

`例句来源` 只列查找原文所需的信息。要核对完整篇名、原题选项或语料编号，可用单词查询[原始出处](../data/source-originals.json)。

| 示例 | 查找位置 |
| --- | --- |
| `2018 英语一 · 阅读一` | 第一篇阅读正文 |
| `2013 英语二 · 阅读四 · 37题 C项` | 第四篇阅读第 37 题的 C 选项 |
| `2025 英语一 · 阅读一 · 21题（补全）` | 第 21 题题干，已填入正确答案 |
| `2022 英语二 · 完形填空 · 8题` | 第 8 空所在的句子 |
| `2019.12 四级 · 卷二 · Section B` | 2019 年 12 月第二套试卷的 B 节 |
| `2001 专四 · 阅读 H · 84题` | 阅读 H 第 84 题题干 |
| `BBC · 科技 · 288` | BBC 语料库的 `tech/288` |
| `Tatoeba · 12268400` | Tatoeba 句子编号 12268400 |

## 中文翻译

例句译文由机器翻译，供参考。

## 英式音标

音标取自[有道词书](https://github.com/kajweb/dict/tree/3992bcb94c800a2fd38a9fd6ff95b2353e755363)，缺失或不完整时查[有道词典](https://dict.youdao.com/)。仅收录英式读音。`according to`、`ought to`、`owing to` 按组成词转写。

保留可选音和强弱读。具体读音视语境而定。

## 难度与排序参考

[参考词表](https://github.com/exam-data/vocabulary-tools/tree/master/tools/rerank/refdata)包括 CEFR、NAWL、NGSL 和 C1/C2。智能排序综合词频、难度、学术词汇和高级词汇标记，对高频基础词降权。

## 许可

例句原文遵循各自来源的许可。BBC 数据集供研究与非商业使用，Reuters-21578 按其研究分发说明使用，Brown 语料库经权利人许可分发，Tatoeba 使用 CC0 子集，古登堡计划文本属公有领域。词典内容的权利归原权利人。本仓库的整体许可不替代第三方原文的权利。新闻及 Brown 每份文档的摘录与标题合计不超过 90 词。
