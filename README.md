# Draw.io Native Diagrams Skill

生成原生 `.drawio`（mxGraphModel XML）图表，可选导出 PNG / SVG / PDF（嵌入 XML，导出后仍可在 draw.io 编辑）。覆盖 draw.io CLI 在 WSL2、macOS、Linux、Windows 上的定位与调用。

## 功能

- 直接生成 mxGraphModel XML 的 `.drawio` 文件（流程图、架构图、ER 图、时序图、类图、网络图、线框/UI 草图等）
- 可选 `npx @drawio/postprocess` 优化连线
- 用 draw.io CLI 导出 PNG / SVG / PDF（`--embed-diagram` 保留可编辑 XML）
- 文件命名、CLI 路径探测、故障排查与 XML 良构规则

## 安装

```bash
skillhub install drawio-native-diagrams --namespace user_e72899b6
```

或手工把本目录放入 `~/.agents/skills/drawio-native-diagrams/`。

## 需求

- 生成 `.drawio`：无依赖
- 导出 PNG/SVG/PDF：需安装 draw.io Desktop（CLI 随应用自带）
- 完整 XML 参考：<https://raw.githubusercontent.com/jgraph/drawio-mcp/main/shared/xml-reference.md>

## 使用

向 Agent 说「画一个架构图」「生成流程图并导出 PNG」等即可触发；或直接调用 draw.io CLI：

```bash
drawio -x -f png -e -b 10 -o diagram.drawio.png diagram.drawio
```

更多细节见 [SKILL.md](./SKILL.md)。

## 许可

MIT
