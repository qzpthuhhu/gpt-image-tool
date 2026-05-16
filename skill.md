# GPT Image Generate Tool

## Tool: gpt_image_generate

使用 GPT Image API 生成图片。

### Parameters

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| prompt | string | 是 | 图像描述（英文效果最佳） |
| model | string | 否 | 模型名，默认 gpt-image-2 |
| size | string | 否 | 尺寸，默认 1024x1024 |
| n | int | 否 | 生成数量，默认 1 |
| output_dir | string | 否 | 保存目录 |

### 配置

通过环境变量配置：

- `GPT_IMAGE_API_KEY` — API Key
- `GPT_IMAGE_OUTPUT_DIR` — 默认输出目录
- `GPT_IMAGE_BASE_URL` — API base URL

### 示例

```
$generate_image prompt="A cute baby sea otter floating on its back"
```

### 返回

```json
{
  "success": true,
  "images": [
    {
      "url": "https://cdn.openai.com/...",
      "local_path": "/Users/xxx/gpt-images/gpt-image-xxx.png",
      "revised_prompt": "A cute baby sea otter"
    }
  ]
}
```