# 小红书发布器 CLI

一站式小红书内容创作与发布工具，整合文案生成、封面设计、智能配图功能。

## 功能特性

- 📝 **智能文案生成** - 基于主题自动生成小红书风格文案
- 🎨 **封面设计** - 生成3:4比例的小红书风格封面
- 🖼️ **智能配图** - 自动匹配或生成配图
- 🚀 **一键发布** - 自动发布到小红书

## 安装

```bash
npx skills add yukaixin/xiaohongshu-publisher-cli -y -g
```

## 使用方法

### 方式1：直接提供主题

```
发布小红书 今天的美食探店
```

系统会自动：
1. 生成文案
2. 生成封面
3. 发布到小红书

### 方式2：提供详细内容

```
帮我写一篇小红书关于skill.sh的使用教程
```

### 方式3：仅生成封面

```
小红书封面 旅行日记
```

## 依赖

- MCP: xiaohongshu-mcp
- Skill: xiaohongshu-cover-generator
- Skill: write-xiaohongshu

## 配置

确保已配置小红书 MCP：
```json
{
  "mcpServers": {
    "xiaohongshu": {
      "command": "npx",
      "args": ["-y", "@kirito-xiaohongshu-mcp/xiaohongshu-mcp"]
    }
  }
}
```

## License

MIT
