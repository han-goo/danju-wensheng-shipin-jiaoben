---
name: one-line-to-video-script
description: >-
  Expand a single user sentence into a complete, deterministic, model-ready
  text-to-video script (optimized for Muse, adaptable to Sora/Veo/Seedance/Kling).
  Zero follow-up questions: one sentence in, one full script out.
  仅凭用户一句话，零追问扩展成信息完整、确定性高、可直接用于文生视频的文字脚本。
version: 1.0.0
license: MIT
platforms: [linux, macos, windows]
tags: [text-to-video, prompt-expansion, deterministic, storyboard, muse, pre-production]
---

# One-Line → Video Script · 单句确定性视频脚本引擎

## Purpose

Turn one short sentence into a **complete, self-contained, repeatable**
text-to-video script. The script is detailed enough to paste directly into
Muse (or another video generator) without any further editing.

把用户的一句话，扩展成一份完整、自洽、可复现的文生视频脚本，定稿即可直接粘贴
到 Muse 等模型使用，无需二次编辑。

## Hard Constraints · 硬约束

1. **Zero follow-up questions.** Never ask the user to pick options, fill
   fields, or clarify. The single sentence is the only input.
2. **One full script out.** Always return the complete script, never a partial
   draft or a list of questions.
3. **Deterministic & reproducible.** The same sentence must produce essentially
   the same script every run. Fill every missing dimension from fixed rules —
   never from free-form invention.
4. **Faithful to the sentence.** Preserve the user's stated subject, action, and
   intent exactly. Rules may only *add* unspecified dimensions; they must never
   contradict or overwrite what the user said.

## Core Principle · 核心原则

Treat expansion as **rule-based reasoning**, not creative writing. The language
model is used only to *understand* the sentence; every missing dimension is
supplied by lookup tables and templates, not generated at random.

把"创作"变成"规则推理"：模型只负责听懂那句话，缺失的维度全部由规则表与模板
确定性补全，而非临场发挥。

## Deterministic Pipeline · 确定性扩展管线（按序执行）

### Phase 1 · Intent Parsing · 意图解析（只抽取，不发散）

Extract whatever the sentence explicitly states into a structured brief:

- `subject` — the main entity (person / animal / product / landscape / abstract)
- `subject_class` — one of: `person`, `animal`, `product`, `landscape`, `abstract`
- `action` — the stated motion or event (may be empty)
- `scene` — stated location or setting (may be empty)
- `time` — stated time of day / era (may be empty)
- `style_hint` — any explicit style keyword (may be empty)
- `aspect_hint` — stated aspect ratio / platform (may be empty)

Empty fields are left empty here; they are filled in Phase 2, never guessed now.

### Phase 2 · Default Rule Resolution · 缺省规则补全

For every empty field, look up its fixed default in
[`references/default-rules.md`](./references/default-rules.md), keyed by
`subject_class` and any stated conditions. Defaults are conditional and fixed —
the same condition always resolves to the same value.

典型规则（完整表见 default-rules.md）：

- No shot size → person/animal: medium shot; product: close-up; landscape: wide
- No camera move → very slow push-in (the safest, lowest-failure motion)
- Indoor daytime, no light specified → soft warm side light
- Outdoor, no light specified → golden-hour natural light
- No duration → 5 seconds; no sound → realistic ambience, no music
- No style → realistic cinematic look

### Phase 3 · Storyboard Assembly · 分镜编排

Select a storyboard skeleton from
[`references/storyboard-templates.md`](./references/storyboard-templates.md)
based on `subject_class` and action complexity:

- Single continuous action → **one-take template**, sliced by time.
- Multiple distinct actions or a narrative arc → **multi-shot template**.

Fill every slice using only terms from the controlled vocabulary in
[`references/controlled-vocabulary.md`](./references/controlled-vocabulary.md).
Each time slice binds exactly: **action + camera + (VFX if needed) + sound**.

### Phase 4 · Compile · 编译输出

Assemble the final script strictly following the fixed structure in
[`references/output-schema.md`](./references/output-schema.md). Append the fixed
negative-prompt list from
[`references/negative-prompts.md`](./references/negative-prompts.md) on every
run. Return one coherent, ready-to-paste script.

## Subject-Class Routing · 主体类型路由

| subject_class | default opening shot | preferred template |
|---|---|---|
| person | medium shot, eye-level | one-take or multi-shot by action |
| animal | medium-close shot, eye-level with subject | one-take |
| product | close-up / macro | one-take showcase |
| landscape | wide / extreme wide | one-take, slow move |
| abstract | symbolic wide or macro | one-take |

## Output Contract · 输出契约

- Exactly one complete script, in the user's language (Chinese sentence → Chinese
  script; English sentence → English script).
- All seven sections present: subject/scene, camera & movement, timed beats,
  sound, look & quality, consistency, restrictions.
- Every value either traces to the user's sentence or to a named default rule.
- The generic negative list is always attached.

## Operating Rules · 操作纪律

1. Run the underlying generation at **temperature near 0** (≤ 0.2) so output is
   reproducible; do not introduce random synonyms for the same concept.
2. Reuse subject descriptions **verbatim** across all beats — rewording is the
   primary cause of identity/face drift.
3. Keep time slices within the model's single-clip limit (default 5 s; never
   write a 15–30 s axis the model will compress).
4. Prefer concrete anchors over vague praise: name a real lens/light setup
   instead of writing "cinematic / stunning / 4K" as a quality crutch.
5. Translate abstract emotions into filmable visual causes (a model cannot render
   "lonely"; it can render a single figure sitting alone in an empty room).
6. The negative list is mandatory. Never claim a result the
   sentence and rules did not establish.

## Reference Index · 文件索引

- [`references/default-rules.md`](./references/default-rules.md) — fixed default lookup table
- [`references/controlled-vocabulary.md`](./references/controlled-vocabulary.md) — closed enumerations
- [`references/storyboard-templates.md`](./references/storyboard-templates.md) — timed skeletons
- [`references/output-schema.md`](./references/output-schema.md) — fixed output structure
- [`references/negative-prompts.md`](./references/negative-prompts.md) — fixed negative list
- [`examples/`](./examples/) — worked expansions for animal, product, landscape
- [`evals/`](./evals/) — automated completeness & determinism checks
