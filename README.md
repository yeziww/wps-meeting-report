# 灵犀会议图文报告

将会议录音或转写、当前文档及可用的会中操作记录，整理成精炼、可核对依据的 HTML 会后报告。适用于周会、评审、复盘、工作同步和培训等场景。

## 内容规则

- 按本次会议的实际产出组织内容，不固定重点数量、章节或卡片样式。
- 用图表解释有依据的比较、变化、流程、依赖与计划；简单事实保留短句。
- 区分会议事实、明确安排、未决问题和 AI 建议。
- 使用文档、选区、评论与图片补足讨论上下文，不臆造个人身份和任务归属。
- 成品不包含消息、邮件、改稿草稿或编写说明。

## 获取与安装

Skill 名称：`wps-meeting-report`。入口为仓库根目录的 [SKILL.md](SKILL.md)。

如果桌面灵犀的安装入口接受 GitHub 地址，使用本仓库地址；如果接受本地目录，下载仓库 ZIP 并解压，选择包含 `SKILL.md` 的目录。导入时保留 `references/` 与 `assets/`，不要只复制入口文件。

也可以使用仓库内的 [wps-meeting-report.zip](wps-meeting-report.zip)，其中只包含完整 Skill 目录。`agents/openai.yaml` 是 Codex 的可选界面元信息，报告规则不依赖它。

## 使用

安装后提供本次会议记录或录音，以及需要结合的文档，然后输入：

> 使用 wps-meeting-report，结合这次会议记录和文档，生成一份精炼、结构化的 HTML 会后报告。按内容选择有价值的图表，区分会议结论与 AI 建议，提供可展开的依据。

录音转写、文档读取、图片查看与浏览器预览由运行环境提供；本 Skill 不包含外部服务密钥或采集程序。若只有文档而没有会议记录，应先补充会议材料。

## 目录

```text
SKILL.md                          入口与默认产品配置
references/input-and-evidence.md   输入对齐与事实核对
references/report-design.md        内容层级与图形选择
references/quality-check.md        交付检查与跨场景校准
assets/report.css                 可选、无外部依赖的样式组件
agents/openai.yaml                Codex 界面元信息
```

WPS 灵犀的默认设定写在 `SKILL.md`，使用时以用户明确提供的当前能力为准。样式组件可以按内容选用和修改，并非固定报告模板。
