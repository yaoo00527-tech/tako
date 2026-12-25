# 章鱼哥（Tako）

章鱼哥是一款处理中文或双语剧本的 Codex Skill。它把剧本拆成导演方案和可直接使用的 Seedance 2.5 分段提示词。

## 当前版本

### 章鱼哥 2.8.0

[下载安装包 tako-v2-8-0.zip](./dist/tako-v2-8-0.zip) · [查看更新日志](./CHANGELOG.md) · [历史发布](https://github.com/yaoo00527-tech/tako/releases)

- 技能目录为 `tako-v2-8-0`，调用名为 `$tako-v2-8-0`。
- 先设计整场戏的节奏和信息揭示时机，再安排视频边界。自动估时，每条视频最长 30 秒。
- 优先采用你指定的画风。未指定时，参照小云雀风格库选择。
- 默认在同一份可编辑 Page 中提供人物与场景、人物动线和完整提示词。也可只要提示词、详细分镜或局部审查。

## 安装章鱼哥 2.8.0

1. 下载上方的独立安装包，或在 [GitHub Releases](https://github.com/yaoo00527-tech/tako/releases) 中选择 `tako-v2-8-0.zip`。若通过 **Code → Download ZIP** 下载整个仓库，只取其中的 `tako-v2-8-0` 目录。
2. 解压后完全退出 Codex，将整个 `tako-v2-8-0` 文件夹复制到 Windows 的 `%USERPROFILE%\.codex\skills\` 下。
3. 确认入口文件路径为 `%USERPROFILE%\.codex\skills\tako-v2-8-0\SKILL.md`，避免嵌套两层同名文件夹。
4. 重新启动 Codex，打开新对话，选择“章鱼哥 2.8.0”或输入以下命令并附上剧本。

```text
$tako-v2-8-0 请拆解这份剧本，整理人物、场景和动线，按剧情节奏生成 Seedance 2.5 分段提示词。
```

## 并行保留旧版

各版本使用独立目录和调用名，可以同时安装。2.8.0 默认无背景音乐。若需要 2.7.6 的中英双版 MiniMax Music 3.0 BGM 提示词，可继续调用 `$tako-v2-7-6`。

## 仓库结构

- [tako-v2-8-0/SKILL.md](./tako-v2-8-0/SKILL.md) 为技能入口，`agents/openai.yaml` 定义显示信息，`references/` 存放导演规则和风格库。
- [dist/](./dist/) 提供各版本的独立安装包。
- `tako-v2-7-6/`、`tako-v2-7-5/`、`tako-v2-7-1/`、`tako-v2-7/` 和 `tako/` 保存历史版本。
- [更新日志](./CHANGELOG.md) 记录发布内容，早期版本说明见[更新日志与迁移指南](./更新日志与迁移指南.md)。

## 编码

技能文件使用 UTF-8。在 Windows PowerShell 中可用以下命令读取中文文件。

```powershell
Get-Content -LiteralPath <文件路径> -Encoding UTF8 -Raw
```
