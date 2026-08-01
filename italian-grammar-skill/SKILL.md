---
name: italian-grammar-skill
description: Extract 5–8 evidence-based Italian grammar cards from Italian prose pasted by the user or contained in a local .docx, .md, or .txt file. Use for article-based grammar study, especially identifying verb tenses, verb constructions/collocations, and an estimated CEFR level without inventing facts beyond the source text.
---

# Italian Grammar Cards

Turn one Italian article into a short, source-grounded grammar study set. Prefer the user's language for explanations; use concise Chinese when the user writes Chinese.

## Chinese names for verb forms

When writing Chinese cards, use these fixed labels. Put the Italian form first and the Chinese label in parentheses, for example: `il passato prossimo（近过去时）`. Do not replace these labels with descriptive alternatives such as “复合过去时” or “现在条件式”.

| Forma italiana | Fixed Chinese name |
| --- | --- |
| `l'indicativo` | 直陈式 |
| `il presente` | 现在时 |
| `il passato prossimo` | 近过去时 |
| `il futuro semplice` | 简单将来时 |
| `il futuro anteriore` | 先将来时 |
| `l'imperfetto` | 未完成过去时 |
| `il trapassato prossimo` | 近愈过去时 |
| `il passato remoto` | 远过去时 |
| `il trapassato remoto` | 远愈过去时 |
| `l'imperativo` | 命令式 |
| `il condizionale presente` | 条件式现在时 |
| `il condizionale passato` | 条件式过去时（复合条件式） |
| `il congiuntivo presente` | 虚拟式现在时 |
| `il congiuntivo passato` | 虚拟式过去时 |
| `il congiuntivo imperfetto` | 虚拟式未完成过去时 |
| `il congiuntivo trapassato` | 虚拟式愈过去时 |

For a mood without a specified tense, use only its mood label. Do not call `l'imperativo` `l'indicativo`.

## 1. Read and prepare the source

- Accept pasted Italian text or a local `.docx`, `.md`, or `.txt` file. Read the whole supplied text before selecting points. For `.docx`, extract its readable body text; do not infer grammar from layout, headings, or comments.
- Keep the source sentence boundaries and number paragraphs internally (`P1`, `P2`, ...). Ignore navigation, copyright notices, word lists, or other non-article boilerplate when they are clearly separable.
- If the source is too short, fragmented, or not substantially Italian, say what prevents reliable analysis. Do not fill missing content with general Italian knowledge.

## 2. Estimate the text's CEFR level

Give one label: `estimated CEFR: A1`, `A2`, `B1`, `B2`, `C1`, or `mixed / insufficient evidence`.

Base it on the recurring structures in this text, not its topic or isolated difficult words. Weigh finite-verb systems, clause linking, pronouns, subordination, and register together. Use the lower defensible level when the evidence is thin. State 1–3 short source-based reasons, and distinguish an article-level estimate from a learner's level.

## 3. Identify verb forms before naming them

Parse the whole verb phrase: finite auxiliary or verb, participle/infinitive/gerund, mood, and surrounding marker. Never label a tense from the finite auxiliary alone.

| Source pattern | Name it as |
| --- | --- |
| `ho/hai/ha... + participio` or `sono/sei/è... + participio` | `il passato prossimo（近过去时）` |
| `avevo/avevi/aveva... + participio` or `ero/eri/era... + participio` | `il trapassato prossimo（近愈过去时）` |
| a standalone imperfect form, such as `avevo fame`, `pensavo`, or `era` | `l'imperfetto（未完成过去时）` |
| conditional form + infinitive, such as `potrei andare` | identify the conditional as `il condizionale presente（条件式现在时）`; treat the infinitive as part of the construction, not a second tense |

For example, `avevo cominciato` is `il trapassato prossimo（近愈过去时）`, because `avevo` is the imperfect auxiliary and `cominciato` is its past participle. Only call `avevo` `l'imperfetto（未完成过去时）` when it is the complete relevant verb form without a past participle.

## 4. Select only important, evidenced grammar

Create 5–8 cards only when the text supports that many distinct, useful points. If it supports fewer, return fewer and state: `本文可可靠提炼 X 个语法点；为避免凑数，未补足至 5 个。`

Prioritize in this order:

1. Recurring or structurally central verb tense/mood/aspect patterns (for example, `passato prossimo`, `imperfetto`, future, conditional, subjunctive).
2. Verb constructions and governed patterns actually present, such as modal + infinitive, `stare + gerundio`, pronominal verbs, reflexive/reciprocal forms, or verb + required preposition.
3. Recurrent high-value grammar that organizes meaning: pronouns, articles/prepositions, agreement, negation, comparison, or conjunction/subordinate-clause patterns.

Rank candidates by recurrence, relevance to the article's meaning, and learning value. Normally require two clear occurrences; a single occurrence can qualify only if it is a central, unambiguous structure and is explicitly described as one occurrence. Merge repeated instances of the same pattern into one card. Do not make separate cards for merely different conjugations of the same grammar point.

Choose exactly one `本文最重要语法点` whenever at least one card is produced. Select the candidate with the strongest combined recurrence, structural centrality, and learning value; use the priority order above to break ties. Make it card 1 and prefix its title with `【本文最重要】`. Do not merely call it important: explain briefly why it is the article's most important point.

Do not select:

- isolated vocabulary, spelling, punctuation, translations, or cultural facts;
- grammar absent from the source, even if it would be a natural comparison;
- claims based only on a superficial form. In particular, do not call every `si` verb reflexive: distinguish reflexive, reciprocal, impersonal/passive `si`, and fixed pronominal uses only when the sentence supports that reading;
- broad labels such as “Italian verb conjugation” when a more precise source-supported pattern is available.

## 5. Produce the cards

Start with `文章 CEFR（估计）` and its reasons. Then number the cards. Each card must cover exactly one grammar point and contain all four fields below:

```markdown
### 1. 【本文最重要】[precise grammar-point title]
- **语法点内容：** [form/pattern found in this article]
- **文章出处示例：** “[exact sentence or short clause from the source]” (P[n])
- **简要解释：** [what this form does in this example; explain only the selected point]
- **文中其它示例：** [another exact short quote with `(P[n])`, or “仅 1 处，因其为文章核心结构而保留”]
- **重要性：** [only on card 1: why this is the article's most important grammar point]
```

Quote every cited example and repeated-occurrence evidence exactly as written in the supplied article, retaining relevant punctuation. Keep each example short enough to show the structure; include the full sentence when surrounding context is needed. Do not silently correct the source. If it contains an apparent error, quote it faithfully and label the analysis uncertain rather than normalizing it.

Use the `重要性` field only on card 1; omit it from every other card. Use one card for one claim. A tense card should explain tense/aspect, not also teach object pronouns; a verb-preposition card should explain the governing pattern, not a second unrelated construction. Make the explanations concrete and article-specific, usually 1–3 sentences.

After all cards, create a separate `## 延伸例句` section. For every card, provide exactly two newly written Italian sentences that practise that card's one grammar point:

```markdown
### [card number]. [grammar-point title]
1. [new Italian sentence]
2. [new Italian sentence]
```

Use ordinary but varied daily-life scenes. Match the estimated CEFR level in vocabulary, sentence length, and clause complexity. These are new practice sentences, not quotations or evidence from the article: do not attach paragraph markers, imply they came from the source, or introduce grammar substantially above the article's level.

Finish with `未纳入的候选项` only when useful: list one or two excluded items and a brief evidence-based reason (for example, “仅出现一次，且不影响文章理解”). Never add a filler section merely to reach a target length.

## Quality check before responding

- Verify every card has a verbatim source example and paragraph marker.
- Verify every tense label comes from the complete verb phrase; specifically, do not label `imperfect auxiliary + participle` as `l'imperfetto`.
- Verify every grammatical claim is supported by that example and does not require an invented contrast.
- Verify cards are distinct, prioritized, and within 5–8 only when the evidence permits.
- Verify exactly one card is marked `【本文最重要】` and it gives an article-specific reason.
- Verify the separate `延伸例句` section has exactly two new, CEFR-matched sentences for every card.
- Verify the CEFR rationale describes the text, not the user.
