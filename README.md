# chat-with-deepseek-website

通过 DeepSeek 网站免费调用 DeepSeek，无需 API Key。

## 功能特点

- ✅ **免费使用** - 无需申请 API Key
- ✅ **简单对话** - 直接提问获取回答
- ✅ **文件翻译** - 自动翻译本地文件并保存
- ✅ **高质量输出** - DeepSeek 的英译中质量优秀

## 使用场景

- 需要 DeepSeek 高质量回复但无 API Key
- 批量翻译本地文档
- 需要免费使用 DeepSeek 的各种任务

## 安装

将此 skill 目录放到你的 Agent skills 目录下即可。

## 使用方式

### 简单对话

```
用 DeepSeek 回答：什么是量子纠缠？
```

### 文件翻译

```
用 DeepSeek 翻译 ./article.txt 为中文
```

## 技术原理

通过浏览器自动化（Chrome Devtools MCP）模拟用户在 DeepSeek 网站的操作，实现无需 API Key 的调用。

## 依赖

- Chrome Devtools MCP

## License

MIT
