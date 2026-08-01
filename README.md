# italian-grammar-skill

把意大利语文章转换为有原文依据的语法知识卡片，重点提炼动词时态、动词搭配和文章对应的 CEFR 难度。

## 解决什么问题

阅读意大利语短文时，学习者常常只能逐词理解，难以判断哪些语法结构最值得学习。本技能从用户提供的一篇文章中筛选真正重要、可由原文直接证明的语法点，并把它们整理为可复习的卡片。

它不会把词汇、文化信息或原文没有出现的语法当作知识点；当文章证据不足时，也不会为了凑满数量而编造卡片。

## 主要功能

- 读取用户粘贴的意大利语文章，或本地 `.docx`、`.md`、`.txt` 文件。
- 估计文章的 CEFR 等级（A1、A2、B1、B2、C1 或证据不足），不把文章等级误作学习者等级。
- 提炼 5–8 个高价值语法点；若证据不足则如实输出更少的卡片。
- 优先识别动词时态、语气、动词 + 介词、情态动词 + 不定式、代词和高频句法结构。
- 先完整分析动词短语再命名时态。例如 `avevo cominciato` 识别为直陈式近愈过去时，而不是只因 `avevo` 就识别为未完成过去时。
- 在第 1 张卡片标出唯一的 `【本文最重要】` 语法点，并说明其重要性。
- 每张卡片都提供原文出处、段落标记和“文中其它示例”；所有引用均来自输入文章。
- 在全部卡片后，为每个语法点提供两句新的生活化练习例句，难度匹配文章 CEFR。
- 使用固定的中文术语，如 `passato prossimo（近过去时）`、`trapassato prossimo（近愈过去时）`、`condizionale presente（条件式现在时）`。

## 安装方法

本项目不依赖额外脚本或第三方包。将技能目录复制到 Codex 的技能目录即可。

在项目根目录执行：

```powershell
$skillHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
$skillsDir = Join-Path $skillHome "skills"
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
Copy-Item -Recurse -Force .\italian-grammar-skill $skillsDir
```

完成后重新打开 Codex 或开始一个新任务，让技能列表重新加载。目录中应保留以下文件：

```text
italian-grammar-skill/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 使用方法

直接粘贴意大利语文章，或提供本地文件路径，并明确调用技能。例如：

```text
Use $italian-grammar-skill to analyse this Italian text and explain the cards in Chinese:
[在这里粘贴意大利语文章]
```

分析本地 Word、Markdown 或文本文件时：

```text
Use $italian-grammar-skill to analyse <path-to-reading.docx> in Chinese.
```

技能会先读取全文、估计文章 CEFR，再输出有证据的语法卡片和延伸例句。原文太短、不是完整意大利语文本或缺少足够结构时，技能会说明限制，而不是补造内容。

## 输入输出示例

### 输入

```text
Domani partirò per Firenze. Andrò al museo con mia sorella.
La sera ceneremo vicino alla stazione e poi torneremo in albergo.
```

### 输出（节选）

```markdown
文章 CEFR（估计）：A2。
理由：文本以旅行计划为主题，反复使用简单将来时和基础地点结构。

### 1. 【本文最重要】il futuro semplice（直陈式简单将来时）
- **语法点内容：** partirò, andrò, ceneremo, torneremo
- **文章出处示例：** “Domani partirò per Firenze.” (P1)
- **简要解释：** 简单将来时用于说明之后将发生的出行计划。
- **文中其它示例：** “La sera ceneremo vicino alla stazione e poi torneremo in albergo.” (P2)
- **重要性：** 文章中的主要信息都是未来旅行安排。

## 延伸例句

### 1. il futuro semplice（直陈式简单将来时）
1. Sabato visiteremo i nonni.
2. Dopo il corso prenderò l'autobus.
```

这是短文本的节选示例，因此只展示一个有充分证据的卡片。若文章只可靠支持一个语法点，技能会只输出一张卡片并说明原因；不会添加原文未出现的结构。

## 许可证

本项目采用 [MIT License](LICENSE)。
