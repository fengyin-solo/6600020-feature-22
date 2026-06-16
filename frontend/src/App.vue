<template>
  <div class="flex h-screen">
    <!-- Sidebar -->
    <div class="w-64 bg-gray-900 p-4 flex flex-col gap-3 border-r border-gray-800 overflow-y-auto">
      <h1 class="text-lg font-bold text-orange-400">Modbus 工业监控</h1>
      <div class="flex gap-2">
        <button @click="startPoll" :disabled="store.isPolling" class="flex-1 bg-green-700 py-1.5 rounded text-xs hover:bg-green-600 disabled:opacity-50">
          {{ store.isPolling ? '采集中...' : '开始采集' }}
        </button>
        <button @click="stopPoll" :disabled="!store.isPolling" class="flex-1 bg-red-700 py-1.5 rounded text-xs hover:bg-red-600 disabled:opacity-50">
          停止
        </button>
      </div>
      <div>
        <label class="text-gray-400 text-xs">轮询间隔: {{ store.pollInterval }}ms</label>
        <input type="range" v-model.number="store.pollInterval" min="200" max="5000" step="100" class="w-full" />
      </div>

      <h3 class="text-gray-400 text-xs mt-2">设备列表</h3>
      <div v-for="d in store.devices" :key="d.id" @click="store.selectedDevice = d"
        class="bg-gray-800 rounded p-2 cursor-pointer text-sm"
        :class="store.selectedDevice?.id === d.id ? 'ring-1 ring-orange-500' : ''">
        <div class="flex justify-between">
          <span>{{ d.name }}</span>
          <span class="w-2 h-2 rounded-full mt-1.5" :class="d.online ? 'bg-green-500' : 'bg-red-500'"></span>
        </div>
        <div class="text-xs text-gray-500">{{ d.ip }}:{{ d.port }} [{{ d.slaveId }}]</div>
      </div>

      <div v-if="store.filteredCriticalAlarms.length" class="bg-red-900/50 rounded p-2 mt-2">
        <h4 class="text-red-400 text-xs font-bold">⚠ 严重告警 {{ store.filteredCriticalAlarms.length }}</h4>
        <div v-for="a in store.filteredCriticalAlarms.slice(0, 3)" :key="a.id" class="text-xs text-red-300 mt-1 truncate">
          {{ a.message }}
        </div>
      </div>

      <div class="text-xs text-gray-600 mt-auto">
        在线: {{ store.onlineDevices.length }}/{{ store.devices.length }}
      </div>
    </div>

    <!-- Main Dashboard -->
    <div class="flex-1 flex flex-col gap-3 p-4 overflow-y-auto">
      <!-- Register Gauges -->
      <div class="grid grid-cols-4 gap-3">
        <template v-for="d in store.devices" :key="d.id">
          <div v-for="r in d.registers" :key="`${d.id}_${r.address}`"
            class="bg-gray-900 rounded-xl p-3">
            <div class="text-xs text-gray-400">{{ d.name }}</div>
            <div class="text-2xl font-bold" :class="d.online ? 'text-orange-400' : 'text-gray-600'">
              {{ typeof r.value === 'number' ? r.value.toFixed(r.value > 100 ? 0 : 1) : r.value ? 'ON' : 'OFF' }}
            </div>
            <div class="text-xs text-gray-500">{{ r.name }} {{ r.unit }}</div>
          </div>
        </template>
      </div>

      <!-- Chart -->
      <div class="bg-gray-900 rounded-xl p-3 flex-1">
        <h3 class="text-sm text-gray-400 mb-2">
          实时趋势 — {{ store.selectedDevice?.name || '选择设备' }}
        </h3>
        <TrendChart />
      </div>

      <!-- Alarm List -->
      <div class="bg-gray-900 rounded-xl p-3">
        <div class="flex justify-between items-center mb-2">
          <h3 class="text-sm text-gray-400">告警记录</h3>
          <div class="flex gap-4 text-xs">
            <span class="text-red-400">严重: {{ store.filteredCriticalAlarms.length }}</span>
            <span class="text-yellow-400">警告: {{ store.filteredWarningAlarms.length }}</span>
            <span class="text-blue-400">信息: {{ store.filteredInfoAlarms.length }}</span>
            <span class="text-gray-400">总计: {{ store.filteredUnacknowledgedAlarms.length }}</span>
          </div>
        </div>
        <div class="flex gap-2 mb-2">
          <select v-model="store.selectedArea" class="bg-gray-800 text-xs rounded px-2 py-1 text-gray-300 border border-gray-700">
            <option value="all">全部区域</option>
            <option v-for="area in store.areaList" :key="area" :value="area">{{ area }}</option>
          </select>
          <select v-model="store.selectedLevel" class="bg-gray-800 text-xs rounded px-2 py-1 text-gray-300 border border-gray-700">
            <option value="all">全部等级</option>
            <option value="critical">严重</option>
            <option value="warning">警告</option>
            <option value="info">信息</option>
          </select>
        </div>
        <div class="max-h-36 overflow-y-auto">
          <div v-for="a in store.filteredUnacknowledgedAlarms.slice(0, 10)" :key="a.id"
            class="flex justify-between text-xs bg-gray-800 rounded p-2 mb-1"
            :class="{ 'border-l-4 border-red-500': a.level === 'critical', 'border-l-4 border-yellow-500': a.level === 'warning', 'border-l-4 border-blue-500': a.level === 'info' }">
            <span>{{ a.message }}</span>
            <div class="flex gap-2">
              <span class="text-gray-500">{{ new Date(a.timestamp).toLocaleTimeString() }}</span>
              <button @click="store.acknowledgeAlarm(a.id)" class="text-blue-400 hover:underline">确认</button>
            </div>
          </div>
          <div v-if="store.filteredUnacknowledgedAlarms.length === 0" class="text-xs text-gray-500 text-center py-4">
            暂无告警记录
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'
import { useModbusStore } from './store/modbus'
import TrendChart from './components/TrendChart.vue'

const store = useModbusStore()
let timer: number | null = null

function startPoll() {
  store.isPolling = true
  timer = window.setInterval(() => store.simulatePoll(), store.pollInterval)
}

function stopPoll() {
  store.isPolling = false
  if (timer) { clearInterval(timer); timer = null }
}

onMounted(() => store.initMockDevices())
onUnmounted(() => stopPoll())
</script>
