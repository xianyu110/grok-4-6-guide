# Grok 4.6 首发深度评测：智能跃升，但速度和推理成本没有同步变好

> - 发布日期：2026 年 8 月 12 日
> - 评测更新时间：2026 年 8 月 16 日
> - 评测方式：公开产品信息核验 + Artificial Analysis 独立基准对比
> - 国内体验入口：[https://trygrokai.asia/](https://trygrokai.asia/)

![Grok 4.6 首发评测封面](./assets/hero.webp)

## 先说结论

**Grok 4.6 是一次面向复杂任务的智能升级，不是一次单纯的速度升级。**

与 Grok 4.5 相比，它在 Artificial Analysis Intelligence Index v4.1.1 中由 **56 分提升到 61 分**，排名从 **#18 上升到 #6**。与此同时，500K 上下文和每百万 Token `$2` 输入 / `$6` 输出的标价没有变化。

代价也很清楚：独立评测中的输出速度由约 `65.9 tok/s` 降至 `63.9 tok/s`，完成 Intelligence Index 的输出量从 `60M` 增至 `72M`，平均单任务成本由 `$0.36` 增至 `$0.84`。

一句话概括：**更聪明、排名更靠前、价格表没涨，但思考更长，实际完成复杂任务的成本也更高。**

---

## 一、Grok 4.6 已经发布吗？

已经发布。

当前可核验的模型标识为 `x-ai/grok-4.6`，模型页面标注发布日期为 **2026 年 8 月 12 日**，支持文本和图片输入、文本输出、500K 上下文。Grok 官网模型选择器已经可用，OpenRouter 也已接入 SpaceXAI 官方提供商。

![OpenRouter 上的 Grok 4.6 模型页面](./assets/screenshots/grok-4-6-openrouter.jpg)

### 基础规格

| 项目 | Grok 4.6 |
| --- | --- |
| 模型 ID | `x-ai/grok-4.6` |
| 发布日期 | 2026-08-12 |
| 输入 | 文本、图片 |
| 输出 | 文本 |
| 上下文窗口 | 500K tokens |
| API 输入价格 | `$2 / 1M tokens` |
| API 输出价格 | `$6 / 1M tokens` |
| OpenRouter 实测吞吐 | 最高约 `63 tok/s`（P50） |
| OpenRouter 实测首包延迟 | 最快约 `0.95s`（P50） |

---

## 二、Grok 4.6 相比 Grok 4.5 进步了多少？

以下数据来自 Artificial Analysis 当前同一版本的评测页面，适合做直接对照。

| 指标 | Grok 4.5 High | Grok 4.6 High | 变化 |
| --- | ---: | ---: | ---: |
| Intelligence Index | 56 | 61 | **+5** |
| 同类模型排名 | #18 / 188 | #6 / 188 | **上升 12 位** |
| 输出速度 | 65.9 tok/s | 63.9 tok/s | **约 -3%** |
| 上下文窗口 | 500K | 500K | 不变 |
| 输入 / 输出价格 | `$2 / $6` | `$2 / $6` | 不变 |
| 评测输出 Token 总量 | 60M | 72M | **+20%** |
| Intelligence Index 单任务成本 | `$0.36` | `$0.84` | **约 2.3 倍** |

![Artificial Analysis 的 Grok 4.6 独立评测页面](./assets/screenshots/grok-4-6-artificial-analysis.jpg)

### 1. 综合智能进入第一梯队

Grok 4.6 的 61 分与 GPT-5.6 Sol Max 同分，略低于 Claude Opus 5 和 Claude Fable 5，高于 Kimi K3。Axios 也将其概括为与 GPT-5.6 Sol Max 基本持平，并紧随 Fable 5 Max。

这意味着 Grok 4.6 的定位已经不只是“便宜且快的 Grok”，而是正式进入最前沿模型竞争区间。

### 2. 复杂代码和 Agent 任务更值得期待

Artificial Analysis v4.1.1 不只测静态问答，还包含真实工作任务、终端操作、Agent 工具调用、科学推理、长上下文和知识可靠性等项目。总分提升 5 分，比单项榜单上的小幅波动更有参考价值。

对于以下工作，4.6 比 4.5 更值得优先测试：

- 大型代码仓库分析、跨文件重构和故障排查；
- 多步骤 Agent、工具调用和长链路任务；
- STEM、复杂推理与专业知识工作；
- 同时包含截图、图表和长文本的多模态输入。

### 3. 价格表不变，是它最有竞争力的地方

在 Intelligence Index 从 56 提升到 61 的同时，API 标价仍维持每百万 Token `$2` 输入、`$6` 输出。与同档顶级模型相比，Grok 4.6 的单位 Token 价格仍有明显吸引力。

但“价格没涨”不等于“完成任务的总成本没涨”。因为 4.6 在评测中输出更多 Token，实际完成一次复杂任务的平均成本高于 4.5。

---

## 三、这次升级有哪些代价？

### 1. 没有变得更快

Artificial Analysis 测得 4.6 约 `63.9 tok/s`，4.5 约 `65.9 tok/s`；OpenRouter 当前提供商监控约为 `54–63 tok/s`。体感上仍然属于可用的高速模型，但不能把它宣传成相对 4.5 的速度升级。

### 2. 推理更长、更“能说”

4.6 完成 Intelligence Index 使用了约 `72M` 输出 Token，4.5 为 `60M`，增长约 20%。这可能帮助复杂任务获得更完整的推理路径，但也会增加等待时间和输出费用。

### 3. 公开技术透明度仍有限

目前可以确认产品规格、价格和独立评测结果，但完整训练细节、架构变化、参数规模和系统卡披露仍不充分。网络上流传的“2 万亿参数”等信息不应在缺少正式模型卡时当作确定规格。

---

## 四、Grok Imagine Image 2.0 同日上线

这次更新不只有文本模型。`x-ai/grok-imagine-image-2.0` 也在 2026 年 8 月 12 日上线。

![Grok Imagine Image 2.0 模型页面](./assets/screenshots/grok-imagine-image-2-openrouter.jpg)

目前可确认的能力包括：

- 文本生成图片；
- 使用参考图片进行编辑；
- 提供 low 和 medium 质量模式；
- 价格从 `$0.04 / 张` 起；
- 模型页面标注 66K 上下文。

对于广告图、文章配图、产品视觉和参考图改稿，这是 Grok 生态中比单纯聊天更值得关注的一次补全。不过目前第三方反馈仍有分化，正式工作流建议先用固定提示词、小批量测试画面一致性、文字渲染和编辑保真度。

---

## 五、谁适合升级到 Grok 4.6？

### 推荐升级

- 经常处理复杂代码、Agent 或 STEM 任务；
- 需要顶级模型能力，但在意 `$2 / $6` 的 API 价格；
- 已经在使用 Grok 4.5，希望提高复杂任务成功率；
- 可以接受模型为得到更好答案而输出更多 Token。

### 可以继续用 Grok 4.5

- 主要做简单问答、摘要、翻译或短文案；
- 更重视低延迟和更短输出；
- 已有稳定的 4.5 提示词与成本预算，不希望立刻重新回归测试。

---

## 六、国内如何体验 Grok 4.6？

国内用户可以通过以下第三方入口查看当前可用模型：

**体验入口：[https://trygrokai.asia/](https://trygrokai.asia/)**

使用前建议核对平台实际展示的模型名称、套餐额度、自动续费和退款规则。不要向任何第三方 AI 平台输入密码、支付资料、身份证件、公司机密或其他敏感数据。

---

## 七、评测限制

这是一篇基于实时产品信息和独立基准数据的首发评测，不是假装完成了不存在的盲测：

- Grok 官网在自动化访问时触发 Cloudflare 安全验证，因此没有伪造官网对话截图；
- 模型规格、价格和发布日期通过 OpenRouter 的 SpaceXAI 提供商页面核验；
- 4.5 与 4.6 的性能对比使用 Artificial Analysis 同版本公开数据；
- 不把第三方传闻中的参数规模或未公开训练细节写成官方事实。

---

## FAQ

### Grok 4.6 真的发布了吗？

是。当前可核验模型 ID 为 `x-ai/grok-4.6`，发布日期为 2026 年 8 月 12 日，Grok 官网已经可以选择使用。

### Grok 4.6 比 Grok 4.5 快吗？

没有。Artificial Analysis 当前测得 4.6 输出速度约 `63.9 tok/s`，略低于 4.5 的 `65.9 tok/s`。主要提升来自综合智能和复杂任务表现。

### API 涨价了吗？

标价没有变化，仍为输入 `$2 / 1M tokens`、输出 `$6 / 1M tokens`。但 4.6 在独立评测中使用更多输出 Token，完成任务的实际总成本可能更高。

### Grok Imagine Image 2.0 能做什么？

它支持文生图和参考图编辑，提供 low / medium 质量模式，价格从 `$0.04 / 张` 起。

---

## 数据来源

- Grok 4.6 模型页：[https://openrouter.ai/x-ai/grok-4.6](https://openrouter.ai/x-ai/grok-4.6)
- Grok 4.6 独立评测：[https://artificialanalysis.ai/models/grok-4-6](https://artificialanalysis.ai/models/grok-4-6)
- Grok 4.5 对照评测：[https://artificialanalysis.ai/models/grok-4-5](https://artificialanalysis.ai/models/grok-4-5)
- Axios 2026-08-13 报道：[https://www.axios.com/newsletters/axios-am-bd5f21b3-41b2-48fc-829c-4be50402e91d](https://www.axios.com/newsletters/axios-am-bd5f21b3-41b2-48fc-829c-4be50402e91d)
- Grok Imagine Image 2.0：[https://openrouter.ai/x-ai/grok-imagine-image-2.0](https://openrouter.ai/x-ai/grok-imagine-image-2.0)

---

本项目为独立评测，与 xAI、SpaceXAI、OpenRouter 或 Artificial Analysis 无隶属及官方合作关系。模型规格、价格和榜单可能随时间变化，请以对应页面实时数据为准。
