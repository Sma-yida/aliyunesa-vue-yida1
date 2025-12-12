<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

interface PerformanceMetrics {
  memory: {
    used: number
    total: number
    limit: number
  }
  timing: {
    domContentLoaded: number
    loadComplete: number
    firstPaint: number
    firstContentfulPaint: number
  }
  network: {
    type: string
    effectiveType: string
    downlink: number
    rtt: number
  }
  fps: number
  timestamp: number
}

const metrics = ref<PerformanceMetrics>({
  memory: { used: 0, total: 0, limit: 0 },
  timing: {
    domContentLoaded: 0,
    loadComplete: 0,
    firstPaint: 0,
    firstContentfulPaint: 0
  },
  network: {
    type: 'unknown',
    effectiveType: 'unknown',
    downlink: 0,
    rtt: 0
  },
  fps: 0,
  timestamp: Date.now()
})

const isMonitoring = ref(false)
const frameCount = ref(0)
let lastTime = performance.now()
let animationFrameId: number | null = null

const updateMetrics = () => {
  // 内存信息（Chrome/Edge支持）
  if ('memory' in performance) {
    const mem = (performance as any).memory
    metrics.value.memory = {
      used: mem.usedJSHeapSize,
      total: mem.totalJSHeapSize,
      limit: mem.jsHeapSizeLimit
    }
  }

  // 页面加载时间
  const perfData = performance.timing
  metrics.value.timing = {
    domContentLoaded: perfData.domContentLoadedEventEnd - perfData.navigationStart,
    loadComplete: perfData.loadEventEnd - perfData.navigationStart,
    firstPaint: 0,
    firstContentfulPaint: 0
  }

  // First Paint & First Contentful Paint
  const paintEntries = performance.getEntriesByType('paint')
  paintEntries.forEach((entry: PerformanceEntry) => {
    if (entry.name === 'first-paint') {
      metrics.value.timing.firstPaint = Math.round(entry.startTime)
    } else if (entry.name === 'first-contentful-paint') {
      metrics.value.timing.firstContentfulPaint = Math.round(entry.startTime)
    }
  })

  // 网络信息
  if ('connection' in navigator) {
    const conn = (navigator as any).connection || (navigator as any).mozConnection || (navigator as any).webkitConnection
    if (conn) {
      metrics.value.network = {
        type: conn.type || 'unknown',
        effectiveType: conn.effectiveType || 'unknown',
        downlink: conn.downlink || 0,
        rtt: conn.rtt || 0
      }
    }
  }

  metrics.value.timestamp = Date.now()
}

const calculateFPS = () => {
  frameCount.value++
  const currentTime = performance.now()
  const elapsed = currentTime - lastTime

  if (elapsed >= 1000) {
    metrics.value.fps = Math.round((frameCount.value * 1000) / elapsed)
    frameCount.value = 0
    lastTime = currentTime
  }

  if (isMonitoring.value) {
    animationFrameId = requestAnimationFrame(calculateFPS)
  }
}

const startMonitoring = () => {
  if (isMonitoring.value) return
  isMonitoring.value = true
  frameCount.value = 0
  lastTime = performance.now()
  animationFrameId = requestAnimationFrame(calculateFPS)
  updateMetrics()
}

const stopMonitoring = () => {
  isMonitoring.value = false
  if (animationFrameId !== null) {
    cancelAnimationFrame(animationFrameId)
    animationFrameId = null
  }
}

const formatBytes = (bytes: number) => {
  if (bytes === 0) return '0 B'
  const k = 1024
  const sizes = ['B', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return Math.round((bytes / Math.pow(k, i)) * 100) / 100 + ' ' + sizes[i]
}

const formatTime = (ms: number) => {
  if (ms < 1000) return ms + 'ms'
  return (ms / 1000).toFixed(2) + 's'
}

const getPerformanceColor = (fps: number) => {
  if (fps >= 55) return '#10b981'
  if (fps >= 30) return '#f59e0b'
  return '#ef4444'
}

const testPerformance = () => {
  const startTime = performance.now()
  
  // 执行一些计算密集型任务来测试性能
  let result = 0
  for (let i = 0; i < 10000000; i++) {
    result += Math.sqrt(i)
  }
  
  const endTime = performance.now()
  const duration = endTime - startTime
  
  alert(`性能测试完成！\n计算耗时: ${duration.toFixed(2)}ms\n结果: ${result.toFixed(2)}`)
}

onMounted(() => {
  updateMetrics()
  const interval = setInterval(updateMetrics, 2000)
  
  onUnmounted(() => {
    clearInterval(interval)
    stopMonitoring()
  })
})

onUnmounted(() => {
  stopMonitoring()
})
</script>

<template>
  <div class="performance-monitor">
    <div class="monitor-header">
      <h3>⚡ 性能监控</h3>
      <div class="monitor-controls">
        <button
          @click="isMonitoring ? stopMonitoring() : startMonitoring()"
          :class="['btn', isMonitoring ? 'btn-danger' : 'btn-primary']"
        >
          {{ isMonitoring ? '⏸️ 停止监控' : '▶️ 开始监控' }}
        </button>
        <button @click="updateMetrics" class="btn">🔄 刷新</button>
        <button @click="testPerformance" class="btn">🧪 性能测试</button>
      </div>
    </div>

    <div class="metrics-grid">
      <!-- FPS -->
      <div class="metric-card">
        <div class="metric-label">FPS (帧率)</div>
        <div class="metric-value" :style="{ color: getPerformanceColor(metrics.fps) }">
          {{ metrics.fps }}
        </div>
        <div class="metric-desc">
          <span v-if="metrics.fps >= 55">优秀</span>
          <span v-else-if="metrics.fps >= 30">良好</span>
          <span v-else>需要优化</span>
        </div>
      </div>

      <!-- 内存使用 -->
      <div class="metric-card">
        <div class="metric-label">内存使用</div>
        <div class="metric-value">{{ formatBytes(metrics.memory.used) }}</div>
        <div class="metric-progress">
          <div
            class="progress-bar"
            :style="{
              width: metrics.memory.limit ? `${(metrics.memory.used / metrics.memory.limit) * 100}%` : '0%',
              backgroundColor: metrics.memory.used / metrics.memory.limit > 0.8 ? '#ef4444' : '#667eea'
            }"
          ></div>
        </div>
        <div class="metric-desc">
          总计: {{ formatBytes(metrics.memory.total) }} / 限制: {{ formatBytes(metrics.memory.limit) }}
        </div>
      </div>

      <!-- 网络信息 -->
      <div class="metric-card">
        <div class="metric-label">网络类型</div>
        <div class="metric-value">{{ metrics.network.effectiveType.toUpperCase() }}</div>
        <div class="metric-desc">
          下载速度: {{ metrics.network.downlink }} Mbps<br>
          RTT: {{ metrics.network.rtt }} ms
        </div>
      </div>

      <!-- DOM加载 -->
      <div class="metric-card">
        <div class="metric-label">DOM加载</div>
        <div class="metric-value">{{ formatTime(metrics.timing.domContentLoaded) }}</div>
        <div class="metric-desc">DOM内容加载完成时间</div>
      </div>

      <!-- 页面完全加载 -->
      <div class="metric-card">
        <div class="metric-label">页面加载</div>
        <div class="metric-value">{{ formatTime(metrics.timing.loadComplete) }}</div>
        <div class="metric-desc">页面完全加载时间</div>
      </div>

      <!-- First Paint -->
      <div class="metric-card">
        <div class="metric-label">First Paint</div>
        <div class="metric-value">{{ formatTime(metrics.timing.firstPaint) }}</div>
        <div class="metric-desc">首次绘制时间</div>
      </div>

      <!-- First Contentful Paint -->
      <div class="metric-card">
        <div class="metric-label">FCP</div>
        <div class="metric-value">{{ formatTime(metrics.timing.firstContentfulPaint) }}</div>
        <div class="metric-desc">首次内容绘制时间</div>
      </div>
    </div>

    <div class="performance-tips">
      <h4>💡 性能优化建议</h4>
      <ul>
        <li>FPS低于30时，检查是否有大量DOM操作或复杂动画</li>
        <li>内存使用超过80%时，检查是否存在内存泄漏</li>
        <li>使用边缘缓存可以减少页面加载时间</li>
        <li>启用边缘函数可以降低服务器响应时间</li>
        <li>优化图片和资源大小可以提升网络性能</li>
        <li>使用CDN加速可以显著改善用户体验</li>
      </ul>
    </div>

    <div class="edge-benefits">
      <h4>🚀 ESA边缘计算优势</h4>
      <div class="benefits-grid">
        <div class="benefit-item">
          <div class="benefit-icon">⚡</div>
          <h5>低延迟</h5>
          <p>边缘节点就近处理，减少网络往返时间</p>
        </div>
        <div class="benefit-item">
          <div class="benefit-icon">💾</div>
          <h5>边缘缓存</h5>
          <p>静态资源缓存在边缘，提升加载速度</p>
        </div>
        <div class="benefit-item">
          <div class="benefit-icon">🌍</div>
          <h5>全球加速</h5>
          <p>分布式边缘节点，全球用户统一体验</p>
        </div>
        <div class="benefit-item">
          <div class="benefit-icon">🛡️</div>
          <h5>安全防护</h5>
          <p>内置DDoS防护和WAF，保障应用安全</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.performance-monitor {
  max-width: 1200px;
  margin: 0 auto;
}

.monitor-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.monitor-header h3 {
  margin: 0;
  font-size: 1.5rem;
  color: #333;
}

.monitor-controls {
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

.btn-danger {
  background: #ef4444;
  color: white;
  border-color: transparent;
}

.btn-danger:hover {
  background: #dc2626;
}

.metrics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.metric-card {
  background: linear-gradient(135deg, #f6f8fb 0%, #e9ecef 100%);
  border-radius: 12px;
  padding: 1.5rem;
  border: 2px solid #e0e0e0;
  transition: all 0.3s;
}

.metric-card:hover {
  border-color: #667eea;
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(102, 126, 234, 0.2);
}

.metric-label {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 0.75rem;
  font-weight: 500;
}

.metric-value {
  font-size: 2rem;
  font-weight: 700;
  color: #333;
  margin-bottom: 0.5rem;
}

.metric-desc {
  font-size: 0.85rem;
  color: #999;
  line-height: 1.5;
}

.metric-progress {
  height: 8px;
  background: #e0e0e0;
  border-radius: 4px;
  overflow: hidden;
  margin: 0.5rem 0;
}

.progress-bar {
  height: 100%;
  background: #667eea;
  transition: width 0.3s;
  border-radius: 4px;
}

.performance-tips,
.edge-benefits {
  background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
  border-radius: 12px;
  padding: 2rem;
  border-left: 4px solid #667eea;
  margin-bottom: 2rem;
}

.performance-tips h4,
.edge-benefits h4 {
  margin: 0 0 1.5rem 0;
  color: #333;
  font-size: 1.2rem;
}

.performance-tips ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.performance-tips li {
  padding: 0.75rem 0;
  color: #555;
  line-height: 1.6;
  border-bottom: 1px solid rgba(102, 126, 234, 0.1);
}

.performance-tips li:last-child {
  border-bottom: none;
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
}

.benefit-item {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  text-align: center;
  transition: transform 0.2s;
}

.benefit-item:hover {
  transform: translateY(-4px);
}

.benefit-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.benefit-item h5 {
  margin: 0 0 0.5rem 0;
  color: #333;
  font-size: 1.1rem;
}

.benefit-item p {
  margin: 0;
  color: #666;
  font-size: 0.9rem;
  line-height: 1.5;
}

@media (max-width: 768px) {
  .monitor-header {
    flex-direction: column;
    align-items: stretch;
  }

  .monitor-controls {
    justify-content: center;
  }

  .metrics-grid {
    grid-template-columns: 1fr;
  }
}
</style>

