# GitLab 代码定位（不依赖本地仓库）

日志排查中的 **Step 5 代码定位** 一律通过 MCP `get_code`，**禁止**在工作区 Grep 本地代码（除非用户明确要求查本地副本）。

## 前置

- `zoe-his-mcp/.env`：`GITLAB_TOKEN`、`GITLAB_BASE_URL`（默认 `http://gitlab.zoesoft.com.cn`）
- `zoe-his-mcp/code-repositories.json`：按医院**显式配置**真实 `repositoryUrl`
- **GitLab 路径规则**：
  - 未登记项目 → `http://gitlab.zoesoft.com.cn/onelink/fj-common`（`default`）
  - 已登记项目（如 **nasyy**）→ `http://gitlab.zoesoft.com.cn/fj-nasyy/` 下**实际仓库名**（如 `zoe-optimus-nasyy`）
- **禁止**将公司库命名 `onelink-micro-charge-fj-common` 类推为 `onelink-micro-charge-fj-nasyy`

## 灵活分析：如何选仓库

日志里的 **服务名 ≠ 仓库名**。按下列线索综合判断：

| 线索 | 示例 | 倾向 |
|------|------|------|
| **sqlId / Java 包名** | `com.zoe.optimus.service.dict.dao.prepay.InpPrepayRecordDao` | `com.zoe.optimus.*` → Optimus 类仓库（如 `zoe-optimus-nasyy`） |
| **urlPath** | `/dict/settle/settleManage/getCheckSettleState` | 结算模块 → charge/settle 相关仓库 |
| **serviceName** | `zoe-split-charge-service` | 仅为部署名，需与 sqlId 交叉验证 |
| **配置 notes** | `code-repositories.json` 中 `notes` | 已验证案例优先 |

**案例（南安）**：服务名 `zoe-split-charge-service`，sqlId 为 `com.zoe.optimus.service.dict.dao.*` → 代码在 **`fj-nasyy/zoe-optimus-nasyy`**，不在 `onelink-micro-charge-*`。

## 调用顺序

```
1. list_code_repositories          # 已配置仓库与匹配模式
2. discover_gitlab_projects        # 不确定时列举 fj-nasyy 下所有项目（需 Token）
3. get_code(serviceName, sqlId, urlPath, searchPattern)
4. get_code(..., filePath, searchPattern)
```

### 示例（本次结算案例）

```json
{
  "serviceName": "zoe-split-charge-service",
  "sqlId": "com.zoe.optimus.service.dict.dao.prepay.InpPrepayRecordDao.getUnSettleUnReturnList",
  "urlPath": "/dict/settle/settleManage/getCheckSettleState",
  "searchPattern": "getCheckSettleState"
}
```

## 分支

- 优先日志/用户提供的 `branch` 或 `tag`
- 否则用仓库 `defaultBranch` 或 `GITLAB_DEFAULT_BRANCH`

## 失败处理

| 错误 | 处理 |
|------|------|
| 未配置 GITLAB_TOKEN | `.env` 填写后重试 |
| 无匹配仓库 | 用 `sqlId` 重新匹配；`discover_gitlab_projects` 查实际项目名；补充 `code-repositories.json` |
| 文件 404 | 换分支；先 list 文件再取路径 |
