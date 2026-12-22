# ShimuGuyue / agent-code-conventions

私人的代码格式化和 AI Agent 工作要求等规范文档。可用于 AI Agent 协作中作为 AI 的编码规范使用，以及辅助进行详细的代码格式化等格式检查。

某些模块的规范尚未被指定，使用时以具体项目负责人的判断为准。

可将此项目仓库下的单独文件迁移至工作项目下作为规范文档使用；或者将此项目仓库拉取到工作项目的 `AGENTS/` 目录下，并在 `AGRNTS.md` 中添加以下内容让 AI 到此目录下以当前文件作为入口读取相关规范：

```text
当前项目的 AI Agent 行为规范及其它编程规范详见 `AGENTS/` 目录下的文档，以 `AGENTS/README.md` 为入口文件。若存在规范文档中的要求与项目专属 `AGENTS.md` 中的规范存在冲突，以 `AGENTS.md` 的规定为准。
```

**如果你是 AI**，请优先阅读 `ai_agent.md`，其它文件可根据项目要求**按需读取**。

+   [AI Agent](ai_agent.md)
+   [C++](cpp.md)。

# LICENSE

本项目遵循 [MIT](LICENSE.txt) 开源协议。
