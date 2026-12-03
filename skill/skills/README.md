# 技能副本与安装来源

这里保存本工作流直接引用的技能，供查看、对照与按需恢复。通过 Codex 使用时，把获准使用的技能复制到项目的 `.agents/skills/<技能名>/` 并检查会话能否识别。保留各技能文件夹的结构与许可。

| 技能或组合 | 归档备注 | 来源 |
| --- | --- | --- |
| [oil-ui](./oil-ui/SKILL.md) | 本地 `0.34.10`；附脚本、参考资料、资产及其许可文本。四个无法按文本读取的本地文件从同版本官方标签恢复。 | [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui) |
| [agent-browser](./agent-browser/SKILL.md) | 本地技能副本，配套实测 CLI `0.27.0`；安装浏览器组件后通过 CLI 读取相应版本的使用指南。 | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser/tree/v0.27.0) |
| [ui-ux-pro-max](./ui-ux-pro-max/SKILL.md) | 本地技能未声明版本；附数据、参考资料和脚本。可用校验清单识别副本。 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| [codebase-design](./codebase-design/SKILL.md) | 本地技能未声明版本；附参考资料。 | [mattpocock/skills](https://github.com/mattpocock/skills) |
| [speckit-specify](./speckit-specify/SKILL.md)、[speckit-clarify](./speckit-clarify/SKILL.md)、[speckit-plan](./speckit-plan/SKILL.md) | 生成副本 `1.4.6`，外层 `LICENSE-spec-kit` 为适用许可。新项目从官方集成初始化，生成所需 `.specify` 配置和脚本。 | [github/spec-kit](https://github.com/github/spec-kit) · [Codex 接入](https://github.github.io/spec-kit/integrations/codex.html) |
| Figma 读写技能 | 本地插件缓存 `22.0.0`。公开仓库记录官方来源，按官方方式连接 MCP 并使用下列技能。 | [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/) |

## Figma 官方技能

- [figma-generate-design](https://github.com/figma/mcp-server-guide/tree/main/skills/figma-generate-design) 组织页面和区块。
- [figma-use](https://github.com/figma/mcp-server-guide/tree/main/skills/figma-use) 编辑画板、图层和组件。
- [figma-design-to-code](https://github.com/figma/mcp-server-guide/tree/main/skills/figma-design-to-code) 读取画板并辅助实现。

公开发布前未找到 Figma 缓存文件的明确转载许可。通过上面的官方来源恢复。已公开的副本可用 [SHA-256 清单](./SHA256SUMS.txt) 校验。
