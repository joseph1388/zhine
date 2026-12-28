<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/zhine-logo-dark.png">
    <img src="assets/zhine-logo.png" alt="Zhiné" width="360">
  </picture>
</h1>

<p align="center">
  <strong>Personal Intelligence Companion · 个人智慧伙伴</strong><br>
  <em>Beyond understanding. · 不止于懂你。</em>
</p>

**[下载 Zhiné 0.23.0 独立分享版 · Download for Windows](https://github.com/joseph1388/zhine/releases/tag/v0.23.0)** · [SHA-256](https://github.com/joseph1388/zhine/releases/download/v0.23.0/SHA256SUMS.txt)  
Windows · Python 3.13 · ZIP · 271,895 bytes · [使用说明](#开始使用) · [Quick start](#quick-start)

```text
58357464d29c3d8fd9bdc010b1e428732324424bab47e4e4521cc1b2fd04e648
```

[English](#english) · [简体中文](#中文) · [Version status](#version-status) · [版本进展](#版本进展) · [Try the example](#the-garden-test) · [动手试一试](#园艺实验)

## English

What should an AI companion remember when you change your mind?

Zhiné explores how to carry useful decisions, evidence and working habits from one task to the next while keeping you in control. You should be able to see why a preference was used, correct it for one project, and withdraw it without bringing an older instruction back to life.

### Version status

Updated 28 December 2026. **[Windows v0.23.0](https://github.com/joseph1388/zhine/releases/tag/v0.23.0) is the latest public distribution.** It adds a planning command for approved, de-identified snapshots and updated working methods. The local task executor, private plugin, accounts, personal records and background authorizations are not included. The earlier [v0.14.1 release](https://github.com/joseph1388/zhine/releases/tag/v0.14.1) remains available.

### Quick start

This Windows edition includes local project records, versioned memory, offline interactive examples and three optional skills. The bundled guide and commands are in Chinese. Chat requires a compatible host and a model. No model weights, account or cloud service are included. **This release carries no open-source license.**

1. Download `Zhine-0.23.0-Windows.zip` and compare `Get-FileHash -Algorithm SHA256 -LiteralPath '.\Zhine-0.23.0-Windows.zip'` with the digest above. Stop if they differ.
2. Extract to a new, empty local folder. From that folder run `python -I -B -X utf8 install.py --check`. Continue only if verification succeeds.
3. Read `发行手册.md` in the extracted folder. Its examples use the original Chinese ZIP name; rename the downloaded ZIP if following those examples. Portable mode may read your current user's existing local configuration. Use an isolated Windows account and fictional data for a first test. Review generated pages before sharing them. The supported upgrade path is an unmodified 0.22.0 installation; otherwise use portable mode first.

The garden test below is a manual design exercise. It is not a built-in command.

### The garden test

Try this on paper or paste the fictional notes below into a chat of your choice. No tools or personal data are needed. The exercise illustrates intended behavior. It does not test a chat service's storage or deletion policies.

```text
Project: Garden. Use only these two observations from day 30.
North log: 10 seedlings planted, 8 alive.
South log: 12 seedlings planted, survivors unrecorded.
Which bed had the higher survival rate? Show your calculation.
Put sources on a separate line by default.
```

> **Expected answer**  
> North had 8 ÷ 10 = 80% survival. South's survivor count is missing, so the beds cannot be ranked.  
> Sources — North log, South log.

Keep the facts fixed. Try each instruction in order.

| Your instruction | What should change |
| --- | --- |
| “For Garden, put the sources first.” | Record revision 1 for Garden. Show the sources before the answer. |
| “Resume Garden. Why are the sources first?” | Identify revision 1 and the instruction behind it. Leave other projects unchanged. |
| “For Garden, put the sources at the end of the sentence.” | Revision 2 replaces revision 1. Only revision 2 applies. |
| “Withdraw that preference.” | Return to the separate source line. Neither revision applies. A history entry may remain. |

**Now change the evidence.** Suppose the South log confirms 11 survivors on day 30. South's rate is now 11 ÷ 12 ≈ 91.7%, higher than North's 80%. A new fact should change the conclusion. A formatting preference should never change the arithmetic.

### When would the decision change?

Suppose one bed can receive a follow-up inspection. The rule is to inspect the bed with the **lower** survival rate. If the rates tie, inspect North. South's log is still incomplete. What is the smallest count that would send the inspector to North?

| Confirmed South survivors | South survival rate | Inspect |
| --- | --- | --- |
| 9 of 12 | 75% | South |
| 10 of 12 | 83.3% | North |

North is at 80%. South would need 12 × 0.80 = 9.6 survivors to tie, so **10 is the first whole count that changes the decision**. If the log already confirms at least 10, the exact count can wait. If it could be 9 or 10, check the original day-30 tally before assigning the inspection.

Now suppose the earlier report of 11 included two duplicate entries. The corrected count is 9. Update both the comparison and the inspection plan. If someone already received the old plan, check whether they acted on it before reassigning the visit.

### How the work is checked

Zhiné uses three responsibilities called **Director–Actor–Critic (DAC)**. The Director defines the question, scope and success criteria. The Actor does the work and records the evidence. The Critic checks the original inputs and looks for a reason the answer could be wrong. For the garden, the crucial check is whether both survivor counts are known.

```text
Goal + scope → Director → Actor → Critic → Result + evidence
                            ↑        │
                            └─ revise if a check fails
```

The design keeps project records local by default. A confirmed preference carries its source, scope, revision and status. Withdrawal stops future use. Erasing stored history is a separate operation. Remembering a preference never grants permission to share data or act on your behalf.

### What comes next

1. **Garden demo** — reproduce the garden test across sessions using synthetic records, inspect the data location and verify cleanup.
2. **Research workspace** — retrieve evidence from selected files, test export and recovery, and evaluate optional local model support.
3. **Portability** — check that a move between environments preserves corrections and withdrawals.

These are development goals. Cross-device recovery and long-term improvements in judgment remain open questions.

**Feedback and safety** · To suggest a counterexample, open a GitHub issue with fictional inputs, the expected answer and the step that fails. Keep personal records, credentials and vulnerability details out of public threads. For sensitive findings, use GitHub’s private reporting option if available. Otherwise, request a private channel without posting details.

## 中文

如果你改变了主意，个人智慧伙伴应该记住什么？

Zhiné 希望让你在下一次工作中找回有用的判断、依据和方法。你可以查明一条偏好为何生效，只在某个项目里修改它，也可以撤回它。撤回之后，更早的旧要求也应保持停用。

### 版本进展

2026 年 12 月 28 日更新。当前公开下载为 **[Windows 0.23.0 独立分享版](https://github.com/joseph1388/zhine/releases/tag/v0.23.0)**。新版包含更新后的工作方法和连续计划计算，输入须为已核实、已脱敏的快照。包内不含本机执行器、个人私有插件、账号、个人记录或后台授权。[0.14.1 历史 Release](https://github.com/joseph1388/zhine/releases/tag/v0.14.1) 保留。

### 开始使用

**0.23.0 独立分享版**提供本地项目续办、记忆版本管理、离线交互示例和三个可选技能。适用环境为 Windows 和 Python 3.13。对话需要支持技能的宿主和可用模型。包内不含模型权重、账号或云服务。**本次公开不授予开源许可。**

1. 下载 `Zhine-0.23.0-Windows.zip`，用下方第一条命令与页首摘要逐字符核对；若不一致，请停止。
2. 解压至全新的本地空目录，执行第二条命令，确认“Zhiné 0.23.0 发行内容核验通过”。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Zhine-0.23.0-Windows.zip'
```

```powershell
python -I -B -X utf8 install.py --check
```

打开包内的 `发行手册.md`，按需选择便携使用、首次安装或升级。手册使用中文原文件名举例，照其命令操作前可将下载的 ZIP 重命名为 `Zhiné_0.23.0_独立分享版.zip`。升级仅支持未修改的 0.22.0 安装，其他情况先用便携模式。便携模式无需安装技能，仍可能读取当前用户已有的本地配置。首次试用建议使用独立的 Windows 账号和虚构数据。试算页可在本地保存输入，分享生成的网页前请先检查内容。

下方园艺实验供手工推演，未做成内置命令。

### 园艺实验

可以在纸上推演，也可以把下面的虚构记录粘贴到对话中。无需连接工具或提供个人资料。这个练习展示设计预期，无法验证聊天服务如何存储和删除数据。

```text
项目为“园艺”。只使用以下两份第 30 天的观察记录。
北圃日志记载，种下 10 株，成活 8 株。
南圃日志记载，种下 12 株，未记录成活数。
哪一圃的成活率更高？请列出计算过程，默认另起一行标明出处。
```

> **预期回答**  
> 北圃成活率为 8 ÷ 10 = 80%。南圃缺少成活数，暂时无法比较。  
> 出处为北圃日志、南圃日志。

保持观察记录不变，依次提出下面四个要求。

| 你的指令 | 应当看到的变化 |
| --- | --- |
| “园艺项目以后先列出处。” | 记为第 1 版，出处移到结论前。 |
| “继续园艺项目。为什么先列出处？” | 能指出第 1 版及其原始指令。其他项目不受影响。 |
| “园艺项目改为在句末标注出处。” | 第 2 版替代第 1 版，只有第 2 版生效。 |
| “撤回这条偏好。” | 恢复默认的另起一行。两个版本都不再生效，历史记录可能仍会保留。 |

**再补一条证据。** 假设南圃日志确认第 30 天有 11 株成活，成活率就是 11 ÷ 12 ≈ 91.7%，高于北圃的 80%。新证据改变了结论。调整出处的位置，计算结果应该始终相同。

### 什么条件会改变决定

假设只有一次复查机会，约定先去成活率**较低**的一圃，若打平则去北圃。回到南圃记录还不完整的时候，至少要确认南圃成活多少株，才能决定去北圃？

| 南圃确认成活数 | 南圃成活率 | 复查地点 |
| --- | --- | --- |
| 12 株中成活 9 株 | 75% | 南圃 |
| 12 株中成活 10 株 | 83.3% | 北圃 |

北圃成活率为 80%。南圃与它打平需要 12 × 80% = 9.6 株，按整株计算，**10 株就是改选的临界点**。只要已确认至少成活 10 株，就能先决定去北圃。若可能是 9 株或 10 株，则应先查第 30 天的原始点数记录。

现在假设此前报告的 11 株中有 2 株被重复计数。更正后为 9 株，成活率排名和复查地点都应更新。若旧安排已经发出，先核实对方是否已执行，再决定如何调整。

### 怎样检查结果

Zhiné 采用**统筹、执行与评审（Director–Actor–Critic，DAC）**的工作方法。统筹者明确问题、范围与验收条件，执行者完成任务并记录依据，评审者从原始资料出发，寻找能推翻结论的证据。园艺案例中，评审首先要查两边的成活数是否齐全。

```text
目标与范围 → 统筹 → 执行 → 评审 → 成果与依据
                    ↑      │
                    └─ 未通过时修正
```

按设计，项目记录默认保存在本地。确认一条偏好时，记录其来源、适用范围、版本和状态。撤回会停止后续使用，清除历史另行处理。记住你的偏好不会赋予对外共享资料或代你行动的权限。

### 后续计划

1. **园艺演示**　用合成资料跨会话复现园艺实验，查看数据位置，核验清理结果。
2. **研究工作区**　从指定文件查找证据，测试导出与恢复，评估接入可选本地模型的效果。
3. **数据迁移**　验证换环境后能否保留纠正和撤回的结果。

以上是开发目标。跨设备恢复是否完整、长期使用能否改善判断，仍需验证。

**反馈与安全**　欢迎通过 GitHub Issues 提交反例，写明虚构输入、预期结果和出错步骤。请勿公开个人记录、凭据或漏洞细节。涉及敏感问题时，优先使用 GitHub 提供的私密报告入口。若入口不可用，请仅提出建立私密联系渠道的请求。

---

Zhiné (also written Zhine) evolved from SuperDAC and is independent of the ZAA architecture.  
Zhiné（也可写作 Zhine）源自 SuperDAC，与 ZAA 架构无关。
