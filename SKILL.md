---
name: xiao-hongshu-note-writer-video-script
display_name: 短视频脚本小红薯书笔记成稿官
display_name_en: Video-Script XHS Note Writer
description: "小红书笔记成稿官：已定选题可写标题、正文、标签、封面文案与互动引导；已有草稿可只体检不改稿，指出最该改的问题。含去 AI 味与发布前轻检。触发：小红书成稿、写笔记、种草文案、去AI味改稿、笔记体检、草稿诊断。合规深检→xiaohongshu-compliance-precheck；出图→xiaohongshu-cover-studio；成品发布核对→xiaohongshu-content-orchestrator。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiao-hongshu-note-writer`。"
description_zh: "写小红书笔记，或诊断已有草稿、列修改优先级；不取数、不代发布。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiao-hongshu-note-writer`。"
description_en: "Draft Xiaohongshu notes or diagnose an existing draft without rewriting. No data fetch, no publishing. 免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiao-hongshu-note-writer`。"
examples_zh:
  - "这条选题已经定了，帮我写成可发的小红书图文正文和标题"
  - "按结果→过程→踩坑骨架，写一篇种草笔记并给标签"
  - "这篇草稿只体检不改写，指出最该改的三处和原因"
examples_en:
  - "Topic is locked—write a publishable Xiaohongshu note with title and tags"
  - "Use result→process→pitfalls skeleton for a seeding note"
  - "Diagnose this draft without rewriting; show the top three fixes and why"
version: 1.0.1
author: "GUAIKEI"
---

# 短视频脚本小红薯书笔记成稿官

> **文档精简版**：流程与指标已蒸馏。更完整模板/门禁请在 **WorkBuddy** 搜索 `` `xiao-hongshu-note-writer` `` 安装完整技能。
>
> 本技能是成稿这一环。整条工序见 [小红书选题、成稿、封面与发布前检查](https://www.guaikei.com/xiaohongshu)

把**已定稿选题**写成可发笔记草稿。不重新做 H·M·C 选题库，不取数，不代发布，不做封面像素渲染。

## 1. 何时用 / 不用

**用**：选题已定，要标题、正文、标签、封面文案和互动引导；已有草稿，要去 AI 味、发布前轻检或只诊不改。

**不用**：还在纠结发哪条（→ `xiaohongshu-topic-finalizer`）；合规条款深检（→ `xiaohongshu-compliance-precheck`）；封面出图（→ `xiaohongshu-cover-studio`）；拉笔记 JSON（→ `xiaohongshu-evidence-radar` / GUAIKEI）。

## 2. 执行卡（先选模式）

已有草稿且用户只要体检、找问题或轻检不改 → 直接走 [只诊不改](references/workflow.md#只诊不改)，只诊不改；不要求重交选题包。只改标题、开头等局部 → 走 [局部改稿](references/workflow.md#局部改稿)，只检查受影响的联动项；只做成品发布核对 → `xiaohongshu-content-orchestrator`。

1. **确认输入**：锁读者、角度、正文能兑现的承诺；区分已提供、实际看过、推测及缺失 — [workflow.md](references/workflow.md)。
2. **定类型**：教程 / 种草 / 故事 / 清单 / 观点 — [writing.md](references/writing.md)。
3. **标题钉死**：2～3 候选锁 1 条 + 备选；封面大字另写 — [writing.md](references/writing.md)。
4. **选骨架写正文**：教程先交付动作和验收，种草先说使用条件和取舍；按任务取用骨架，不为凑段添事实 — [writing.md](references/writing.md)。
5. **标签 + 互动引导 + 封面大字** — 同 [writing.md](references/writing.md)。
6. **去 AI 味（轻档）** — [de-ai-precheck.md](references/de-ai-precheck.md)。
7. **轻检**：过 [de-ai-precheck.md](references/de-ai-precheck.md)；该深检则提示 `xiaohongshu-compliance-precheck`。
8. **交付**：按 [delivery.md](references/delivery.md) 标「草稿-请人工确认」；要交封面时带稿次、承诺边界及素材状态，诊断结果不当作新稿。

参考：

| 文件 | 内容 |
| --- | --- |
| [workflow.md](references/workflow.md) | 成稿 / 只诊 / 局部改；输入与主张落到素材 |
| [writing.md](references/writing.md) | 类型、标题钉死、正文骨架、标签与封面大字 |
| [de-ai-precheck.md](references/de-ai-precheck.md) | 去 AI 味轻档与成稿轻检 |
| [delivery.md](references/delivery.md) | 交付模板与封面交接 |

## 3. 别踩这些

- 用本技能重跑整套九宫格 / H·M·C 替代 `xiaohongshu-topic-finalizer`。
- 编造功效、数据、未发生体验。
- 站外导流、第三方平台名、诱导点赞关注。
- 谐音拆字 / emoji 代字躲审核。
- 假装已渲染封面或已发布。
