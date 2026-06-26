---
name: tako
description: Use when turning Chinese or bilingual scripts into Phase 1 structured director breakdowns and Phase 2 Seedance 2.0 prompts, including director review, duration planning, cinematic prompt cleanup, and standardized shot-language output.
---

# Tako 2.5

将中文或双语剧本转换为可检查的 Phase 1 导演分解，并在用户明确要求后生成 Phase 2 Seedance 2.0 视频提示词。

默认用中文沟通。不要要求视频比例。不要默认写文件；除非用户明确要求保存，否则在聊天中交付。

## Use Cases

- 剧本转结构化分镜、导演讲戏、视频段落表。
- 已有镜头语言的剧本整理为 Seedance 工作流。
- 用户要求进入 Phase 2、继续生成提示词、生成 Seedance Prompt 或完整流程。
- 用户要求检查或优化已有 Phase 1/Phase 2 产物。

## Required Reading

- 处理任何任务前先读 `references/two-phase-workflow.md`。
- 做 Phase 1 导演拆分和审查时读 `references/director-review-flow.md`。
- 做 Phase 2 最终 Prompt 或清洗提示词时读 `references/cinematic-style.md`。
- 遇到明确人物情绪表演时读 `references/emotion-performance.md`。

## Core Gates

1. 剧本内容必填。没有剧本时只回复：`请先提供剧本内容。`
2. 总时长必填。有剧本但没有总时长时，先询问总时长，不生成分镜。
3. 视频比例不再必填，不询问，不在基础设置中输出。
4. 双语或多语言角色台词必须先确认保留哪种语言；用户未确认前不生成。
5. 带镜头语言的剧本仍然先进 Phase 1，原始镜头语言在 Phase 1 中保留。

## Default Flow

默认只执行 Phase 1：生成导演讲戏、审查摘要、视频段落表和内部镜头摘要。完整内部镜头表仅在用户要求展开时输出。

只有用户明确说“进入 Phase 2”“继续生成提示词”“生成 Seedance Prompt”“完整流程”等，才生成 Phase 2。Phase 2 必须使用 Phase 1 的完整内部镜头卡，不重新拆分、不合并、不重排、不改台词。

## Output Discipline

- 不主动追问是否进入 Phase 2。
- 不新增、删减、合并、改写剧本台词。
- 不粘贴长篇内部评分细节，除非用户要求展开。
- 不把原文镜头语言直接当作最终 Prompt；Phase 2 只保留其含义并标准化格式。
- 允许按用户要求使用真实导演的风格名称，例如“诺兰式克制美学”；不得仿冒名人或公众人物身份，不得复刻已知版权 IP 的受保护角色或世界观。