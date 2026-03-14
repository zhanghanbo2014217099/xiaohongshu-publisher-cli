---
name: xiaohongshu-publisher-cli
description: 小红书发布器CLI - 整合文案生成、封面生成、发布功能。支持一键发布图文笔记到小红书。
metadata:
  author: yukaixin
  version: "1.0.0"
  tags: [xiaohongshu, publisher, cli, social-media, automation]
---

# 小红书发布器 CLI

一键发布小红书图文笔记，整合文案、封面、发布全流程。

## 功能特性

- 📝 智能文案生成 - 基于主题自动生成小红书风格文案
- 🎨 自动封面生成 - 调用AI生成3:4比例精美封面
- 🚀 一键发布 - 自动发布到小红书账号
- 📊 内容分析 - 分析文案质量、关键词优化建议

## 使用方法

```bash
# 交互式发布
claude xiaohongshu-publisher-cli

# 指定主题发布
claude xiaohongshu-publisher-cli "AI编程工具分享"

# 完整参数
claude xiaohongshu-publisher-cli "主题" --cover "封面文字" --tags "标签1,标签2"
```

## 配置要求

1. 小红书账号已登录（使用 xiaohongshu-mcp）
2. 封面生成API Key（VOLCENGINE_API_KEY）
3. 文案生成需要AI支持

## 工作流程

```
1. 输入主题 → 2. 生成文案 → 3. 生成封面 → 4. 发布笔记
```

## 注意事项

- 小红书有发布频率限制，建议间隔10-30分钟
- 内容需符合社区规范，避免营销过度
- 封面图片需为3:4比例，建议900x1200像素
