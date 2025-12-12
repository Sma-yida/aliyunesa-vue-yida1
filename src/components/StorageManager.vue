<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface StorageItem {
  key: string
  value: string
  size: number
  type: 'localStorage' | 'sessionStorage' | 'cookie'
}

const storageItems = ref<StorageItem[]>([])
const filterType = ref<'all' | 'localStorage' | 'sessionStorage' | 'cookie'>('all')
const newKey = ref('')
const newValue = ref('')
const selectedStorage = ref<'localStorage' | 'sessionStorage'>('localStorage')

const loadStorageItems = () => {
  storageItems.value = []

  // LocalStorage
  if (filterType.value === 'all' || filterType.value === 'localStorage') {
    for (let i = 0; i < localStorage.length; i++) {
      const key = localStorage.key(i)
      if (key) {
        const value = localStorage.getItem(key) || ''
        storageItems.value.push({
          key,
          value,
          size: new Blob([value]).size,
          type: 'localStorage'
        })
      }
    }
  }

  // SessionStorage
  if (filterType.value === 'all' || filterType.value === 'sessionStorage') {
    for (let i = 0; i < sessionStorage.length; i++) {
      const key = sessionStorage.key(i)
      if (key) {
        const value = sessionStorage.getItem(key) || ''
        storageItems.value.push({
          key,
          value,
          size: new Blob([value]).size,
          type: 'sessionStorage'
        })
      }
    }
  }

  // Cookies
  if (filterType.value === 'all' || filterType.value === 'cookie') {
    document.cookie.split(';').forEach(cookie => {
      const [key, ...valueParts] = cookie.trim().split('=')
      if (key) {
        const value = valueParts.join('=')
        storageItems.value.push({
          key,
          value: decodeURIComponent(value),
          size: new Blob([value]).size,
          type: 'cookie'
        })
      }
    })
  }
}

const formatSize = (bytes: number) => {
  if (bytes < 1024) return bytes + ' B'
  if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(2) + ' KB'
  return (bytes / (1024 * 1024)).toFixed(2) + ' MB'
}

const getTotalSize = () => {
  return storageItems.value.reduce((sum, item) => sum + item.size, 0)
}

const addItem = () => {
  if (!newKey.value.trim()) {
    alert('请输入键名')
    return
  }

  try {
    if (selectedStorage.value === 'localStorage') {
      localStorage.setItem(newKey.value, newValue.value)
    } else {
      sessionStorage.setItem(newKey.value, newValue.value)
    }
    newKey.value = ''
    newValue.value = ''
    loadStorageItems()
    alert('✓ 添加成功')
  } catch (e) {
    alert('添加失败: ' + (e instanceof Error ? e.message : 'Unknown error'))
  }
}

const deleteItem = (item: StorageItem) => {
  if (!confirm(`确定要删除 "${item.key}" 吗？`)) return

  try {
    if (item.type === 'localStorage') {
      localStorage.removeItem(item.key)
    } else if (item.type === 'sessionStorage') {
      sessionStorage.removeItem(item.key)
    } else if (item.type === 'cookie') {
      document.cookie = `${item.key}=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;`
    }
    loadStorageItems()
    alert('✓ 删除成功')
  } catch (e) {
    alert('删除失败')
  }
}

const clearStorage = (type: 'localStorage' | 'sessionStorage') => {
  if (!confirm(`确定要清空所有 ${type} 数据吗？此操作不可恢复！`)) return

  try {
    if (type === 'localStorage') {
      localStorage.clear()
    } else {
      sessionStorage.clear()
    }
    loadStorageItems()
    alert('✓ 清空成功')
  } catch (e) {
    alert('清空失败')
  }
}

const editItem = (item: StorageItem) => {
  const newValue = prompt(`编辑 "${item.key}" 的值:`, item.value)
  if (newValue === null) return

  try {
    if (item.type === 'localStorage') {
      localStorage.setItem(item.key, newValue)
    } else if (item.type === 'sessionStorage') {
      sessionStorage.setItem(item.key, newValue)
    }
    loadStorageItems()
    alert('✓ 更新成功')
  } catch (e) {
    alert('更新失败')
  }
}

const exportData = () => {
  const data = {
    localStorage: {} as Record<string, string>,
    sessionStorage: {} as Record<string, string>,
    timestamp: new Date().toISOString()
  }

  for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i)
    if (key) {
      data.localStorage[key] = localStorage.getItem(key) || ''
    }
  }

  for (let i = 0; i < sessionStorage.length; i++) {
    const key = sessionStorage.key(i)
    if (key) {
      data.sessionStorage[key] = sessionStorage.getItem(key) || ''
    }
  }

  const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `storage-export-${Date.now()}.json`
  a.click()
  URL.revokeObjectURL(url)
}

onMounted(() => {
  loadStorageItems()
})
</script>

<template>
  <div class="storage-manager">
    <div class="stats-bar">
      <div class="stat-card">
        <div class="stat-label">总项目数</div>
        <div class="stat-value">{{ storageItems.length }}</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">总大小</div>
        <div class="stat-value">{{ formatSize(getTotalSize()) }}</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">LocalStorage</div>
        <div class="stat-value">{{ storageItems.filter(i => i.type === 'localStorage').length }}</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">SessionStorage</div>
        <div class="stat-value">{{ storageItems.filter(i => i.type === 'sessionStorage').length }}</div>
      </div>
    </div>

    <div class="toolbar">
      <div class="toolbar-left">
        <select v-model="filterType" @change="loadStorageItems" class="select">
          <option value="all">全部类型</option>
          <option value="localStorage">LocalStorage</option>
          <option value="sessionStorage">SessionStorage</option>
          <option value="cookie">Cookies</option>
        </select>
        <button @click="loadStorageItems" class="btn">🔄 刷新</button>
        <button @click="exportData" class="btn">📥 导出数据</button>
      </div>
      <div class="toolbar-right">
        <button @click="clearStorage('localStorage')" class="btn btn-danger">清空 LocalStorage</button>
        <button @click="clearStorage('sessionStorage')" class="btn btn-danger">清空 SessionStorage</button>
      </div>
    </div>

    <div class="add-section">
      <h4>添加新项</h4>
      <div class="add-form">
        <select v-model="selectedStorage" class="select">
          <option value="localStorage">LocalStorage</option>
          <option value="sessionStorage">SessionStorage</option>
        </select>
        <input
          v-model="newKey"
          type="text"
          placeholder="键名"
          class="input"
        />
        <input
          v-model="newValue"
          type="text"
          placeholder="值"
          class="input"
        />
        <button @click="addItem" class="btn btn-primary">添加</button>
      </div>
    </div>

    <div class="storage-list">
      <div v-if="storageItems.length === 0" class="empty-state">
        <p>暂无存储数据</p>
      </div>
      <div v-for="item in storageItems" :key="`${item.type}-${item.key}`" class="storage-item">
        <div class="item-header">
          <div class="item-key">
            <span class="type-badge" :class="item.type">{{ item.type }}</span>
            <strong>{{ item.key }}</strong>
          </div>
          <div class="item-actions">
            <button @click="editItem(item)" class="icon-btn" title="编辑">✏️</button>
            <button @click="deleteItem(item)" class="icon-btn" title="删除">🗑️</button>
          </div>
        </div>
        <div class="item-value">{{ item.value }}</div>
        <div class="item-meta">
          <span>大小: {{ formatSize(item.size) }}</span>
        </div>
      </div>
    </div>

    <div class="info-box">
      <h4>💡 存储类型说明</h4>
      <ul>
        <li><strong>LocalStorage:</strong> 持久化存储，关闭浏览器后数据仍然保留</li>
        <li><strong>SessionStorage:</strong> 会话存储，关闭标签页后数据清除</li>
        <li><strong>Cookies:</strong> 小型文本数据，常用于身份验证</li>
        <li>在边缘计算场景中，存储数据可以缓存在边缘节点，提升访问速度</li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.storage-manager {
  max-width: 1200px;
  margin: 0 auto;
}

.stats-bar {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 12px;
  padding: 1.5rem;
  text-align: center;
}

.stat-label {
  font-size: 0.9rem;
  opacity: 0.9;
  margin-bottom: 0.5rem;
}

.stat-value {
  font-size: 2rem;
  font-weight: 700;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.toolbar-left,
.toolbar-right {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.select,
.input {
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
}

.select:focus,
.input:focus {
  outline: none;
  border-color: #667eea;
}

.input {
  flex: 1;
  min-width: 200px;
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

.btn-danger:hover {
  background: #ef4444;
  border-color: #ef4444;
  color: white;
}

.add-section {
  background: #f6f8fb;
  border-radius: 12px;
  padding: 1.5rem;
  margin-bottom: 2rem;
}

.add-section h4 {
  margin: 0 0 1rem 0;
  color: #333;
}

.add-form {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  align-items: center;
}

.storage-list {
  margin-bottom: 2rem;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #999;
}

.storage-item {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  padding: 1.5rem;
  margin-bottom: 1rem;
  transition: all 0.2s;
}

.storage-item:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.1);
}

.item-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.item-key {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.type-badge {
  padding: 0.25rem 0.75rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
}

.type-badge.localStorage {
  background: #667eea;
  color: white;
}

.type-badge.sessionStorage {
  background: #10b981;
  color: white;
}

.type-badge.cookie {
  background: #f59e0b;
  color: white;
}

.item-key strong {
  font-size: 1.1rem;
  color: #333;
}

.item-actions {
  display: flex;
  gap: 0.5rem;
}

.icon-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 6px;
  transition: background 0.2s;
}

.icon-btn:hover {
  background: #f0f0f0;
}

.item-value {
  background: #f6f8fb;
  padding: 1rem;
  border-radius: 8px;
  font-family: 'Consolas', monospace;
  word-break: break-all;
  margin-bottom: 0.5rem;
  color: #555;
}

.item-meta {
  font-size: 0.85rem;
  color: #999;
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

.info-box strong {
  color: #667eea;
}

@media (max-width: 768px) {
  .add-form {
    flex-direction: column;
    align-items: stretch;
  }

  .input {
    width: 100%;
  }

  .toolbar {
    flex-direction: column;
    align-items: stretch;
  }

  .toolbar-left,
  .toolbar-right {
    justify-content: center;
  }
}
</style>

