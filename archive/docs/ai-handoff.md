# AI 交接文档（接手本仓库必读）

> 面向下一次接手这个仓库的 AI。目标：读这一份就能正确、安全地继续维护，不破坏既有约定。
> 最后更新：2026-12-09 · 配套人类版：[项目总结](./project-summary.md)

---

## 0. 30 秒速览

- **仓库**：`lifeidle/qwen4-flash-next-forecast`，默认分支 `main`。
- **是什么**：Qwen4 Flash / Flash-Next **发布线索追踪页**，处于**观察期**；权重/API 上线后切换为实测。旧仓库是 5090 上实测 Qwen3.8-Flash-Next 的数据站，旧数据已归档保留。
- **当前结论**：Qwen4 Flash 已官宣但未开放——无 model ID、权重、参数、价格、日期。家族已落地 Max（仅 API）与 35B-A3B（开源权重），**后者不是 Flash 档**。
- **最该读的三个文件**：根目录 `README.md`（主页）、`archive/docs/qwen4-evidence-log.md`（证据日志）、`archive/docs/qwen4-spec-expectations.md`（规格推导）。
- **动机与偏好**：见 `.workbuddy/memory/MEMORY.md`（本地项目记忆），接手前必读。

---

## 1. 硬性约定（违反即需返工）

1. **根目录只显示 3 项**：`README.md`、`README_EN.md`、`archive/`。`assets/`、`docs/`、`results/`、`tools/`、`index.html`、`LICENSE` 等全部在 `archive/` 内。新增资产/文档一律进 `archive/`，不要在根目录加文件。
2. **全图水印**：每张 SVG 右下角必须有 `github.com/lifeidle/qwen4-flash-next-forecast`；浅色图浅底深字、深色图深底浅字。新增图表照此办理。
3. **双主题图表**：README 中每张图放两行，分别用 `#gh-light-mode-only` 和 `#gh-dark-mode-only` 片段切换：
   ```markdown
   ![图 · 浅色](./archive/assets/qwen4-xxx.svg#gh-light-mode-only)
   ![图 · 深色](./archive/assets/qwen4-xxx-dark.svg#gh-dark-mode-only)
   ```
4. **消息倒序**：最新在最上，逐条标证据等级与来源链接。
5. **证据分级**：🟢 一手（可写结论）、🟡 线索（标注来源）、🔴 传闻/冲突（仅避坑）、⚫ 空白（不写数字）。**只有 🟢 能进结论**。
6. **不做数字外推**：未发布型号的参数/显存/价格/日期一律留白，不沿用上一代数字。
7. **中英同步**：改中文主页记得同步 `README_EN.md`。
8. **不泄露 Token**：Token 只在环境变量中使用，绝不写进仓库文件、日志或提交信息。

---

## 2. 关键文件地图

| 路径 | 作用 |
|---|---|
| `README.md` / `README_EN.md` | 中英主页，全部对外内容在这里 |
| `archive/docs/qwen4-evidence-log.md` | 逐条消息 + 来源 + 证据等级；发布后核对清单在此 |
| `archive/docs/qwen4-spec-expectations.md` | 规格推导链与「发布后填写」对照表 |
| `archive/docs/project-summary.md` | 人类视角的项目总结（本文档配套） |
| `archive/docs/ai-handoff.md` | 本文件，AI 交接 |
| `archive/docs/qwen3.8-flash-next-benchmark-archive.md` / `.en.md` | 旧版 5090 实测全文，原样保留 |
| `archive/docs/history-legacy.md` | 2026-09→11 完整迭代史 |
| `archive/assets/` | 38 张 SVG，含 7 组浅/深双版本 |
| `archive/results/README.md` | 原始实测数据索引 |
| `archive/tools/` | 实测脚本 |
| `.workbuddy/memory/MEMORY.md` | 本地项目记忆：定位、偏好、约定、操作方式 |

---

## 3. 内容更新规范

### 新增一条线索
- 在 `README.md` 消息表**顶部**插入，倒序；填「时间 / 消息 / 等级 / 来源」。
- 判断等级：官方公告/模型列表/PR = 🟢；第三方测试/代码线索 = 🟡；聚合站口径矛盾 = 🔴；官方没说 = ⚫。
- 🟢 信息同步进 `qwen4-evidence-log.md` 的「一手已核实」表。
- `README_EN.md` 做对应更新。

### 已知的三条口径修正（不要踩）
1. **n-gram 规模不能跨型号外推**：Flash-Next 51B、35B-A3B 约 20B、Max 328B，不能拿 Flash-Next 的 51B 算 Flash 的显存账。
2. **「架构预览」≠「同一型号换名」**：官方只说 Flash-Next 用了 Qwen4 结构，未承诺 Flash 档参数/量化/license 一致。
3. **Early 不是 GA**：`Qwen4-Flash-Early` 是第三方榜单标识，不是正式 model ID。
4. **Runware 陷阱**：该站把 `Qwen4-Flash` 标为 Released 16 Nov 2026，但同页写 Coming soon、无价格与额度，与百炼官方列表冲突——不采信。

### Flash 正式发布时（切换实测）
按 `qwen4-evidence-log.md` 末尾的核对清单逐项确认：百炼 model ID、HF/ModelScope 官方仓库与非空权重、transformers 支持、官方参数/上下文/license/价格。然后：
- 回填 `qwen4-spec-expectations.md` 对照表（社区预期 vs 官方实际 vs 命中）；
- 重算显存账本、更新基准对照为实测；
- 沿用旧版**热态**测量方法（5 轮取中位），冷态数字只回答「能不能跑通」。

---

## 4. 如何发布到 GitHub（重要）

**本地 git clone 曾因 schannel TLS 错误失败**，不要依赖本地 git 推送。使用用户提供的 Token 走 GitHub REST / Git Data API，以单次提交发布。

- Token 环境变量文件：`C:\Users\chenhua\.config\gh_api_env\lifeidle.env`（变量名 `GH_TOKEN`）。**只在 shell 中 source，绝不落盘到仓库**。
- 发布方式：读取现有 tree → 准备新的 blob/tree → 创建单个 commit → 更新 `main` 引用。所有改动合并成一个提交。
- 用脚本批量处理时注意：**API 的 raw 端点有时返回 JSON 字符串而非 bytes**，解析要同时兼容 `{"content": ...}` 字典和纯字符串两种情况，否则会写出损坏文件。
- 发布后校验：文件树条目数、根目录仅 3 项、全图水印、README 相对链接可解析、图片直链可访问。

---

## 5. 已知的环境限制

- `git clone` / 本地 git 推送：schannel TLS 失败，改用 API。
- PowerShell `Add-Type` 编译 .NET：被安全策略拦截，不能用它调回收站 API；清理临时文件直接用 `Remove-Item -Recurse -Force`。
- SVG 预览：可用无头 Edge `--headless=new --screenshot` 渲染检查文字溢出/重叠。

---

## 6. 维护检查清单（每次改动后）

- [ ] 根目录仍只有 `README.md`、`README_EN.md`、`archive/`
- [ ] 所有 SVG 含仓库地址水印、XML 合法
- [ ] README 中英相对链接无失效
- [ ] 消息倒序、证据等级齐全、来源可点
- [ ] 未发布型号没有数字外推
- [ ] 中英内容同步
- [ ] Token 未出现在任何文件/日志/提交中
