# 新岛智海（NovaIsle AI）— 公开 MCP 服务与 Agent Skills

**新岛智海（NovaIsle AI，运营主体：海南云上新岛传媒有限责任公司）** 的官方公开只读 **MCP（Model Context Protocol）** 接入描述与 Agent Skill 规范仓库。

> 说明：本仓库仅包含公开协议描述文件、MCP 接入配置与 AI 智能体使用说明，不包含任何内部业务源码或私有数据。

## 一键接入公开只读 MCP

- **MCP 地址**：`https://novaisleai.com/mcp`
- **Server Card**：`https://novaisleai.com/.well-known/mcp/server-card.json`
- **鉴权方式**：公开只读，无需密钥

```json
{
  "mcpServers": {
    "novaisle-ai": {
      "type": "streamable-http",
      "url": "https://novaisleai.com/mcp"
    }
  }
}
```

## 提供能力

- `get_entity`：获取海南云上新岛传媒有限责任公司 / 新岛智海已核验主体信息与多语种站点入口
- `get_services`：获取白帽 GEO 技术服务与海南自贸港原产地采购代理目录
- `list_insights`：获取已公开发布的 GEO 行业洞察与实测文章列表
