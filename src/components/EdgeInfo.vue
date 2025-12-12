<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface EdgeInfo {
  location: string
  ip: string
  latency: number
  cdn: string
  region: string
}

const edgeInfo = ref<EdgeInfo>({
  location: '检测中...',
  ip: '检测中...',
  latency: 0,
  cdn: '检测中...',
  region: '检测中...'
})

const isLoading = ref(true)

const detectEdgeInfo = async () => {
  isLoading.value = true
  
  try {
    // 检测IP和位置信息
    const ipResponse = await fetch('https://api.ipify.org?format=json')
    const ipData = await ipResponse.json()
    edgeInfo.value.ip = ipData.ip

    // 模拟边缘节点检测（实际应用中可以通过ESA API获取）
    const startTime = performance.now()
    await fetch(window.location.href, { cache: 'no-cache' })
    const latency = Math.round(performance.now() - startTime)
    edgeInfo.value.latency = latency

    // 检测CDN和区域（基于延迟估算）
    if (latency < 50) {
      edgeInfo.value.region = '边缘节点 - 本地'
      edgeInfo.value.cdn = 'ESA边缘加速'
      edgeInfo.value.location = '就近边缘节点'
    } else if (latency < 100) {
      edgeInfo.value.region = '边缘节点 - 邻近区域'
      edgeInfo.value.cdn = 'ESA边缘加速'
      edgeInfo.value.location = '区域边缘节点'
    } else {
      edgeInfo.value.region = '边缘节点 - 远端'
      edgeInfo.value.cdn = 'ESA边缘加速'
      edgeInfo.value.location = '边缘网络节点'
    }

    // 尝试获取更详细的地理位置信息
    try {
      const geoResponse = await fetch(`https://ipapi.co/${ipData.ip}/json/`)
      const geoData = await geoResponse.json()
      if (geoData.city) {
        edgeInfo.value.location = `${geoData.city}, ${geoData.country_name || ''}`
      }
    } catch (e) {
      // 忽略地理位置API错误
    }
  } catch (error) {
    console.error('检测失败:', error)
    edgeInfo.value.location = '检测失败'
    edgeInfo.value.ip = '无法获取'
    edgeInfo.value.latency = 0
    edgeInfo.value.cdn = '检测失败'
    edgeInfo.value.region = '未知'
  } finally {
    isLoading.value = false
  }
}

const getLatencyColor = (latency: number) => {
  if (latency < 50) return '#10b981'
  if (latency < 100) return '#f59e0b'
  return '#ef4444'
}

onMounted(() => {
  detectEdgeInfo()
})
</script>

<template>
  <div class="edge-info">
    <div class="info-header">
      <h3>🌐 边缘节点信息</h3>
      <button @click="detectEdgeInfo" class="refresh-btn" :disabled="isLoading">
        {{ isLoading ? '检测中...' : '🔄 重新检测' }}
      </button>
    </div>

    <div class="info-grid">
      <div class="info-card">
        <div class="info-label">客户端IP</div>
        <div class="info-value">{{ edgeInfo.ip }}</div>
      </div>

      <div class="info-card">
        <div class="info-label">网络延迟</div>
        <div class="info-value" :style="{ color: getLatencyColor(edgeInfo.latency) }">
          {{ edgeInfo.latency }}ms
        </div>
        <div class="info-desc">
          <span v-if="edgeInfo.latency < 50">优秀</span>
          <span v-else-if="edgeInfo.latency < 100">良好</span>
          <span v-else>一般</span>
        </div>
      </div>

      <div class="info-card">
        <div class="info-label">边缘加速</div>
        <div class="info-value">{{ edgeInfo.cdn }}</div>
      </div>

      <div class="info-card">
        <div class="info-label">服务区域</div>
        <div class="info-value">{{ edgeInfo.region }}</div>
      </div>

      <div class="info-card full-width">
        <div class="info-label">节点位置</div>
        <div class="info-value">{{ edgeInfo.location }}</div>
      </div>
    </div>

    <div class="feature-info">
      <h4>✨ ESA边缘计算优势</h4>
      <ul>
        <li>⚡ <strong>低延迟：</strong>通过边缘节点就近提供服务，大幅降低网络延迟</li>
        <li>🌍 <strong>全球加速：</strong>分布式边缘节点覆盖全球，提供统一优质体验</li>
        <li>🛡️ <strong>安全防护：</strong>内置DDoS防护、WAF等安全能力</li>
        <li>💪 <strong>高可用：</strong>边缘节点冗余部署，保证服务稳定性</li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.edge-info {
  max-width: 900px;
  margin: 0 auto;
}

.info-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.info-header h3 {
  margin: 0;
  font-size: 1.5rem;
  color: #333;
}

.refresh-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 500;
  transition: transform 0.2s;
}

.refresh-btn:hover:not(:disabled) {
  transform: scale(1.05);
}

.refresh-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.info-card {
  background: linear-gradient(135deg, #f6f8fb 0%, #e9ecef 100%);
  border-radius: 12px;
  padding: 1.5rem;
  border: 2px solid #e0e0e0;
  transition: all 0.3s;
}

.info-card:hover {
  border-color: #667eea;
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(102, 126, 234, 0.2);
}

.info-card.full-width {
  grid-column: 1 / -1;
}

.info-label {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.info-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #333;
  margin-bottom: 0.25rem;
}

.info-desc {
  font-size: 0.85rem;
  color: #999;
}

.feature-info {
  background: linear-gradient(135deg, #667eea15 0%, #764ba215 100%);
  border-radius: 12px;
  padding: 2rem;
  border-left: 4px solid #667eea;
}

.feature-info h4 {
  margin: 0 0 1rem 0;
  color: #333;
  font-size: 1.2rem;
}

.feature-info ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.feature-info li {
  padding: 0.75rem 0;
  color: #555;
  line-height: 1.6;
  border-bottom: 1px solid rgba(102, 126, 234, 0.1);
}

.feature-info li:last-child {
  border-bottom: none;
}

.feature-info strong {
  color: #667eea;
}

@media (max-width: 768px) {
  .info-header {
    flex-direction: column;
    gap: 1rem;
    align-items: flex-start;
  }

  .info-grid {
    grid-template-columns: 1fr;
  }
}
</style>

