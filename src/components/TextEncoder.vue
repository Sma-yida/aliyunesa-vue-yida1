<script setup lang="ts">
import { ref } from 'vue'

const inputText = ref('')
const outputText = ref('')
const encodeType = ref<'base64' | 'url' | 'unicode' | 'hex' | 'html'>('base64')

const encode = () => {
  if (!inputText.value) {
    outputText.value = ''
    return
  }

  try {
    switch (encodeType.value) {
      case 'base64':
        outputText.value = btoa(unescape(encodeURIComponent(inputText.value)))
        break
      case 'url':
        outputText.value = encodeURIComponent(inputText.value)
        break
      case 'unicode':
        outputText.value = inputText.value
          .split('')
          .map(char => `\\u${char.charCodeAt(0).toString(16).padStart(4, '0')}`)
          .join('')
        break
      case 'hex':
        outputText.value = inputText.value
          .split('')
          .map(char => char.charCodeAt(0).toString(16).padStart(2, '0'))
          .join(' ')
        break
      case 'html':
        const div = document.createElement('div')
        div.textContent = inputText.value
        outputText.value = div.innerHTML
        break
    }
  } catch (e) {
    outputText.value = '编码失败: ' + (e instanceof Error ? e.message : 'Unknown error')
  }
}

const decode = () => {
  if (!outputText.value) {
    inputText.value = ''
    return
  }

  try {
    switch (encodeType.value) {
      case 'base64':
        inputText.value = decodeURIComponent(escape(atob(outputText.value)))
        break
      case 'url':
        inputText.value = decodeURIComponent(outputText.value)
        break
      case 'unicode':
        inputText.value = outputText.value.replace(/\\u([0-9a-fA-F]{4})/g, (_match, hex) => {
          return String.fromCharCode(parseInt(hex, 16))
        })
        break
      case 'hex':
        inputText.value = outputText.value
          .split(' ')
          .filter(hex => hex)
          .map(hex => String.fromCharCode(parseInt(hex, 16)))
          .join('')
        break
      case 'html':
        const div = document.createElement('div')
        div.innerHTML = outputText.value
        inputText.value = div.textContent || ''
        break
    }
  } catch (e) {
    inputText.value = '解码失败: ' + (e instanceof Error ? e.message : 'Unknown error')
  }
}

const swapText = () => {
  const temp = inputText.value
  inputText.value = outputText.value
  outputText.value = temp
}

const copyInput = async () => {
  try {
    await navigator.clipboard.writeText(inputText.value)
    alert('✓ 已复制输入内容')
  } catch (e) {
    alert('复制失败')
  }
}

const copyOutput = async () => {
  try {
    await navigator.clipboard.writeText(outputText.value)
    alert('✓ 已复制输出内容')
  } catch (e) {
    alert('复制失败')
  }
}

const clearAll = () => {
  inputText.value = ''
  outputText.value = ''
}

const loadExample = () => {
  inputText.value = '欢迎使用边缘智能工具集！\nPowered by 阿里云ESA'
  encode()
}
</script>

<template>
  <div class="text-encoder">
    <div class="toolbar">
      <div class="encode-type-selector">
        <label>编码类型：</label>
        <select v-model="encodeType" @change="encode" class="select">
          <option value="base64">Base64</option>
          <option value="url">URL编码</option>
          <option value="unicode">Unicode</option>
          <option value="hex">Hex（十六进制）</option>
          <option value="html">HTML实体</option>
        </select>
      </div>
      <div class="toolbar-buttons">
        <button @click="encode" class="btn btn-primary">编码 →</button>
        <button @click="decode" class="btn">← 解码</button>
        <button @click="swapText" class="btn">⇄ 交换</button>
        <button @click="loadExample" class="btn">示例</button>
        <button @click="clearAll" class="btn btn-danger">清空</button>
      </div>
    </div>

    <div class="editor-container">
      <div class="editor-section">
        <div class="section-header">
          <h4>原始文本</h4>
          <button @click="copyInput" class="icon-btn" title="复制">📋</button>
        </div>
        <textarea
          v-model="inputText"
          class="editor"
          placeholder="在此输入要编码的文本..."
          @input="encode"
          spellcheck="false"
        ></textarea>
        <div class="char-count">{{ inputText.length }} 字符</div>
      </div>

      <div class="editor-section">
        <div class="section-header">
          <h4>编码结果</h4>
          <button @click="copyOutput" class="icon-btn" title="复制">📋</button>
        </div>
        <textarea
          v-model="outputText"
          class="editor output"
          placeholder="编码结果将显示在这里..."
          @input="decode"
          spellcheck="false"
        ></textarea>
        <div class="char-count">{{ outputText.length }} 字符</div>
      </div>
    </div>

    <div class="info-grid">
      <div class="info-card">
        <h4>Base64</h4>
        <p>常用于在文本环境中传输二进制数据，如邮件、HTTP协议等</p>
      </div>
      <div class="info-card">
        <h4>URL编码</h4>
        <p>将特殊字符转换为%XX格式，用于URL参数传递</p>
      </div>
      <div class="info-card">
        <h4>Unicode</h4>
        <p>使用\uXXXX格式表示Unicode字符，用于跨平台文本处理</p>
      </div>
      <div class="info-card">
        <h4>Hex</h4>
        <p>使用十六进制表示字符的ASCII码值</p>
      </div>
      <div class="info-card">
        <h4>HTML实体</h4>
        <p>将HTML特殊字符转换为实体编码，防止XSS攻击</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.text-encoder {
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

.encode-type-selector {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.encode-type-selector label {
  font-weight: 500;
  color: #333;
}

.select {
  padding: 0.75rem 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  background: white;
}

.select:focus {
  outline: none;
  border-color: #667eea;
}

.toolbar-buttons {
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

.editor-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-bottom: 2rem;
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

.icon-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  transition: background 0.2s;
}

.icon-btn:hover {
  background: #f0f0f0;
}

.editor {
  flex: 1;
  min-height: 300px;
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

.char-count {
  font-size: 0.85rem;
  color: #999;
  margin-top: 0.5rem;
  text-align: right;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.info-card {
  background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
  border-radius: 12px;
  padding: 1.5rem;
  border-left: 4px solid #667eea;
}

.info-card h4 {
  margin: 0 0 0.5rem 0;
  color: #667eea;
  font-size: 1.1rem;
}

.info-card p {
  margin: 0;
  color: #555;
  font-size: 0.9rem;
  line-height: 1.5;
}

@media (max-width: 768px) {
  .editor-container {
    grid-template-columns: 1fr;
  }

  .toolbar {
    flex-direction: column;
    align-items: stretch;
  }

  .toolbar-buttons {
    justify-content: center;
  }
}
</style>

