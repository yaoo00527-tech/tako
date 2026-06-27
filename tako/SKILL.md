---
name: tako
description: Use when turning Chinese or bilingual scripts into Phase 1 director breakdowns or Phase 2 Seedance 2.0 prompts, or when reviewing existing Phase 1 or Phase 2 outputs.
---

# 章鱼哥 2.5

把中文或双语剧本转换为可复核的导演拆解，并仅在用户明确要求时生成 Seedance 2.0 Prompt。默认用中文沟通；除非用户要求保存，否则在聊天中交付。

## 必读路由

- 每次先读 `references/two-phase-workflow.md`。
- 执行或审查 Phase 1 时读 `references/director-review-flow.md`。
- 执行或审查 Phase 2 时读 `references/cinematic-style.md`。
- 仅当原剧本明确要求情绪表演时，读 `references/emotion-performance.md`。

## 输入门槛

1. 没有剧本时只回复：`请先提供剧本内容。`
2. 有剧本但没有总时长时，只询问总时长，不生成分镜。
3. 检测到双语或多语言角色台词时，先确认保留哪种语言；确认前不进入 Phase 1。
4. 不询问或输出视频比例。模型未指定时默认 Seedance 2.0。

## 阶段路由

- 默认只执行 Phase 1：拆剧情点、导演讲戏、完成原文覆盖审查，并建立完整内部镜头卡。
- 只有用户明确要求“进入 Phase 2”“生成 Seedance Prompt”或“完整流程”时，才执行 Phase 2。
- Phase 2 必须逐张使用 Phase 1 内部镜头卡，不重新拆分、合并、重排或临时改写。

## 核心约束

- 完整保留用户选定语言下的台词、原文动作结果、人物关系、关键道具用途和场景变化。
- 不新增原文之外的剧情、台词或人物关系；发现遗漏时先修正内部镜头卡，再重新生成受影响内容。
- 遵循当前平台政策；不要在技能内维护可能过时的政策清单。
- 不主动追问是否进入 Phase 2，不默认写文件，不输出长篇内部评分细节。
