---
name: chat-with-deepseek-website
description: |
  通过 DeepSeek 网站免费调用 DeepSeek，无需 API Key。
  支持两种模式：
  1. 简单对话 - 直接提问获取回答
  2. 文件翻译 - 自动翻译本地文件并保存
  适用场景：需要 DeepSeek 高质量回复（如英译中）但无 API Key 时。
metadata: deepseek chat, website, translate, 文件翻译
---

# Use DeepSeek Website to chat

使用 DeepSeek 网站和 AI 聊天，无需 API Key。

WHY：DeepSeek 网站的回复质量是所有 AI 中最好，比如它的英译中质量。通过浏览器自动化可以免费使用，无需申请 API Key。

---

## 模式一：简单对话

直接向 DeepSeek 提问并获取回答。

### 使用方式

用户说："用 DeepSeek 回答：{问题}"

### 执行步骤

1. 使用 Chrome Devtools MCP 打开网站 https://chat.deepseek.com/
2. 输入框输入用户问题，点击发送按钮
3. 等待 AI 完成回复：轮询发送按钮状态（间隔 `3s`），当按钮变成 `disabled` 说明完成
   - 按钮状态流转：`disabled → enabled(输入内容) → 回复中 → disabled(回复完成)`
   - 不要用 `chrome-devtools_wait_for` timeout，会导致设置过高的 timeout
4. 必须等回复完成，返回**完整**的回复

---

## 模式二：文件翻译

翻译本地文件并自动保存。

### 使用方式

用户说："用 DeepSeek 翻译 {文件路径} 为中文"

### 执行步骤

1. **读取源文件**
   - 读取用户指定的文件内容
   - 如果文件过长（>10000 字符），分段处理

2. **打开 DeepSeek 网站**
   - 使用 Chrome Devtools MCP 打开 https://chat.deepseek.com/

3. **输入翻译请求**
   - 构造 prompt：`请将以下内容翻译成中文，保持原文格式：\n\n{文件内容}`
   - **⚠️ 长文本输入问题**：直接设置 `value` 属性不会触发 input 事件，发送按钮保持 disabled
   - **解决方案**：使用以下任一方式触发 input 事件：

   **方案 A：JavaScript 注入（推荐）**
   ```javascript
   // 获取输入框元素（DeepSeek 使用 textarea）
   const textarea = document.querySelector('textarea[placeholder*="问"]') || document.querySelector('textarea');
   if (textarea) {
     // 设置值并触发事件
     textarea.value = `LONG_TEXT_PLACEHOLDER`;
     textarea.dispatchEvent(new Event('input', { bubbles: true }));
     textarea.dispatchEvent(new Event('change', { bubbles: true }));
   }
   ```
   然后用 Chrome Devtools MCP 执行此脚本，最后替换 `LONG_TEXT_PLACEHOLDER` 为实际内容

   **方案 B：分段模拟输入**
   - 将文本分成小段（每段 500 字符）
   - 使用 `type` action 逐段输入，每段间隔 100ms
   - 注意：此方法较慢，不推荐用于长文本

   **方案 C：剪贴板粘贴**
   - 将内容写入剪贴板
   - 聚焦输入框后触发粘贴（Ctrl+V / Cmd+V）
   - 注意：需要额外权限，可能被浏览器拦截

4. **点击发送**
   - 确认发送按钮变为 enabled
   - 点击发送

5. **等待回复完成**
   - 轮询发送按钮状态（间隔 `3s`）
   - 当按钮变为 `disabled`，说明回复完成

6. **获取翻译结果**
   - 读取 DeepSeek 回复区域的内容
   - 通常选择器为 `.markdown-body` 或类似 class

7. **保存翻译结果**
   - 新建文件：`{原文件名}_translated.{扩展名}`
   - 将翻译内容写入文件
   - 告知用户文件保存路径

---

## 技术要点

### DeepSeek 网站元素选择器

| 元素 | 选择器 | 备注 |
|------|--------|------|
| 输入框 | `textarea[placeholder*="问"]` 或 `textarea` | 用于输入问题 |
| 发送按钮 | `button[type="submit"]` 或包含发送图标的 button | disabled 表示回复中/未输入 |
| 回复内容 | `.markdown-body` 或 `.prose` | AI 回复渲染区域 |

### 长文本处理建议

- 单次请求建议 < 10000 字符，超出则分段翻译
- 分段时保持语义完整性（按段落分割，不要在句子中间断开）
- 每段翻译完成后，再翻译下一段，最后合并结果

### 错误处理

- 如果网站未加载成功，重试 3 次
- 如果发送按钮长时间（>60s）不变为 enabled，可能是输入未触发事件，尝试重新输入
- 如果回复超时（>5min），可能是 DeepSeek 服务器繁忙，提示用户稍后重试

---

## 示例

**简单对话：**
```
用户：用 DeepSeek 回答：什么是量子纠缠？
Agent：[调用 skill] → 返回 DeepSeek 的回答
```

**文件翻译：**
```
用户：用 DeepSeek 翻译 ./article.txt 为中文
Agent：
1. 读取 article.txt
2. 打开 DeepSeek 网站
3. 注入翻译请求（JavaScript 方式触发 input 事件）
4. 等待翻译完成
5. 保存到 article_translated.txt
6. 返回：翻译完成，已保存到 ./article_translated.txt
```
