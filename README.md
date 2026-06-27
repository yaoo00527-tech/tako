# 章鱼哥 2.5（Tako）

面向中文或双语剧本的 Codex Skill：先生成可复核的 Phase 1 导演拆解，再在用户明确要求后生成 Phase 2 Seedance 2.0 视频提示词。

## 主要能力

- 导演讲戏、视频段落规划和完整内部镜头卡。
- 台词、动作、关键道具、场景状态、空间和光影覆盖审查。
- 多人关系镜头、3/4 侧面构图和轴线连续规则。
- 六类核心情绪与相近情绪的克制表演推导。
- Phase 2 原文还原、空间连续、光源一致和可生成性终审。

## 仓库结构

- `tako/SKILL.md`
- `tako/agents/openai.yaml`
- `tako/references/`
- [`更新日志与迁移指南.md`](./更新日志与迁移指南.md)

## 安装

1. 点击 GitHub 页面右上方 **Code → Download ZIP**。
2. 解压仓库。
3. 完全退出 Codex。
4. 将仓库中的 `tako` 文件夹复制到：

   `%USERPROFILE%\.agents\skills\tako`

5. 确认最终文件是：

   `%USERPROFILE%\.agents\skills\tako\SKILL.md`

6. 重新启动 Codex并打开新对话，在技能列表中选择“章鱼哥2.5”，或输入 `$tako`。

请勿解压成 `tako\tako\SKILL.md`。如果电脑上仍有旧版，先确认新版能被识别，再删除旧目录。

## 调用

```text
$tako
```

默认只执行 Phase 1。只有用户明确要求“进入 Phase 2”“生成 Seedance Prompt”或“完整流程”时才生成 Phase 2。

## 验证

本次修订通过 65 项结构校验和 10 项行为规则场景校验。`SKILL.md` 相比 2.4 基线缩减约 53%，详细规则按职责拆分到四份参考文件。
