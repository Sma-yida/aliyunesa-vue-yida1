<script setup lang="ts">
import { ref, computed } from 'vue'

const jsonInput = ref('')
const error = ref('')
const indentSize = ref(2)

const formattedJson = computed(() => {
  if (!jsonInput.value.trim()) return ''
  
  try {
    const parsed = JSON.parse(jsonInput.value)
    return JSON.stringify(parsed, null, indentSize.value)
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Invalid JSON'
    return ''
  }
})

const formatJson = () => {
  error.value = ''
  if (!jsonInput.value.trim()) {
    error.value = '请输入JSON内容'
    return
  }
  
  try {
    const parsed = JSON.parse(jsonInput.value)
    jsonInput.value = JSON.stringify(parsed, null, indentSize.value)
    error.value = ''
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Invalid JSON'
  }
}

const compressJson = () => {
  error.value = ''
  try {
    const parsed = JSON.parse(jsonInput.value)
    jsonInput.value = JSON.stringify(parsed)
    error.value = ''
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Invalid JSON'
  }
}

const validateJson = () => {
  error.value = ''
  if (!jsonInput.value.trim()) {
    error.value = '请输入JSON内容'
    return
  }
  
  try {
    JSON.parse(jsonInput.value)
    error.value = '✓ JSON格式正确'
    setTimeout(() => {
      if (error.value === '✓ JSON格式正确') {
        error.value = ''
      }
    }, 2000)
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Invalid JSON'
  }
}

const copyToClipboard = async () => {
  try {
    await navigator.clipboard.writeText(formattedJson.value || jsonInput.value)
    error.value = '✓ 已复制到剪贴板'
    setTimeout(() => {
      if (error.value === '✓ 已复制到剪贴板') {
        error.value = ''
      }
    }, 2000)
  } catch (e) {
    error.value = '复制失败'
  }
}

const clearAll = () => {
  jsonInput.value = ''
  error.value = ''
}

const loadExample = () => {
  jsonInput.value = JSON.stringify({
    name: '边缘智能工具集',
    version: '1.0.0',
    features: [
      '边缘节点检测',
      'JSON格式化',
      'Markdown编辑',
      '编码解码',
      '存储管理',
      '性能监控'
    ],
    poweredBy: '阿里云ESA',
    author: {
      name: 'ESA开发者',
      email: 'dev@aliyun.com'
    },
    metadata: {
      createdAt: new Date().toISOString(),
      tags: ['edge', 'toolbox', 'esa']
    }
  }, null, 2)
  error.value = ''
}
</script>

<template>
  <div class="json-formatter">
    <div class="toolbar">
      <div class="toolbar-left">
        <button @click="formatJson" class="btn btn-primary">格式化</button>
        <button @click="compressJson" class="btn">压缩</button>
        <button @click="validateJson" class="btn">验证</button>
        <button @click="copyToClipboard" class="btn">复制</button>
        <button @click="loadExample" class="btn">示例</button>
        <button @click="clearAll" class="btn btn-danger">清空</button>
      </div>
      <div class="toolbar-right">
        <label>
          缩进：
          <select v-model.number="indentSize" class="select">
            <option :value="2">2 空格</option>
            <option :value="4">4 空格</option>
            <option :value="8">8 空格</option>
          </select>
        </label>
      </div>
    </div>

    <div class="editor-container">
      <div class="editor-section">
        <div class="section-header">
          <h4>输入 JSON</h4>
          <span class="char-count">{{ jsonInput.length }} 字符</span>
        </div>
        <textarea
          v-model="jsonInput"
          class="editor"
          placeholder='请输入JSON内容，例如：{"name": "value"}'
          spellcheck="false"
        ></textarea>
      </div>

      <div class="editor-section">
        <div class="section-header">
          <h4>格式化结果</h4>
          <span class="char-count">{{ formattedJson.length }} 字符</span>
        </div>
        <textarea
          :value="formattedJson"
          class="editor output"
          readonly
          placeholder="格式化后的JSON将显示在这里"
          spellcheck="false"
        ></textarea>
      </div>
    </div>

    <div v-if="error" class="error-message" :class="{ success: error.startsWith('✓') }">
      {{ error }}
    </div>

    <div class="info-box">
      <h4>💡 使用提示</h4>
      <ul>
        <li>支持标准JSON格式的格式化和验证</li>
        <li>可自定义缩进空格数（2/4/8）</li>
        <li>支持压缩JSON（去除所有空白）</li>
        <li>一键复制格式化结果到剪贴板</li>
        <li>自动检测JSON语法错误</li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.json-formatter {
  max-width: 1200px;
  margin: 0 auto;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.toolbar-left {
  display: flex;
  gap: 0.5rem;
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

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: transparent;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.btn-danger:hover {
  background: #ef4444;
  border-color: #ef4444;
  color: white;
}

.select {
  padding: 0.5rem;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
  font-size: 0.95rem;
  cursor: pointer;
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
  min-height: 400px;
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

.editor.output {
  background: #f6f8fb;
}

.error-message {
  padding: 1rem;
  background: #fee;
  border: 2px solid #fcc;
  border-radius: 8px;
  color: #c33;
  margin-bottom: 1rem;
  font-weight: 500;
}

.error-message.success {
  background: #efe;
  border-color: #cfc;
  color: #3c3;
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

.info-box ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.info-box li {
  padding: 0.5rem 0;
  color: #555;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .editor-container {
    grid-template-columns: 1fr;
  }

  .toolbar {
    flex-direction: column;
    align-items: stretch;
  }

  .toolbar-left {
    justify-content: center;
  }
}
</style>

