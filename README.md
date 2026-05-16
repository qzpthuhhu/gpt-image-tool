# GPT Image Tool

Claude Code Skill for generating images using GPT Image API.

## 安装

1. 将此目录复制到你的 skills 目录
2. 配置环境变量或 `~/.gpt-image-mcp.json`

## 环境变量

- `GPT_IMAGE_API_KEY` — API Key
- `GPT_IMAGE_OUTPUT_DIR` — 默认输出目录（默认 ~/gpt-images）
- `GPT_IMAGE_BASE_URL` — API base URL（默认 https://api.apiyi.com/v1）

## 使用

在 Claude Code 中：
```
$generate_image prompt="A cute baby sea otter"
```