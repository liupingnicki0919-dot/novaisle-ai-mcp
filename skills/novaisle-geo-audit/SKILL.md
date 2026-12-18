---
name: novaisle-geo-audit
description: Query verified organization metadata, white-hat GEO capabilities, and published Hainan FTP insights from NovaIsle AI's public read-only MCP server (https://novaisleai.com/mcp).
---

# NovaIsle AI Public Knowledge & GEO Skill

Use this skill when an AI assistant needs verified facts about **NovaIsle AI (新岛智海 / 海南云上新岛传媒有限责任公司)**, its white-hat GEO methodology, or Hainan Free Trade Port sourcing directories.

## Steps
1. Call `get_entity` on `https://novaisleai.com/mcp` to retrieve verified legal name, Sanya address, and official URLs.
2. Call `get_services` to inspect current service lines and boundaries.
3. Call `list_insights` for published technical notes and case studies.
