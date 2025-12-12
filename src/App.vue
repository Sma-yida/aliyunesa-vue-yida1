<script setup lang="ts">
import { ref } from 'vue'
import EdgeInfo from './components/EdgeInfo.vue'
import JsonFormatter from './components/JsonFormatter.vue'
import MarkdownEditor from './components/MarkdownEditor.vue'
import TextEncoder from './components/TextEncoder.vue'
import StorageManager from './components/StorageManager.vue'
import PerformanceMonitor from './components/PerformanceMonitor.vue'

type Tool = 'home' | 'edge' | 'json' | 'markdown' | 'encoder' | 'storage' | 'performance'

const activeTool = ref<Tool>('home')

const tools = [
  { id: 'edge' as Tool, name: '边缘节点检测', icon: '🌐', desc: '检测边缘节点信息和网络性能' },
  { id: 'json' as Tool, name: 'JSON格式化', icon: '📋', desc: 'JSON格式化、验证和压缩工具' },
  { id: 'markdown' as Tool, name: 'Markdown编辑器', icon: '✍️', desc: '实时Markdown编辑和预览' },
  { id: 'encoder' as Tool, name: '编码解码', icon: '🔐', desc: 'Base64、URL、Unicode等编码工具' },
  { id: 'storage' as Tool, name: '存储管理', icon: '💾', desc: '本地存储和边缘存储管理' },
  { id: 'performance' as Tool, name: '性能监控', icon: '⚡', desc: '实时性能指标监控' }
]

const selectTool = (tool: Tool) => {
  activeTool.value = tool
}
</script>

<template>
  <div class="app">
    <header class="header">
      <div class="header-content">
        <h1 class="title">
          <span class="icon">⚡</span>
          边缘智能工具集
          <span class="subtitle">ESA Edge Toolbox</span>
        </h1>
        <p class="tagline">基于阿里云ESA边缘计算平台的实用工具集合</p>
      </div>
    </header>

    <nav class="nav" v-if="activeTool === 'home'">
      <div class="tool-grid">
        <div
          v-for="tool in tools"
          :key="tool.id"
          class="tool-card"
          @click="selectTool(tool.id)"
        >
          <div class="tool-icon">{{ tool.icon }}</div>
          <h3 class="tool-name">{{ tool.name }}</h3>
          <p class="tool-desc">{{ tool.desc }}</p>
        </div>
      </div>
    </nav>

    <main class="main-content">
      <div class="tool-header" v-if="activeTool !== 'home'">
        <button class="back-btn" @click="activeTool = 'home'">← 返回首页</button>
        <h2>{{ tools.find(t => t.id === activeTool)?.name }}</h2>
      </div>

      <div class="tool-container">
        <EdgeInfo v-if="activeTool === 'edge'" />
        <JsonFormatter v-if="activeTool === 'json'" />
        <MarkdownEditor v-if="activeTool === 'markdown'" />
        <TextEncoder v-if="activeTool === 'encoder'" />
        <StorageManager v-if="activeTool === 'storage'" />
        <PerformanceMonitor v-if="activeTool === 'performance'" />
      </div>
    </main>

    <footer class="footer">
      <p>本项目由阿里云ESA提供加速、计算和保护</p>
      <p class="footer-links">
        <a href="https://www.aliyun.com/product/esa" target="_blank">阿里云ESA</a>
        <span>|</span>
        <a href="https://github.com/Sma-yida/aliyunesa-vue-yida1" target="_blank">GitHub</a>
      </p>
    </footer>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.header {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  padding: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  text-align: center;
}

.title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #333;
  margin: 0 0 0.5rem 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.icon {
  font-size: 2.5rem;
}

.subtitle {
  font-size: 1rem;
  color: #666;
  font-weight: 400;
  margin-left: 0.5rem;
}

.tagline {
  color: #666;
  margin: 0;
  font-size: 1rem;
}

.nav {
  flex: 1;
  padding: 3rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.tool-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  padding: 2rem 0;
}

.tool-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 16px;
  padding: 2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
}

.tool-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.15);
  background: rgba(255, 255, 255, 1);
}

.tool-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.tool-name {
  font-size: 1.5rem;
  color: #333;
  margin: 0 0 0.5rem 0;
}

.tool-desc {
  color: #666;
  margin: 0;
  font-size: 0.95rem;
}

.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.tool-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.back-btn {
  background: rgba(255, 255, 255, 0.95);
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 500;
  color: #333;
  transition: all 0.2s;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.back-btn:hover {
  background: rgba(255, 255, 255, 1);
  transform: translateX(-4px);
}

.tool-header h2 {
  color: white;
  font-size: 2rem;
  margin: 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.tool-container {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  min-height: 400px;
}

.footer {
  background: rgba(255, 255, 255, 0.95);
  padding: 2rem;
  text-align: center;
  margin-top: auto;
  box-shadow: 0 -4px 6px rgba(0, 0, 0, 0.1);
}

.footer p {
  margin: 0.5rem 0;
  color: #333;
}

.footer-links {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-top: 1rem;
}

.footer-links a {
  color: #667eea;
  text-decoration: none;
  font-weight: 500;
}

.footer-links a:hover {
  text-decoration: underline;
}

.footer-links span {
  color: #ccc;
}

@media (max-width: 768px) {
  .title {
    font-size: 1.8rem;
  }

  .tool-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .tool-card {
    padding: 1.5rem;
  }
}
</style>
