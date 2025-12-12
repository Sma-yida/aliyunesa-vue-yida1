<script setup lang="ts">
import { ref, computed } from 'vue'

const markdownInput = ref(`# 欢迎使用 Markdown 编辑器

这是一个功能强大的 Markdown 编辑器，支持实时预览。

## 功能特性

- ✨ 实时预览
- 📝 语法高亮
- 💾 本地存储
- 📋 一键复制

## 代码示例

\`\`\`javascript
function hello() {
  console.log('Hello, ESA Edge!');
}
\`\`\`

## 表格支持

| 功能 | 状态 | 说明 |
|------|------|------|
| 实时预览 | ✅ | 支持 |
| 语法高亮 | ✅ | 支持 |
| 导出 | 🚧 | 开发中 |

> 提示：本编辑器基于阿里云ESA边缘计算平台构建，享受低延迟的编辑体验！

**加粗文本** 和 *斜体文本*

---

编辑上面的内容来查看实时预览效果！`)

const previewHtml = computed(() => {
  let html = markdownInput.value
  
  // 标题
  html = html.replace(/^### (.*$)/gim, '<h3>$1</h3>')
  html = html.replace(/^## (.*$)/gim, '<h2>$1</h2>')
  html = html.replace(/^# (.*$)/gim, '<h1>$1</h1>')
  
  // 粗体和斜体
  html = html.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
  html = html.replace(/\*(.*?)\*/g, '<em>$1</em>')
  
  // 代码块
  html = html.replace(/```(\w+)?\n([\s\S]*?)```/g, '<pre><code>$2</code></pre>')
  html = html.replace(/`([^`]+)`/g, '<code>$1</code>')
  
  // 链接
  html = html.replace(/\[([^\]]+)\]\(([^)]+)\)/g, '<a href="$2" target="_blank">$1</a>')
  
  // 列表
  html = html.replace(/^\- (.*$)/gim, '<li>$1</li>')
  html = html.replace(/(<li>.*<\/li>)/s, '<ul>$1</ul>')
  html = html.replace(/^\d+\. (.*$)/gim, '<li>$1</li>')
  
  // 引用
  html = html.replace(/^> (.*$)/gim, '<blockquote>$1</blockquote>')
  
  // 水平线
  html = html.replace(/^---$/gim, '<hr>')
  
  // 表格（简单实现）
  html = html.replace(/\|(.+)\|/g, (_match, content) => {
    const cells = content.split('|').map((cell: string) => cell.trim())
    if (cells[0].includes('---')) return '<tr></tr>'
    return '<tr>' + cells.map((cell: string) => `<td>${cell}</td>`).join('') + '</tr>'
  })
  
  // 换行
  html = html.replace(/\n/g, '<br>')
  
  // 清理多余的<br>标签
  html = html.replace(/(<h[1-6]>.*?<\/h[1-6]>)\s*<br>/g, '$1')
  html = html.replace(/(<\/ul>)\s*<br>/g, '$1')
  html = html.replace(/(<\/pre>)\s*<br>/g, '$1')
  html = html.replace(/(<hr>)\s*<br>/g, '$1')
  
  return html
})

const saveToStorage = () => {
  localStorage.setItem('markdown_content', markdownInput.value)
  alert('✓ 已保存到本地存储')
}

const loadFromStorage = () => {
  const saved = localStorage.getItem('markdown_content')
  if (saved) {
    markdownInput.value = saved
    alert('✓ 已从本地存储加载')
  } else {
    alert('本地存储中没有内容')
  }
}

const copyToClipboard = async () => {
  try {
    await navigator.clipboard.writeText(markdownInput.value)
    alert('✓ 已复制到剪贴板')
  } catch (e) {
    alert('复制失败')
  }
}

const clearAll = () => {
  if (confirm('确定要清空所有内容吗？')) {
    markdownInput.value = ''
  }
}

const exportHtml = () => {
  const htmlContent = `
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Exported Markdown</title>
  <style>
    body { max-width: 800px; margin: 40px auto; padding: 20px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; line-height: 1.6; }
    h1 { border-bottom: 2px solid #eee; padding-bottom: 10px; }
    h2 { border-bottom: 1px solid #eee; padding-bottom: 8px; margin-top: 30px; }
    code { background: #f4f4f4; padding: 2px 6px; border-radius: 3px; }
    pre { background: #f4f4f4; padding: 15px; border-radius: 5px; overflow-x: auto; }
    blockquote { border-left: 4px solid #ddd; padding-left: 20px; margin-left: 0; color: #666; }
    table { border-collapse: collapse; width: 100%; }
    th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    th { background: #f4f4f4; }
  </style>
</head>
<body>
  ${previewHtml.value}
</body>
</html>
  `
  const blob = new Blob([htmlContent], { type: 'text/html' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'markdown-export.html'
  a.click()
  URL.revokeObjectURL(url)
}
</script>

<template>
  <div class="markdown-editor">
    <div class="toolbar">
      <button @click="saveToStorage" class="btn">💾 保存</button>
      <button @click="loadFromStorage" class="btn">📂 加载</button>
      <button @click="copyToClipboard" class="btn">📋 复制</button>
      <button @click="exportHtml" class="btn">📄 导出HTML</button>
      <button @click="clearAll" class="btn btn-danger">🗑️ 清空</button>
    </div>

    <div class="editor-container">
      <div class="editor-section">
        <div class="section-header">
          <h4>📝 编辑区</h4>
          <span class="char-count">{{ markdownInput.length }} 字符</span>
        </div>
        <textarea
          v-model="markdownInput"
          class="editor"
          placeholder="在此输入 Markdown 内容..."
          spellcheck="false"
        ></textarea>
      </div>

      <div class="editor-section">
        <div class="section-header">
          <h4>👁️ 预览区</h4>
          <span class="char-count">实时预览</span>
        </div>
        <div class="preview" v-html="previewHtml"></div>
      </div>
    </div>

    <div class="info-box">
      <h4>📖 Markdown 语法速查</h4>
      <div class="syntax-help">
        <div class="syntax-item">
          <code># 标题</code> → <span>一级标题</span>
        </div>
        <div class="syntax-item">
          <code>**粗体**</code> → <strong>粗体</strong>
        </div>
        <div class="syntax-item">
          <code>*斜体*</code> → <em>斜体</em>
        </div>
        <div class="syntax-item">
          <code>`代码`</code> → <code>代码</code>
        </div>
        <div class="syntax-item">
          <code>- 列表</code> → 无序列表
        </div>
        <div class="syntax-item">
          <code>> 引用</code> → 引用块
        </div>
        <div class="syntax-item">
          <code>[链接](url)</code> → 超链接
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.markdown-editor {
  max-width: 1400px;
  margin: 0 auto;
}

.toolbar {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.btn {
  padding: 0.75rem 1.5rem;
  border: 2px solid #e0e0e0;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 500;
  color: #333;
  transition: all 0.2s;
}

.btn:hover {
  border-color: #667eea;
  background: #667eea;
  color: white;
  transform: translateY(-2px);
}

.btn-danger:hover {
  background: #ef4444;
  border-color: #ef4444;
}

.editor-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 1rem;
}

.editor-section {
  display: flex;
  flex-direction: column;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
}

.section-header h4 {
  margin: 0;
  color: #333;
  font-size: 1.1rem;
}

.char-count {
  font-size: 0.85rem;
  color: #999;
}

.editor {
  flex: 1;
  min-height: 500px;
  padding: 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  font-size: 0.95rem;
  line-height: 1.6;
  resize: vertical;
  background: #fafafa;
}

.editor:focus {
  outline: none;
  border-color: #667eea;
  background: white;
}

.preview {
  flex: 1;
  min-height: 500px;
  padding: 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  background: white;
  overflow-y: auto;
  line-height: 1.6;
}

.preview :deep(h1) {
  font-size: 2em;
  border-bottom: 2px solid #eee;
  padding-bottom: 10px;
  margin-top: 0;
}

.preview :deep(h2) {
  font-size: 1.5em;
  border-bottom: 1px solid #eee;
  padding-bottom: 8px;
  margin-top: 30px;
}

.preview :deep(h3) {
  font-size: 1.2em;
  margin-top: 25px;
}

.preview :deep(code) {
  background: #f4f4f4;
  padding: 2px 6px;
  border-radius: 3px;
  font-family: 'Consolas', monospace;
}

.preview :deep(pre) {
  background: #f4f4f4;
  padding: 15px;
  border-radius: 5px;
  overflow-x: auto;
}

.preview :deep(pre code) {
  background: none;
  padding: 0;
}

.preview :deep(blockquote) {
  border-left: 4px solid #ddd;
  padding-left: 20px;
  margin-left: 0;
  color: #666;
  font-style: italic;
}

.preview :deep(ul) {
  padding-left: 20px;
}

.preview :deep(li) {
  margin: 0.5rem 0;
}

.preview :deep(table) {
  border-collapse: collapse;
  width: 100%;
  margin: 1rem 0;
}

.preview :deep(th),
.preview :deep(td) {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: left;
}

.preview :deep(th) {
  background: #f4f4f4;
  font-weight: 600;
}

.preview :deep(hr) {
  border: none;
  border-top: 2px solid #eee;
  margin: 20px 0;
}

.preview :deep(a) {
  color: #667eea;
  text-decoration: none;
}

.preview :deep(a:hover) {
  text-decoration: underline;
}

.info-box {
  background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
  border-radius: 12px;
  padding: 1.5rem;
  border-left: 4px solid #667eea;
}

.info-box h4 {
  margin: 0 0 1rem 0;
  color: #333;
}

.syntax-help {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

.syntax-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem;
  background: white;
  border-radius: 6px;
}

.syntax-item code {
  background: #f4f4f4;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-family: 'Consolas', monospace;
  font-size: 0.9rem;
}

.syntax-item span {
  color: #666;
}

@media (max-width: 1024px) {
  .editor-container {
    grid-template-columns: 1fr;
  }

  .preview {
    min-height: 400px;
  }
}
</style>

