# zoe_debug_app

HIS 应用日志排查：Cursor Skill + MCP Server。

## 目录

| 路径 | 说明 |
|------|------|
| `skills/his-log-diagnosis/` | 日志排查 Skill（流程、案例、决策树） |
| `mcps/user-zoe-his-mcp/` | MCP 工具描述（供 Cursor 读取 schema） |
| `zoe-his-mcp/` | MCP Server 实现（Node） |

## 本地配置

1. 复制 `zoe-his-mcp/.env.example` 为 `zoe-his-mcp/.env`（若仅有 `.env` 则本地自行维护，勿提交）。
2. 在 `~/.cursor/mcp.json` 中配置 MCP，`cwd` 指向本仓库下的 `zoe-his-mcp`。
3. 将 Skill 目录链接或复制到 Cursor skills 路径，或在项目中通过 `.cursor/skills` 引用。

## 开发

```bash
cd zoe-his-mcp
npm install
npm run build
```
