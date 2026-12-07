# Qwen4 Flash 证据追踪日志

> 每条消息标注证据等级与原始来源。只有 🟢 可以写入结论。
> 最后更新：2026-12-07

---

## 证据等级定义

| 等级 | 定义 | 允许的用途 |
|:---:|---|---|
| 🟢 一手已核实 | 官方公告、官方代码、官方模型列表、可直接访问的 PR / release | 可写入结论 |
| 🟡 社区线索 | 有代码或第三方测试记录，但非官方确认 | 仅作线索，必须标注来源 |
| 🔴 传闻 / 冲突 | 聚合站口径互相矛盾，或无法回溯一手 | 不写入结论，仅作避坑 |
| ⚫ 仍为空白 | 官方从未公布 | 不做数字外推 |

---

## ✅ 一手已核实（可直接引用）

| 日期 | 事件 | 来源 | 核实要点 |
|---|---|---|---|
| 2026-08-26 | Qwen3.8-Flash-Next 开源权重，官方定位「Qwen4 所用模型结构的先导预览」 | [Qwen 官方博客](https://qwen.ai/blog?id=qwen3.8-flash-next) | 125B 主模型 + 51B N-gram Embedding，每 token 激活 6B；原生 262,144 token，YaRN 扩展至 1,000,000 |
| 2026-08-26 | 架构四项改动：GDN + QSA、4 路 Gated Residual、N-gram Embedding（可卸载到主机内存异步预取）、Muon 优化器 | [Qwen 官方博客](https://qwen.ai/blog?id=qwen3.8-flash-next) | 官方技术报告在 GitHub 仓库；QSA 在 1M 上下文 Prefill / Decode kernel 最高加速 7.6× / 4.9× |
| 2026-09-22 | 云栖大会公布 Qwen4 四档：Max / Plus / Flash / 27B，Qwen4 已在训练 | 官方 Keynote | 未给任何一档的参数、上下文、价格或日期；仅有「很快」 |
| 2026-10-28 | Qwen Code 合并 PR #15762，为 `qwen4` 前缀 model ID 设置 1,000,000 token 上下文回退 | [DataLearner 条目](https://www.datalearner.com/ai-models/pretrained-models/qwen4-flash) | 这是**客户端适配**，PR 作者注明百万口径来自评审者、未对真实 Qwen4 端点验证；不是 Flash 的官方上下文规格 |
| 2026-11-11 | Qwen4-Max 预览版上线 Token Plan | 官方 | Flash 档未列入 |
| 2026-11-16 | Qwen4-Max 正式发布：2.4T 总参 / 71B 激活 / 328B n-gram / 1M 上下文 / QSA，仅 API | 官方发布 | 官方明确称中小尺寸模型将陆续开源；未点名 Flash 档 |
| 2026-12-03/04 | Qwen4-35B-A3B 开源权重：Apache-2.0，35B 主参 + 约 20.5B n-gram + 2B MTP，256 专家，原生 1M 上下文 | [腾讯新闻](https://news.qq.com/rain/a/20261204A0CG0F00) · [报道](https://www.openai-hub.com/news/3184) | HF / ModelScope 同步上线；transformers、vLLM、SGLang、llama.cpp、MLX 首日支持；**这是 35B 档，不是 Flash 档** |
| 2026-12-04 | Hugging Face 官博《Welcome Qwen 4: Cutting-edge intelligence on-device》 | [HF Blog](https://huggingface.co/blog/qwen4) | 主打端侧，未提 Flash / 参数 / license / 日期 |
| 2026-12-07 | 阿里云百炼「文字生成与视觉理解」模型列表：`qwen4-max`、`qwen4-35b-a3b`、`qwen3.8-flash` 在列，无 `qwen4-flash` | [官方模型列表](https://www.alibabacloud.com/help/tc/model-studio/vision-model) | Batch 支持表同样只有 `qwen4-max` / `qwen4-35b-a3b` / `qwen3.8-flash`；说明 Flash API **尚未开放** |

### 重要口径修正

- **n-gram 规模不能跨型号外推**：Flash-Next 是 51B，35B-A3B 官方口径约 20B，Qwen4-Max 为 328B。同代不同档差异极大，不能拿 Flash-Next 的 51B 去算 Qwen4 Flash 的显存账。
- **「架构预览」不等于「同一型号换名」**：官方只说 Flash-Next 使用了 Qwen4 的结构，未承诺 Flash 档的参数量、量化档位或 license 与预览版一致。
- **Early 不是 GA**：第三方榜单中的 `Qwen4-Flash-Early` 是测试环境标识，不是正式 model ID。

---

## ⚠️ 社区线索（有记录，非官方）

| 内容 | 线索来源 | 可信度 | 边界 |
|---|---|:---:|---|
| `qwen4` 家族上下文按 1M 适配 | Qwen Code PR #15762 | 中 | 客户端 fallback，作者明确未验证真实端点 |
| Flash 档走 GDN + QSA / 4 路 GR | Flash-Next 官方定位 + Max / 35B-A3B 已用同族架构 | 中 | 架构方向可信，具体层数、专家数未知 |
| Flash 支持文本 / 图像 / 视频 | Qwen4-Max 与 35B-A3B 均原生多模态 | 中 | Qwen4-Flash 未官宣，不能当成已确认规格 |
| GameFeel Bench `Qwen4-Flash-Early` 49.9 分 | [DataLearner](https://www.datalearner.com/ai-models/pretrained-models/qwen4-flash) | 低 | 第三方早期 API 测试，评分部分由知情者人工完成 |
| 高吞吐 / 低延迟档定位 | 09-22 云栖大会四档命名 | 中 | 定位来自官方，性能数字没有 |

---

## 🔴 / ⚫ 冲突、传闻与空白

| 内容 | 状态 | 处理 |
|---|---|---|
| Runware 页面标注 `Qwen4-Flash` Released 16 Nov 2026 | 同页仍写 Coming soon，无价格与额度；与百炼官方模型列表冲突 | 不引用，仅作避坑案例 |
| Qwen4-Flash 总参数 / 激活参数 | ⚫ 官方空白 | 不猜数字 |
| Qwen4-Flash 原生上下文 / 最大输出 | ⚫ 官方空白（1M 只是客户端 fallback 线索） | 不沿用上一代 128K 输出口径 |
| Qwen4-Flash license | ⚫ 官方空白（Flash-Next 是 Qwen Community 1.0，35B-A3B 是 Apache-2.0） | 发布前逐型号核对 |
| Qwen4-Flash 是否开源权重 / 何时 GA | ⚫ 官方空白 | 只监控官方源 |

---

## 🔭 发布后的核对清单

1. 百炼模型列表出现 `qwen4-flash` model ID → API 可用。
2. HF / ModelScope 出现 `Qwen/Qwen4-Flash*` 官方仓库且权重文件非空 → 权重可用。
3. transformers release / PR 出现对应模型类 → 代码支持到位。
4. 官方博客给出参数、上下文、license、价格 → 回填 `qwen4-spec-expectations.md` 对照表。
5. 本机跑分：沿用旧版档案的热态测量方法，**冷态数字不采信**。
