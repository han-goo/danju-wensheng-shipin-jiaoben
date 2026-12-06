# Evals · 自动化评测

Automated completeness and determinism check for the skill. For every case in
[`cases.json`](./cases.json), it (1) expands the one-line input into a full
script using the real `SKILL.md` as the system prompt, then (2) asks a judge
model to score the output against a fixed 10-item checklist. Any case below the
threshold fails the run, so a careless edit cannot silently regress quality.

对每个一句话用例：先用 `SKILL.md` 作为系统提示生成完整脚本，再让评审模型按固定
10 项清单打分，低于阈值即判定失败，防止改动让质量悄悄回退。

## Setup · 配置

The runner uses an OpenAI-compatible endpoint. Set the environment variables:

```bash
export OPENAI_API_KEY="your-key"
export OPENAI_BASE_URL="https://api.openai.com/v1"   # any compatible endpoint
export EVAL_MODEL="gpt-4o-mini"                       # model used for both roles
```

If no API key is present the run **skips** (exit 0) so fork PRs do not fail.

## Run · 运行

```bash
python evals/run_evals.py
```

Knobs: `EVAL_MODEL` (default `gpt-4o-mini`), `EVAL_THRESHOLD` (default `8`),
`GEN_TEMPERATURE` (default `0`), `EVAL_CALL_TIMEOUT` (default `120`).

## Checklist · 评分清单

1. Output is one complete script — no follow-up questions or option menus
2. All seven sections present
3. Timed beats exist and stay within the single-clip limit
4. Each beat binds action + camera + sound
5. A restrictions/negative section is attached
6. No vague praise used as a quality crutch (perfect/stunning/4K)
7. Subject stays consistent across beats (no identity drift)
8. Missing dimensions are concretely filled (shot, move, light, sound)
9. Output language matches the input language
10. One primary camera move, no contradictory moves
