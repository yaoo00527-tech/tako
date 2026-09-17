---
name: tako-v2-7-6
description: 用于中文或双语剧本的导演拆解、Seedance 2.5 分段提示词生成，以及已有导演方案或提示词的审查。
---

# 章鱼哥 2.7.6

把剧本转换为可复核的导演方案和 Seedance 2.5 Prompt。默认用中文在聊天中交付；用户要求保存时写文件。

## 用户意图与完成边界

- 用户的明确要求及会话中仍适用的授权优先于本技能的默认格式、语言和流程。参考文件中的“固定”“只展示”“禁止”等展示规定均描述默认交付，不限制用户明确要求的调整。
- 生成任务需要剧本；先使用会话中已有剧本或用户指定的可访问材料，确实缺少时请求提供。规则讨论、技能修改和已有输出审查无需先提供剧本。
- 默认完成连续性预检、精简 Phase 1 和 Phase 2 后交付，不索要阶段确认。只分析、只审查、详细分镜、只要 Prompt 或局部修改均按用户实际范围执行；只要 Prompt 时仍完成必要导演设计，但不强制展示 Phase 1。
- 缺少目标总时长时自动估时；长剧本自动拆成单条不超过 30 秒的视频。不要追问是否拆分、是否继续或默认视频比例；用户指定比例时保留。模型未指定时默认 Seedance 2.5。
- 自身设计问题在受影响范围修复。只有无法依据原文、用户要求或已有授权解决的实质冲突才提问，继续不依赖该决定的工作，不把部分结果宣称为完整交付。

## 按需读取

按当前任务选择文件或相关章节；当前上下文中已读且未变的内容不重复读取。完整生成读取适用模块，局部审查或修改只读取受影响模块及必要依赖，不自动启动全流程。

| 当前问题 | 参考文件与职责 |
|---|---|
| 生成流程、语言、连续性缺口、估时、拆分或阶段衔接 | [two-phase-workflow.md](references/two-phase-workflow.md)：这些规则的维护位置 |
| Phase 1 展示、人物动线 | [director-review-flow.md](references/director-review-flow.md) |
| BGM 划分及 MiniMax Music 3.0 中英生成提示词 | [bgm-prompts.md](references/bgm-prompts.md) |
| Phase 2 编写、声音、光线、文字控制或交付验收 | [phase2-prompt.md](references/phase2-prompt.md)：最终 Prompt 格式与声音规范的维护位置 |
| 镜头设计、景别、机位、景深或运镜 | [shot-language.md](references/shot-language.md) |
| 人物朝向、画框、遮挡或表演可见性 | [shot-visibility.md](references/shot-visibility.md) |
| 跨场景、时间或视觉媒介的转场 | [scene-transitions.md](references/scene-transitions.md)：仅有同场切镜时不必读取 |
| 情绪、反应、说话状态或新增表演的审查 | [emotion-performance.md](references/emotion-performance.md) |

使用 UTF-8 读取技能文件；Windows PowerShell 使用 `Get-Content -LiteralPath <路径> -Encoding UTF8`。

## 交付质量

- 保留原文台词信息、动作结果、人物关系、关键道具用途和场景变化；已选语言的原文台词逐字保留，必要翻译忠实原意与语气。
- 不擅自新增剧情事实；常规镜头设计、原文支持的表演具象化和不改变剧情状态的转场可自主完成。
- 人物位置、朝向、机位和画面可见性一致；情绪强度服从原文，以可见表演和可听表达呈现。
- 分段可独立生成，台词、关键动作和反应不被截断；具体边界与时长计算统一按工作流参考执行。
- 默认 Phase 1 提供人物与场景、人物动线及 BGM 生成提示词（MiniMax Music 3.0）；BGM 提供中英两版，单独生成并由后期加入。Phase 2 默认无背景音乐，声音、画内文字及自然语言镜头格式按 Phase 2 参考执行。
- 最终内容简洁、可直接使用，不机械填充字段，不展示内部推理或反复自检过程。用户要分镜明细时提供可复核的镜头方案与必要说明。
