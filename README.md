# 文生视频 1.0 · 一句话写分镜

输入一句话，得到一份可以交给视频生成模型的脚本。它会补齐镜头、时间节拍、声音和光线，保留你写明的动作与场景，无需来回确认细节。

例如，输入“一只橘猫在窗台上晒太阳”，脚本会把 5 秒分成三个节拍。

| 时间 | 画面 | 镜头与声音 |
|---|---|---|
| 0–2 秒 | 橘猫在窗台上闭眼休息，腹部随呼吸起伏 | 中近景平视，缓慢推近，窗外有微风和鸟鸣 |
| 2–4 秒 | 猫耳轻动，尾巴尖摆动一下 | 延续推近，呼噜声渐入 |
| 4–5 秒 | 橘猫睁眼片刻，又闭上眼睛 | 面部特写处停稳，保留呼噜声 |

[查看完整脚本和取值依据](./examples/cat.md) · [机械手表](./examples/product.md) · [雪山湖泊](./examples/landscape.md) · [雨夜街道](./examples/city-rain.md) · [海边奔跑](./examples/girl-beach.md)

## 怎么用

这是供 AI 助手加载的脚本编写技能。生成视频需要另行使用 Muse、Sora、Veo、Seedance 或可灵等工具。

```bash
git clone https://github.com/han-goo/danju-wensheng-shipin-jiaoben.git one-line-to-video-script
```

1. 把下载的整个目录放入助手的技能目录，保留 [SKILL.md](./SKILL.md) 与 [references](./references/) 的相对位置。
2. 在助手中启用该技能，输入一句话。也可将技能说明和五份参考规则一起提供给支持长文本的模型。
3. 把生成的七段脚本复制到视频生成工具。检查时长、画幅和运镜是否符合需要，再开始生成。

## 规则和版本

[默认规则](./references/default-rules.md)只补充原句中缺少的信息。先按主体选择[分镜模板](./references/storyboard-templates.md)，再用[受控词表](./references/controlled-vocabulary.md)填写镜头与动作，按[固定结构](./references/output-schema.md)输出，并附上[限制清单](./references/negative-prompts.md)。固定规则有助于减少重复生成时的差异，最终结果仍取决于模型。

1.0 适合单段脚本。需要在多段视频中保持同一角色、安排动作接续和检查拼接效果时，请使用[文生视频 2.0](https://github.com/han-goo/wensheng-shipin-2.0)。

## 开发与评测

在仓库根目录运行离线测试，无需密钥。

```bash
python -B -m unittest discover -s evals -v
```

在线评测会调用模型，按 10 项标准打分，并比较两次生成的文本相似度。运行前请阅读[评测说明与费用提示](./evals/README.md)。欢迎通过[评测用例](./evals/cases.json)补充场景。

本项目采用 [MIT 许可证](./LICENSE)。
