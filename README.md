# ai-daily-wechat · Fail-Safe Daily AI Briefing Pipeline

<p>
  <img src="https://img.shields.io/badge/RUNTIME-PYTHON_3.12_STDLIB-0E7490?style=flat-square&labelColor=0B1324" alt="Python 3.12 Stdlib" />
  <img src="https://img.shields.io/badge/CI%2FCD-GITHUB_ACTIONS-0369A1?style=flat-square&labelColor=0B1324" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/RELIABILITY-GRACEFUL_DEGRADATION-047857?style=flat-square&labelColor=0B1324" alt="Graceful Degradation" />
</p>

> **English Executive Overview** — A **zero-dependency** Python 3.12 + GitHub Actions daily AI executive briefing pipeline (`AIHOT Daily Feed → Optional Qwen Synthesis → ServerChan Turbo → WeChat`).
> - **Strict Source Grounding**: Enforces Beijing-date validation, exact verbatim provenance for extracted English expressions, and never pads missing slots with stale news.
> - **Graceful Degradation & Fail-Safe Defaults**: Automatically falls back to clean raw excerpts on LLM timeout, quota exhaustion, truncation, or schema validation failure. `git push` runs offline unit tests only and never triggers live model/webhook calls by default.

---

## 中文说明

# ☀️ 每日简报 · 微信私密阅读

AIHOT 当天日报 → 可选 Qwen 标题解读 → Server酱 Turbo → 已绑定微信渠道。

计划北京时间 **08:15** 运行。GitHub 可能延迟或漏跑，不保证准点。Python 3.12 标准库，无额外 Python 依赖。

## 手机速读内容

- 最多 **5 条**，当前仅使用 AIHOT 当天日报；内容不足就少发，不拿旧闻或无关材料补足。尚未接入经过验证的综合商业新闻源，不声称覆盖全部商业资讯。
- 每条短标题、90 字以内摘要、65 字以内“为什么重要（推断）”与“可以试试（建议）”。
- 最多 **4 个英语表达**，必须逐字出现在本期来源标题中，并附中文释义和出处；不够就少给，不凑数。无依据、重复或格式不合格的英语条目单独剔除，不再连带丢弃已通过校验的新闻解读。没有合格英语表达时明确提示。
- 每条保留原文 URL；AIHOT 条目另保留 AIHOT 归属链接。
- 模型关闭、额度耗尽、超时、响应截断或格式检查失败时，降级为短摘录，不生成解读或英语表达。

AIHOT 按北京时间当天报告日期校验。来源顺序是编辑来源顺序，不是模型重要性排名。没有抓取全文，模型解读仅基于标题，不发送来源摘要，无法替代阅读原文或事实核查。

## 安全默认值

**上传代码不会调用模型或推送。** `push` 只运行离线测试。模型默认关闭，仅存在密钥也不会启用。

已配置 `SERVERCHAN_SENDKEY` 时，后续定时任务会继续推送。没有该 Secret 的定时/发送任务会跳过抓取和发送。

## 1. 配置自己的微信渠道

在 [Server酱 Turbo](https://sct.ftqq.com/) 绑定自己的渠道并确认额度。在本仓库 **Settings → Secrets and variables → Actions → Secrets** 保存：

- `SERVERCHAN_SENDKEY`：Turbo 的 `SCT...` SendKey。

只支持 `SCT...`，不支持 `sctp...` 或旧版 `SCK...`。不要将任何完整密钥发到聊天、Issue、日志、代码或截图中。

## 2. 可选：开启 Qwen

本项目固定使用北京地域端点：

- 模型：`qwen3.7-flash`
- 接口：`https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`

先在阿里云百炼控制台确认北京地域、模型可用性和账户计费状态。本项目按正常 API 用量使用，不依赖免费额度，也不要求“仅免费额度”开关。

AIHOT 允许个人私密分析，但第三方模型处理的许可边界尚未完全确认。本版本将传输最小化为公开标题，不传摘要或全文；最小化不等于自动获得许可。请先确认你有权将这些标题交给百炼，并愿意按账户费率调用，再设置：

**Secrets：**
- `apikey`：你的北京地域 API Key（沿用本仓库已确认的 Secret 名称）。工作流把它映射到程序的 `DASHSCOPE_API_KEY` 环境变量。

**Variables：**
- `QWEN_ENABLED`：`true`，表示明确开启模型调用。

密钥仅通过官方安全界面配置，不发到聊天或代码里。没有启用变量，或者缺少密钥，不调用模型。代码不会充值、购买套餐或切换模型；已有账户的正常 API 调用可能产生费用。

每个运行最多一次模型请求，最多 5 条输入，每条仅标题最多 180 字符，输出最多 2200 tokens；不自动重试。此限制不是跨运行日/月额度，重复手动运行仍会产生用量。模型启用后，手动 `send=false` **也会调用模型并可能计费**，只是不向微信推送。关闭模型可把 `QWEN_ENABLED` 改为 `false`。

费用示例：若当前标准价格为输入 ¥0.20/百万 tokens、输出 ¥0.80/百万 tokens，每次假设 5000 输入 + 2200 输出 tokens，每天一次、30 天约 **¥0.083**。这是模型费用示例，不是保证或账单上限，不含 GitHub/推送服务等费用；实际 tokens、价格和账户计费规则以服务商账单为准。需要硬预算时请自行在官方控制台检查是否提供相应限制，代码不宣称已经设置预算。

参考：[模型价格](https://help.aliyun.com/zh/model-studio/model-pricing)。额度不足、账户欠费、限流或调用失败时，降级为来源摘录，不自动切换模型。

## 3. 检查与发送

打开 **Actions → Daily private briefing → Run workflow**：

1. 首次保持 `send=false`：获取来源，按是否启用调用模型，不推送、不公开正文。
2. 确认自己的接收渠道后，选择 `send=true`：真实发送。
3. 检查微信和 Server酱记录。日志中的“已接受”不等于微信已送达。

发送超时可能已被服务端处理，因此没有 POST 重试。重复运行可能重复推送，先检查记录。来源缺失或模型已启用却降级，会保留可用内容并显示提示，同时任务标为失败，便于排查。模型按默认关闭不单独导致失败。

## 本地预览与离线测试

```sh
python -m unittest discover -s tests -v
python briefing.py
# 明确启用，且环境变量已安全配置后才使用：
python briefing.py --qwen
```

默认预览写入 `preview.md`，只在自己电脑上查看，不要提交或公开。`--send` 才真实推送。离线测试不调用新闻、模型或推送服务，使用虚构示例。

## 隐私与可信边界

仓库公开，但正文只写入 runner 临时文件并在结束时清理，不写 README、提交、Actions 日志、Step Summary 或 artifacts。日志仅固定错误和条目数量，不打印异常对象、密钥或模型输出。不要开启 shell trace 或调试全文日志。

正文与输入可能由 GitHub Actions、阿里云百炼（启用时）、Server酱和接收渠道处理，并非端到端加密。只向模型提供公开新闻标题，不要添加敏感个人信息。

来源被视作不可信数据：与系统指令分离，不提供工具、不按模型输出访问 URL。模型输出必须通过 JSON 字段、长度、来源 ID、精确证据片段与英语原文检查；链接只能由来源解析器插入。**这些检查不能证明每个生成句子事实正确，也不能完全消除提示注入。** 因此推断和建议始终标注，并保留可核对原文。模型不可用时返回摘录，不编写“备用事实”。

固定模型/推送 HTTPS 主机，拒绝携带密钥的重定向；读取响应和解压大小受限；不执行来源内容。GitHub 权限仅 `contents: read`，检出不保存凭据。Actions 当前按官方大版本标签引用，未固定不可变提交 SHA。

## 维护

- 暂停：Actions → 工作流菜单 → Disable workflow。
- 时间：`.github/workflows/daily.yml` 中 `15 0 * * *` 是北京时间 08:15。
- GitHub 公开仓库长期无活动可能自动停用定时任务，需定期检查。
- 凭据泄露：先在对应服务撤销/替换，再更新 GitHub Secret；删除文件不能清除历史泄露。
- 发现报道错误时以原文和后续更正为准，不把模型推断作为投资或经营决策依据。

文件：`briefing.py`（获取与推送），`enrichment.py`（模型与渲染），`tests/`（离线测试），`.github/workflows/daily.yml`（调度）。

保留来源不等于获得任意转载权。本项目仅个人私密阅读，不应未经许可公开、商业或批量再分发。公开来源可访问不代表内容可任意复制或交给第三方处理；部署前应核对各来源的当前使用许可，不能确认时停用相应来源。

来源：[AIHOT API](https://aihot.news/agent?tab=api) · [使用规则](https://aihot.news/terms) · [Server酱](https://sct.ftqq.com/)

离线测试使用 unittest 的缓冲模式，成功的模拟用例不会把模拟错误状态混入真实运行日志。真实诊断只记录固定状态码，不包含正文或凭据。
