# 一句话 → 视频脚本

**仅凭用户一句话，零追问，扩展成一份完整、确定性高、可直接用于文生视频的文字脚本。**

优先适配 Muse，同时可迁移到 Sora、Veo、Seedance、可灵、Runway 等文生视频模型。

[English](./README.md)

## 为什么需要它

一句话几乎没有交代任何视觉决策——景别、运镜、光线、时序、声音、风格全部缺失，只能由视频模型随机补全，所以同一句话每次出片差异巨大、难以控制。

本 Skill 把这种随机性收敛掉。它把扩展当成**规则推理**而非自由创作：模型只负责“听懂”那句话，缺失的维度全部由固定规则表与模板补全，同一句话多次运行结果高度一致。

## 核心能力

- **一句话进、完整脚本出**：不反问、不让用户做选择或补充
- **确定性**：固定缺省规则、封闭受控词表、生成温度趋近于 0
- **信息完整**：主体场景、镜头运镜、时间分镜、声音、画质风格、一致性、负向限制
- **即用即贴**：一份连贯脚本，可直接粘贴到 Muse
- **可复现可回溯**：每个取值要么来自你的原话，要么来自带编号的默认规则

## 工作流程

1. **意图解析**：抽取原话中的主体、动作、场景、风格，暂不臆造
2. **缺省补全**：所有空字段按“条件 → 固定默认值”规则表补齐
3. **分镜编排**：选择一镜到底或多镜头骨架，用受控词表填充时间节拍
4. **编译输出**：按固定七段结构组装，并强制附加负向清单

完整流程见 [`SKILL.md`](./SKILL.md)。

## 目录结构

```
.
├── SKILL.md                         # 核心 Skill：确定性扩展工作流
├── references/
│   ├── default-rules.md             # 固定“条件→默认值”查找表
│   ├── controlled-vocabulary.md     # 封闭枚举，杜绝措辞漂移
│   ├── storyboard-templates.md      # 一镜到底 / 多镜头时序骨架
│   ├── output-schema.md             # 固定七段输出结构
│   └── negative-prompts.md          # 强制负向清单
├── examples/                        # 动物 / 产品 / 风景完整示例
├── evals/                           # 完整性与确定性自动评测
└── .github/workflows/evals.yml
```

## 安装

作为 Agent Skill，克隆后把目录放到你的 Agent 加载技能的位置，并引用 `SKILL.md`：

```bash
git clone https://github.com/han-goo/one-line-to-video-script.git
```

也可以在任意 LLM 客户端直接打开 `SKILL.md` 与 `references/`，把一句话作为用户消息输入。

## 效果演示

输入：

```
一只橘猫在窗台上晒太阳
```

输出：一份完整的五秒写实脚本，含明确时间节拍、运镜、光线、声音与限制，详见 [`examples/cat.md`](./examples/cat.md)。

## 自动评测

```bash
export OPENAI_API_KEY="your-key"
export OPENAI_BASE_URL="https://api.openai.com/v1"   # 任意兼容端点
python evals/run_evals.py
```

每个用例都用真实 `SKILL.md` 生成，再由评审模型按固定 10 项清单打分，低于阈值即失败，详见 [`evals/README.md`](./evals/README.md)。

## 适配其他模型

扩展引擎与具体模型解耦。切换目标模型时，只需在 `controlled-vocabulary.md` 映射其偏好用词、在 `default-rules.md` 调整单镜头时长，七段结构与负向清单保持不变。

## 参与贡献

欢迎提 Issue 和 Pull Request。新增评测用例请加入 `evals/cases.json`，并确保评测通过。

## 开源协议

[MIT](./LICENSE)
