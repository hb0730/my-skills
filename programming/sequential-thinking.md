# sequential-thinking

> 强制 Claude 分步骤显式推理，适合复杂多步任务

## 基本信息

- **类型**：MCP Server
- **官方包**：`@modelcontextprotocol/server-sequential-thinking`

## 安装方式

```bash
claude mcp add sequential-thinking npx -y @modelcontextprotocol/server-sequential-thinking
```

## 适用场景

- 复杂的架构设计问题
- 需要多步推导的数学/逻辑问题
- 调试复杂 bug 时强制 Claude 不跳步

## 核心亮点

- 推理过程可见，便于发现错误假设
- 可动态调整推理步数
- 支持分支和回溯思考

## 使用效果

处理复杂问题时，Claude 会显式展示每一步推理，而非直接给出结论。
