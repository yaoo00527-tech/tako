# 章鱼哥（Tako）

面向中文或双语剧本的 Codex Skill：先生成可复核的 Phase 1 导演拆解，再按用户语义生成 Seedance 视频提示词。

## 当前版本

### 章鱼哥 2.7.1

- 技能目录：`tako-v2-7-1`
- 调用名：`$tako-v2-7-1`
- 目标模型：Seedance 2.5
- 状态：与旧版并行发布，不覆盖旧技能

2.7.1 在 2.7 基础上增加目标总时长校准、超过 30 秒的长剧本自动拆分、不等时长视频规划、同一主体连续表演边界审查，并把视频时长、首镜空间与主光源整合进最终 Prompt。完整内容见 [`CHANGELOG.md`](./CHANGELOG.md)。

### 历史版本

仓库中的 `tako-v2-7` 与 `tako` 目录保留旧版技能，旧版说明见 [`更新日志与迁移指南.md`](./更新日志与迁移指南.md)。

## 仓库结构

- `tako-v2-7-1/SKILL.md`
- `tako-v2-7-1/agents/openai.yaml`
- `tako-v2-7-1/references/`
- `tako-v2-7/`：2.7 历史版本
- `tako/`：2.6 历史版本
- `CHANGELOG.md`：版本更新日志
- `更新日志与迁移指南.md`：历史更新与迁移说明

## 安装章鱼哥 2.7.1

1. 在 GitHub Releases 下载 `tako-v2-7-1.zip`，或通过 **Code → Download ZIP** 下载仓库。
2. 解压文件。
3. 完全退出 Codex。
4. 将 `tako-v2-7-1` 文件夹复制到：

   `%USERPROFILE%\.codex\skills\tako-v2-7-1`

5. 确认最终文件为：

   `%USERPROFILE%\.codex\skills\tako-v2-7-1\SKILL.md`

6. 重新启动 Codex 并打开新对话，在技能列表中选择“章鱼哥 2.7.1”，或输入：

```text
$tako-v2-7-1
```

请勿解压成 `tako-v2-7-1\tako-v2-7-1\SKILL.md`。

## 并行保留旧版

2.7.1 使用独立目录和调用名，因此可以与本机旧版 `$tako-v2-7`、`$tako` 同时存在。确认 2.7.1 工作正常前，不需要删除或覆盖旧版。

## 编码

技能文件统一使用 UTF-8。Windows PowerShell 读取中文文件时应显式指定：

```powershell
Get-Content -LiteralPath <文件路径> -Encoding UTF8 -Raw
```
