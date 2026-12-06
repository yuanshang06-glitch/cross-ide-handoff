# cross-ide-handoff

一个供不同 IDE 和模型共用的任务交接 skill，将任务基线、下一步和独立验收集中在一份文档中。

## 安装和使用

下载并解压，把含 `SKILL.md`、`references/` 和 `agents/` 的目录复制到支持 skills 的工具目录中。Codex 可使用 `~/.codex/skills/cross-ide-handoff/`。也可以直接使用 Markdown 模板。

1. 按[交接模板](references/handoff-schema.md)创建项目内的 `.ai/HANDOFF.md`。
2. 填写任务、基线、执行和验收角色、优先读取的文件以及下一步，把接手提示交给接收方。
3. 执行者回填自检，独立验收者复查源码与证据并填写验收结果。

这个 skill 约定交接文档和职责。模型调用、权限和外部平台配置由使用方管理。交接内容只写本任务必要的信息。

[Happily Play 工具笔记](https://happilyplay.com/knowledge/cross-ide-handoff)
