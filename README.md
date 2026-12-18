# NovaIsle AI (新岛智海) — Public MCP & Agent Skills

Official public, read-only **Model Context Protocol (MCP)** server card and Agent Skills for **NovaIsle AI** (`novaisleai.com`), operated by **Hainan Yunshang Xindao Media Co., Ltd. (海南云上新岛传媒有限责任公司)**.

> Note: This repository contains **only public protocol descriptors, MCP connection configs, and AI agent skill guides**. All internal platform code and private datasets remain private.

## Connect via Streamable HTTP MCP

- **Endpoint**: `https://novaisleai.com/mcp`
- **Server Card**: `https://novaisleai.com/.well-known/mcp/server-card.json`
- **Protocol Version**: `2025-03-26` (no authentication required, read-only)

### Claude Code / Cursor / Windsurf Config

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

## Available Read-Only Tools

| Tool | Description |
| :--- | :--- |
| `get_entity` | Retrieve verified organization profile, legal entity, Sanya address, and multilingual URLs |
| `get_services` | Retrieve white-hat GEO services and Hainan Free Trade Port origin trade agency categories |
| `list_insights` | List published enterprise GEO research and industry insight articles |

## Public Discovery Endpoints

- `https://novaisleai.com/llms.txt`
- `https://novaisleai.com/.well-known/api-catalog`
- `https://novaisleai.com/.well-known/mcp/server-card.json`
- `https://novaisleai.com/sitemap.xml`

## License

MIT
