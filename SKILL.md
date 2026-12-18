---
name: mr-workflow
description: "Create or update Merge Requests / Pull Requests with concise, diagram-backed descriptions and non-blocking fresh automated code reviews across GitHub, GitLab, and Codebase. Use when opening an MR/PR, pushing new commits to an existing MR/PR, rewriting MR/PR descriptions with change diagrams, or running post-push independent code reviews. Do not apply to local-only commits or pure coding work without MR/PR operations."
---

# MR Workflow

适用于 GitHub、GitLab、Codebase 等平台的 MR / PR 创建、更新、变更图示撰写与自动独立 Code Review 工作流。

## 1. 安全边界与分支连续性

- **禁止自动合并**：任何项目、任何情况下都不得自动合并 MR / PR（即使指令包含“提交并创建/更新 MR”或“合到某分支”）。默认只允许提交、推送、创建或更新 MR、查看 CI / Review 状态以及更新描述。合并必须由用户在当前对话中明确、单独确认，且不得跳过或绕过任何 CI、人工 Review、未解决线程、权限或保护分支门禁；遇到 `checks_pending`、`checks_failed`、`review_not_passed`、`thread_unresolved` 等状态时，必须报告阻塞原因并停止合并动作。
- **权限边界**：自动 Review 与描述更新不授权自动 approve、发布行级评论、额外创建 MR 评论 thread 或合并 MR；Review 结论只回写 MR 描述。
- **分支连续性**：同一会话内，未经用户明确允许，不得突然创建、切换或改用其他分支；应持续使用用户已确认的分支及既有 MR / PR 的源分支。若当前工作区分支与既有 MR 源分支不一致，或确有必要换分支，须先说明当前分支、目标分支、切换原因及影响，获确认后再操作（只读检查不受此限制）。
- **Detached HEAD 例外**：当用户已要求创建 MR、当前处于 detached HEAD 且尚无可继续使用的 source branch 时，可直接从当前 HEAD 创建并切换到新的 `codex/<slug>` 分支（用户指定前缀时按用户前缀），保留现有工作区修改、使用用户已确认的 target branch，并在结果中报告实际分支名。该例外仅用于把当前工作发布为 MR，不授权改用无关分支或改写已有分支历史。
- **目标分支确定**：MR 已存在时，以远端 MR metadata 中的 target/base branch 与固定 base commit 为准；创建 MR 前，以用户已确认的 target branch 为准。若仍无法唯一确定目标分支，必须先向用户确认，不得按当前分支名猜测。

## 2. MR / PR 描述与变更图示

### 结构与边界

- 标题与描述保持简明，聚焦关键改动、原因、验证方式、必要的 submodule / target branch 信息，以及自动 Review 记录。
- **逐项组织**：按关键改动一个变更接一个变更地写；**不得先按“新 feature / 行为变更 / tests / 文档”等类型分类分组**。变更类型只决定该项采用哪种说明格式。
- **按用户可观察变化划分边界**：不按 commit、文件或实现步骤拆分。同一行为变化横跨多个模块也只作为一项并配一张图；彼此独立的变化分别作为不同关键改动说明。
- **混合 MR 规则**：同一 MR 同时包含多种变更时，仍保持逐项结构，对每一项分别套用下述格式；tests、文档和仓库配置不因与代码同处一个 MR 而单独生成图片。

### 各类型变更的说明格式

- **新 feature**：用图片说明新增功能本身，展示一个最小使用场景及其结果；不需要虚构“修改前”流程。
- **行为变更（已有 feature 行为调整、bug fix）**：用同一个最小输入清楚展示修改前与修改后的可观察结果，明确什么发生了变化、什么保持不变；不要求并排布局。
- **纯 tests 变更**：不使用图片；用文字说明测试所在层次（例如单元、集成、E2E、回归）、覆盖的功能与关键断言。
- **纯文档或仓库配置变更**：不使用图片；用文字说明修改内容与影响范围。

### 图示表达与附件托管

- **最小真实样例**：图示必须使用最简单、最可读且能代表真实行为的例子，只保留理解变化所需的输入、关键处理和结果；不画完整架构图，不用代码路径代替行为说明。图旁仍需有简短文字结论，不能要求读者只靠看图猜测含义。
- **自由版式**：图示没有固定格式。根据该项变化自由选择最易读的表达（例如原位标注、状态变化、时间线、数据变换、可达性示意、对照或自由插图），不要求使用流程图，也不得为了外观统一把不同问题机械套进同一种两栏模板。
- **SVG 优先与降级导出**：优先直接绘制无脚本、无外链的静态 SVG，不要求使用 draw.io 或保留 `.drawio` 源文件。若平台附件无法以内联图片方式展示 SVG，从同一 SVG 导出 PNG 后上传（检查文字与标签无截断或乱码）；这只改变展示格式，不改变图示内容。
- **作为平台附件托管**：图片优先作为 Codebase / GitLab / GitHub 的 MR / PR 附件上传，并在描述中使用平台已验证可内联展示的 Markdown 图片语法引用；不为仅服务 MR 描述的图示增加 Git 仓库文件。

## 3. 创建或更新 MR 时的自动独立 Review

### 触发与生命周期

- 自动 Review 与 MR 生命周期绑定，不要求每形成一个本地 commit 就单独 Review。
- 创建 MR 或向已有 MR 推送新的 source commit 后，无需等待用户再次提醒，必须针对已推送的精确 `source SHA` 自动启动一次独立 code review。
- 自动 Review 不是额外的合并门禁；现有 CI、人工 Review、未解决线程及其他平台保护规则仍需独立满足。

### 非阻塞推进与先行初验

- **不要死等 reviewer**：启动 reviewer 后，立即并行处理不依赖审查结果的工作（绘制图示、上传附件、起草或更新 MR 描述、检查 CI 状态等）。
- **先行通知用户**：若其他工作已完成而 reviewer 仍在运行，可主动把 MR 链接、改动摘要和验证情况同步给用户，方便用户先行简单验收。
- **显式标注未完成状态**：在 MR 描述和给用户的同步消息中，都必须**明确说明该精确 `source SHA` 尚未完成自动 Review（状态标为 `IN_PROGRESS`）**；不得留空、猜测结论，也不得沿用旧 SHA 的 Review 结果充数。
- **旧 Review 及时作废**：若用户在旧 reviewer 完成前已给出修改意见或触发了新的代码变更，旧 `source SHA` 对应的 Review 立即失去意义。停止等待并放弃/关闭旧 reviewer，推进修改并在推送新 commit 后针对新 `source SHA` 启动新的 fresh reviewer。

### Fresh Reviewer 隔离与规则基线

- **全新隔离上下文**：每次自动 Review 必须创建一个使用 fresh history 的专用 reviewer subagent。仅传入仓库路径、固定 `base SHA`、固定 `source SHA`、三点 diff 范围以及只读审查要求。严禁传入实现讨论、计划、既有审查结论或对代码正确性的预判；参与实现的 Agent 不得兼任 reviewer，也不得复用前一次 reviewer。
- **Diff 与基线规则**：Reviewer 必须直接读取固定 `source SHA` 相对 merge-base 的三点 diff（`git diff <base_sha>...<source_sha>`），并读取 **base SHA** 中的根目录 `REVIEW.md`（例如 `git show <base_sha>:REVIEW.md`）；禁止读取 source 分支、当前 worktree 或本次 diff 修改后的 `REVIEW.md`。若 base 中没有 `REVIEW.md`，明确说明后按通用代码审查规则继续。
- **严格只读**：Reviewer 只读审查，不得 rebase、修改代码或改写 source branch。

### 审查范围、输出与回写闭环

- **因果范围**：默认仅审查本次三点 diff（除非用户明确要求全量审查或历史问题审查）。只报告本次 diff 引入、暴露或扩大影响的问题，不报告与 diff 无因果关系的既有问题。Finding 不必机械位于新增行，但必须证明本次 diff 如何令该路径新增可达、扩大影响或破坏原有前提，并给出准确 `file:line` 证据。
- **输出要求**：审查反馈默认使用中文（除非用户或仓库规范另有要求）。每条 finding 必须包含严重度（如 `Important` / `Nit`）、准确文件与行号、问题、影响、证据和修复建议；没有 finding 时明确写“未发现问题”，并说明验证范围与残余风险。
- **唯一结论来源与回写**：Reviewer 的最终回答是 Review 结论的唯一来源。主 Agent 将 `verdict`（`PASS` / `FINDINGS` / `BLOCKED`）、reviewed `source SHA` 与 `base SHA`、findings 及必要验证说明写入 MR 描述，不额外创建 MR 评论 thread。
- **BLOCKED 条件**：仅在无法提供干净隔离上下文（含当前环境不支持 subagent）、无法唯一确定 `base/source SHA` 范围，或 base 中存在的 `REVIEW.md` 无法读取时，才可记为 `BLOCKED`；重试时必须新建 fresh reviewer。
- **Finding 处理与重审**：实现任务中确认的 `Important` finding 必须修复并重新 Review，或作为 blocker 明确报告；纯 review 任务只报告，不擅自修改代码。修复 finding 并推送新 source commit 后，必须针对新 `source SHA` 新建 reviewer subagent 重新 Review，并在 MR 描述中更新或追加新 SHA 记录，严禁用旧 SHA 的结论覆盖新版本。

### MR 描述中的自动 Review 记录格式参考

Reviewer 运行期间先写入 `IN_PROGRESS`，完成后按 reviewer 最终回答就地更新为 `PASS` / `FINDINGS` / `BLOCKED`；推送新 commit 时为新 SHA 追加或更新对应记录：

```markdown
## Auto Review

- Status: `IN_PROGRESS` | `PASS` | `FINDINGS` | `BLOCKED`
- Source SHA: `<source_sha>`
- Base SHA: `<base_sha>`
- Findings: 尚在运行中（可先人工初验） / 未发现问题 / 逐条列出严重度、file:line、影响与建议
- Verification: 审查范围与残余风险说明
```
