# 单句文生视频脚本引擎

*One-Line → Video Script*

**Turn a single sentence into a complete, deterministic, model-ready text-to-video script — with zero follow-up questions.**

> [!NOTE]
> **文生视频 1.0（稳定基线）** — 本仓库只解决“一句话 → 确定性脚本”，不含人物一致性与多段拼接能力。需要角色锁定、长片分段与接缝处理，请使用升级版 **[文生视频 2.0](https://github.com/han-goo/wensheng-shipin-2.0)**。
>
> **v1.0 (stable baseline)** — rule-based one-sentence expansion only. For character locking, long-form segmentation and stitching, use **[v2.0](https://github.com/han-goo/wensheng-shipin-2.0)**.

Optimized for [Muse](https://muse.com), and adaptable to Sora, Veo, Seedance, Kling, Runway and other video generators.

[中文文档](./README.zh-CN.md)

## Why

A one-sentence prompt leaves almost every visual decision unspecified — shot size, camera movement, lighting, timing, sound, style. The video model then fills those gaps at random, so the same sentence produces wildly different results and is hard to control.

This skill collapses that randomness. It treats expansion as **rule-based reasoning**, not creative writing: the model only *understands* the sentence, while every missing dimension is filled from fixed lookup tables and templates. The same sentence produces essentially the same script every run.

## What it does

- **One sentence in, one full script out** — never asks the user to pick options or clarify
- **Deterministic** — fixed default rules, a closed controlled vocabulary, and near-zero temperature
- **Complete** — subject/scene, camera & movement, timed storyboard beats, sound, look, consistency and a negative-prompt list
- **Ready to paste** — one coherent script you can feed directly into Muse
- **Reproducible** — every value traces to either your sentence or a numbered default rule

## How it works

1. **Intent parsing** — extract the stated subject, action, scene and style; nothing is invented yet
2. **Default rule resolution** — fill every empty field from a fixed condition → default table
3. **Storyboard assembly** — pick a one-take or multi-shot skeleton and fill timed beats from the controlled vocabulary
4. **Compile** — assemble the fixed seven-section structure and attach the mandatory negative list

See [`SKILL.md`](./SKILL.md) for the full workflow.

## Project structure

```
.
├── SKILL.md                         # core skill: deterministic expansion workflow
├── references/
│   ├── default-rules.md             # fixed condition → default lookup table
│   ├── controlled-vocabulary.md     # closed enumerations (no wording drift)
│   ├── storyboard-templates.md      # one-take / multi-shot timed skeletons
│   ├── output-schema.md             # fixed seven-section output structure
│   └── negative-prompts.md          # mandatory negative list
├── examples/                        # worked animal / product / landscape expansions
├── evals/                           # automated completeness & determinism checks
└── .github/workflows/evals.yml
```

## Install

As an agent skill, clone and place the directory where your agent loads skills, then reference `SKILL.md`:

```bash
git clone https://github.com/han-goo/danju-wensheng-shipin-jiaoben.git
```

You can also open `SKILL.md` and its `references/` directly in any LLM client and paste a sentence as the user message.

## Usage

Input:

```
一只橘猫在窗台上晒太阳
```

Output: a complete five-second cinematic script with explicit timed beats, camera movement, lighting, sound and restrictions — see [`examples/cat.md`](./examples/cat.md).

## Evals

```bash
python -m pip install -r evals/requirements.txt
python -m unittest discover -s evals/tests -p 'test_*.py' -v
export OPENAI_API_KEY="your-key"
export OPENAI_BASE_URL="https://api.openai.com/v1"   # any compatible endpoint
python evals/run_evals.py
```

Each case is generated from the real `SKILL.md` and scored by a judge model against a fixed checklist; a case below the threshold fails. Details in [`evals/README.md`](./evals/README.md).

## Adapting to other models

The expansion engine is model-agnostic. To target a different generator, map its preferred terms in `controlled-vocabulary.md` and adjust the single-clip duration in `default-rules.md`; the seven-section output and negative list stay unchanged.

## Contributing

Issues and pull requests are welcome. Add eval cases to `evals/cases.json` and make sure the evals pass.

## License

[MIT](./LICENSE)
