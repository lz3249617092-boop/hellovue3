<template>
  <div class="car-info">
    <h2>车辆信息</h2>
    <p>品牌：{{ car.brand }} | 颜色：{{ car.color }} | 价格：¥{{ car.price.toLocaleString() }}</p>
    <button @click="changePrice">价格 +100</button>
  </div>

  <hr />

  <div class="config-section">
    <h2>配置信息（共 {{ config.length }} 项）</h2>

    <ul v-if="config.length > 0">
      <li v-for="item in config" :key="item.id" class="config-item">
        <span>#{{ item.id }} - {{ item.name }}</span>
        <button class="btn-small" @click="removeConfig(item.id)">删除此项</button>
      </li>
    </ul>
    <p v-else style="color: #999;">暂无配置，点击下面按钮添加</p>

    <div class="btn-group">
      <button @click="addConfig">➕ 添加配置</button>
      <button @click="removeConfig()">➖ 删除最后一项</button>
      <button @click="clearAll" :disabled="config.length === 0">🗑️ 清空全部</button>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const car = reactive({
  brand: '奔驰',
  color: '红色',
  price: 1000000,
})

// ✅ 修复1：config 用 reactive 包起来，变成响应式数组
const config = reactive([
  { id: 1, name: 'carplay' },
  { id: 2, name: '导航系统' },
  { id: 3, name: '智能语音助手' },
])

// ✅ 修复2：用自增计数器生成 id（从现有最大的 id+1 开始）
let nextId = config.length > 0 ? Math.max(...config.map(c => c.id)) + 1 : 1

// ✅ 添加配置（完善版：弹窗输入名称）
function addConfig() {
  const newName = prompt('请输入新配置名称：', `新增配置${nextId}`)
  if (newName === null || newName.trim() === '') {
    return
  }
  config.push({
    id: nextId++,
    name: newName.trim(),
  })
}

// ✅ 删除配置（完善版：可指定删除任意一个，带边界检查）
function removeConfig(id?: number) {
  if (config.length === 0) {
    alert('已经没有配置可删除了！')
    return
  }
  // 如果传了 id，删指定的；没传就删最后一个（兼容旧写法）
  if (id !== undefined) {
    const index = config.findIndex(c => c.id === id)
    if (index !== -1) {
      config.splice(index, 1)
    }
  } else {
    config.pop()
  }
}

// ✅ 修改价格（原来的功能保留）
function changePrice() {
  car.price += 100
}

// ✅ 新增：清空所有配置
function clearAll() {
  if (config.length === 0) return
  if (confirm('确定要清空所有配置吗？')) {
    config.splice(0, config.length)
  }
}
</script>

<style scoped>
.car-info,
.config-section {
  padding: 16px;
  background-color: #fff;
  border-radius: 8px;
  margin-bottom: 16px;
}

h2 {
  margin-top: 0;
  margin-bottom: 12px;
  color: #333;
}

hr {
  border: none;
  border-top: 1px solid #eee;
  margin: 16px 0;
}

button {
  padding: 8px 16px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.2s;
}

button:hover:not(:disabled) {
  background-color: #35a06e;
}

button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.btn-group {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 12px;
}

ul {
  padding-left: 0;
  list-style: none;
  margin: 0 0 12px;
}

.config-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background-color: #f9f9f9;
  border-radius: 4px;
  margin-bottom: 8px;
}

.btn-small {
  padding: 4px 10px;
  font-size: 12px;
  background-color: #e74c3c;
}

.btn-small:hover {
  background-color: #c0392b;
}
</style>
