<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { storeToRefs } from 'pinia'
import { ElMessage } from 'element-plus'
import { mockTimeline } from '@/data/mock'
import { useLogisticsStore } from '@/stores/logistics'
import { cargoApi } from '@/services/api'
import SmartMap from '@/components/SmartMap.vue'
import type { TimelineItem } from '@/types'

const store = useLogisticsStore()
const { cargo, vehicles } = storeToRefs(store)
const timeline = ref<TimelineItem[]>(structuredClone(mockTimeline))
const trajectory = ref<Array<{ lat: number; lng: number }>>([])
const loading = ref(false)
const loadError = ref('')
const selectedId = ref(cargo.value[0]?.id || '')
const selected = computed(() => cargo.value.find((item) => item.id === selectedId.value) || cargo.value[0])
const vehicle = computed(() => vehicles.value.find((item) => item.plate === selected.value?.vehiclePlate))
const cargoGroups = computed(() => ({
  notStarted: cargo.value.filter((item) => item.status === 'CREATED'),
  inTransit: cargo.value.filter((item) => item.status === 'LOADED' || item.status === 'IN_TRANSIT'),
  completed: cargo.value.filter((item) => item.status === 'DELIVERED' || item.status === 'CANCELLED'),
}))
const driverInitial = computed(() => (vehicle.value?.driver || '张建国').slice(0, 1))
const driverAvatarTone = computed(() => {
  const seed = Array.from(vehicle.value?.plate || selected.value?.id || 'default').reduce((sum, char) => sum + char.charCodeAt(0), 0)
  return `tone-${seed % 4}`
})
let fallbackTimer: number | undefined
const statusText = { CREATED: '待装货', LOADED: '已装货', IN_TRANSIT: '运输中', DELIVERED: '已送达', CANCELLED: '已取消' }
const refreshedAt = ref('12 秒前')
const trackingHeroImage = 'https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?auto=format&fit=crop&w=1200&q=88'
const remainingDistanceText = computed(() => {
  const value = selected.value?.distanceRemaining
  if (typeof value !== 'number' || value < 0) return '暂无'
  return `${value.toFixed(value >= 100 ? 0 : 1)} km`
})
const remainingTimeText = computed(() => {
  const minutes = selected.value?.remainingMinutes
  return formatRemainingMinutes(minutes)
})
const phoneDialogVisible = ref(false)

function formatRemainingMinutes(minutes?: number) {
  if (typeof minutes !== 'number' || minutes < 0) return '暂无'
  if (minutes < 60) return `${Math.round(minutes)} 分钟`
  const hours = Math.floor(minutes / 60)
  const rest = Math.round(minutes % 60)
  return rest > 0 ? `${hours} 小时 ${rest} 分钟` : `${hours} 小时`
}

function formatEta(value?: string, remainingMinutes?: number) {
  const etaDate = value ? new Date(value) : null
  if (etaDate && !Number.isNaN(etaDate.getTime())) {
    return etaDate.toLocaleString('zh-CN', { month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit' })
  }
  if (typeof remainingMinutes === 'number' && remainingMinutes >= 0) {
    return `约 ${formatRemainingMinutes(remainingMinutes)} 后`
  }
  return '暂无 ETA'
}

function normalizeProgress(value?: number) {
  if (typeof value !== 'number' || Number.isNaN(value)) return selected.value?.progress || 0
  const percent = value > 0 && value <= 1 ? value * 100 : value
  return Math.max(0, Math.min(100, percent))
}

function pickCargo(cargoId: string) {
  selectedId.value = cargoId
}

async function confirmReceipt() {
  if (!selected.value) return
  if (selected.value.status === 'DELIVERED') return
  try {
    await store.confirmReceipt(selected.value.id)
    ElMessage.success('收货确认成功，运单已完成')
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '确认收货失败')
  }
}

async function refreshPosition(showMessage = true) {
  if (!selected.value) return
  loading.value = true
  loadError.value = ''
  try {
    if (store.usingDemo) {
      store.refreshLiveData()
      const current = vehicle.value
      if (current) trajectory.value = [
        { lat: current.lat - 18, lng: current.lng - 9 },
        { lat: current.lat - 9, lng: current.lng - 3 },
        { lat: current.lat, lng: current.lng },
      ]
      timeline.value = structuredClone(mockTimeline)
    } else {
      const [position, route, eta, timelineResult] = await Promise.all([
        cargoApi.position(selected.value.id),
        cargoApi.trajectory(selected.value.id),
        cargoApi.eta(selected.value.id),
        cargoApi.timeline(selected.value.id),
      ])
      const livePosition = position.position || {
        lat: position.lat ?? 0,
        lng: position.lng ?? 0,
        speed: position.speed ?? 0,
        heading: position.heading ?? 0,
        accuracy: position.accuracy,
      }
      const positionPlate = position.vehiclePlate || position.plate || selected.value.vehiclePlate
      const current = vehicles.value.find((item) => item.plate === positionPlate)
      if (current) Object.assign(current, {
        lat: livePosition.lat, lng: livePosition.lng, speed: livePosition.speed,
        heading: livePosition.heading, heartbeat: position.updatedAt, location: position.locationDesc || `${livePosition.lat}, ${livePosition.lng}`,
      })
      trajectory.value = route.points
        .slice()
        .reverse()
        .filter((item) => item.lat != null && item.lng != null)
        .map((item) => ({ lat: item.lat, lng: item.lng }))
      selected.value.distanceRemaining = eta.distanceRemaining
      selected.value.remainingMinutes = eta.remainingMinutes
      selected.value.eta = formatEta(eta.eta, eta.remainingMinutes)
      selected.value.progress = normalizeProgress(eta.progress)
      timeline.value = timelineResult.events.map((item) => ({
        time: new Date(item.time).toLocaleString('zh-CN'),
        title: item.title,
        description: item.description,
        active: Boolean(item.alertId),
      }))
    }
    refreshedAt.value = '刚刚'
    if (showMessage) ElMessage.success('实时位置、ETA 与轨迹已刷新')
  } catch (error) {
    loadError.value = error instanceof Error ? error.message : '追踪数据加载失败'
    if (showMessage) ElMessage.error(loadError.value)
  } finally {
    loading.value = false
  }
}

function contactDriver() {
  phoneDialogVisible.value = true
}

function configureFallback() {
  window.clearInterval(fallbackTimer)
  if (!store.usingDemo && store.realtimeState !== 'open') {
    fallbackTimer = window.setInterval(() => void refreshPosition(false), 15_000)
  }
}

onMounted(() => void refreshPosition(false))
watch(selectedId, () => void refreshPosition(false))
watch(() => store.realtimeState, configureFallback, { immediate: true })
onUnmounted(() => {
  window.clearInterval(fallbackTimer)
})
</script>

<template>
  <div class="view-stack tracking-v6-page">
    <section class="filter-strip">
      <div>
        <span class="section-kicker">CARGO TRACKING</span>
        <h2>全链路在途监控</h2>
      </div>
      <div class="filter-actions">
        <el-button icon="Refresh" @click="refreshPosition()">刷新位置</el-button>
      </div>
    </section>

    <section class="cargo-stage-grid">
      <article class="panel cargo-stage-panel">
        <div class="panel-head"><div><span class="section-kicker">NOT STARTED</span><h3>未开始运输</h3></div><strong>{{ cargoGroups.notStarted.length }}</strong></div>
        <button
          v-for="item in cargoGroups.notStarted"
          :key="item.id"
          type="button"
          :class="{ active: selectedId === item.id }"
          @click="pickCargo(item.id)"
        >
          <span><strong>{{ item.name }}</strong><small>{{ item.id }}</small></span>
          <em>{{ statusText[item.status] }}</em>
        </button>
        <el-empty v-if="!cargoGroups.notStarted.length" description="暂无未开始货物" :image-size="54" />
      </article>

      <article class="panel cargo-stage-panel">
        <div class="panel-head"><div><span class="section-kicker">IN TRANSIT</span><h3>运输中</h3></div><strong>{{ cargoGroups.inTransit.length }}</strong></div>
        <button
          v-for="item in cargoGroups.inTransit"
          :key="item.id"
          type="button"
          :class="{ active: selectedId === item.id }"
          @click="pickCargo(item.id)"
        >
          <span><strong>{{ item.name }}</strong><small>{{ item.id }}</small></span>
          <em>{{ item.vehiclePlate || '待绑定车辆' }}</em>
        </button>
        <el-empty v-if="!cargoGroups.inTransit.length" description="暂无运输中货物" :image-size="54" />
      </article>

      <article class="panel cargo-stage-panel">
        <div class="panel-head"><div><span class="section-kicker">COMPLETED</span><h3>已完成</h3></div><strong>{{ cargoGroups.completed.length }}</strong></div>
        <button
          v-for="item in cargoGroups.completed"
          :key="item.id"
          type="button"
          :class="{ active: selectedId === item.id }"
          @click="pickCargo(item.id)"
        >
          <span><strong>{{ item.name }}</strong><small>{{ item.id }}</small></span>
          <em>{{ statusText[item.status] }}</em>
        </button>
        <el-empty v-if="!cargoGroups.completed.length" description="暂无已完成货物" :image-size="54" />
      </article>
    </section>

    <section v-if="selected" class="tracking-layout">
      <div class="view-stack">
        <article class="panel shipment-card image-card" :style="{ '--card-image': `url(${trackingHeroImage})` }">
          <div class="shipment-top">
            <div>
              <span class="status-chip success">{{ statusText[selected.status] }}</span>
              <span class="muted">运单号 {{ selected.id }}</span>
              <h3>{{ selected.name }}</h3>
              <p>{{ selected.category }} · 承运车辆 {{ selected.vehiclePlate || '暂未绑定' }}</p>
            </div>
          </div>
          <div class="route-summary">
            <div><i class="route-dot start"></i><span>始发地</span><strong>{{ selected.origin }}</strong><small>今天 08:30</small></div>
            <div class="route-line"><span>预计 {{ selected.eta }} 到达</span><i></i></div>
            <div><i class="route-dot end"></i><span>目的地</span><strong>{{ selected.destination }}</strong><small>剩余约 {{ remainingDistanceText }}</small></div>
          </div>
        </article>

        <article class="panel map-panel tracking-map">
          <div class="panel-head">
            <div><span class="section-kicker">LIVE POSITION</span><h3>实时位置与运输轨迹</h3></div>
            <span class="live-text"><i></i>{{ refreshedAt }}更新</span>
          </div>
          <div style="position: relative">
            <div v-if="loading && !vehicle" class="state-panel">正在加载位置与轨迹…</div>
            <div v-else-if="loadError && !vehicle" class="state-panel error-panel">{{ loadError }}</div>
            <SmartMap
              v-else
              :vehicles="vehicle ? [vehicle] : vehicles"
              :selected-plate="selected.vehiclePlate"
              :route-points="trajectory"
              height="560px"
            />
            <div v-if="store.alerts.some(a => a.plate === selected.vehiclePlate && a.status === 'PENDING')" class="deviation-badge"><el-icon><Warning /></el-icon>{{ store.alerts.find(a => a.plate === selected.vehiclePlate && a.status === 'PENDING')?.title }}</div>
          </div>
        </article>
      </div>

      <aside class="view-stack">
        <article class="panel eta-card">
          <span class="section-kicker">ESTIMATED ARRIVAL</span>
          <h3>预计到达时间</h3>
          <strong class="eta-time">{{ selected.eta }}</strong>
          <div class="eta-grid">
            <div><span>剩余距离</span><strong>{{ remainingDistanceText }}</strong></div>
            <div><span>当前速度</span><strong>{{ vehicle?.speed || 0 }} km/h</strong></div>
          </div>
          <div class="delay-note"><el-icon><WarningFilled /></el-icon><span>按当前速度预计还需 <strong>{{ remainingTimeText }}</strong></span></div>
        </article>

        <article class="panel">
          <div class="panel-head"><div><span class="section-kicker">TIMELINE</span><h3>运输时间线</h3></div></div>
          <div class="timeline">
            <div v-for="item in timeline" :key="`${item.time}-${item.title}`" :class="{ active: item.active }">
              <i></i>
              <span>{{ item.time }}</span>
              <strong>{{ item.title }}</strong>
              <small>{{ item.description }}</small>
            </div>
          </div>
        </article>

        <article class="panel driver-card">
          <div class="driver-avatar large-avatar" :class="driverAvatarTone"><span>{{ driverInitial }}</span></div>
          <div><strong>{{ vehicle?.driver || '张建国' }}</strong><span>承运司机 · 驾龄 12 年 · 信用评分 98</span></div>
          <el-button circle icon="Phone" type="primary" title="联系司机" @click="contactDriver" />
        </article>
        <article class="panel receipt-card">
          <div class="receipt-icon"><el-icon><GoodsFilled /></el-icon></div>
          <div><span class="section-kicker">RECEIPT</span><h3>{{ selected.status === 'DELIVERED' ? '已完成' : '确认收货' }}</h3><p>{{ selected.status === 'DELIVERED' ? '该运单已完成，不能重复确认。' : '核对货物后点击确认，后端会把货物状态更新为已送达。' }}</p></div>
          <el-button type="success" :disabled="selected.status === 'DELIVERED'" @click="confirmReceipt">确认收货</el-button>
          <el-icon v-if="selected.status === 'DELIVERED'" class="receipt-done"><CircleCheckFilled /></el-icon>
        </article>
      </aside>
    </section>

    <el-dialog v-model="phoneDialogVisible" :title="`联系 ${vehicle?.driver || '承运司机'}`" width="360px" class="phone-dialog">
      <div class="phone-dialog-body">
        <span>联系电话</span>
        <strong>{{ vehicle?.phone || '暂无司机电话' }}</strong>
      </div>
      <template #footer>
        <el-button type="primary" @click="phoneDialogVisible = false">知道了</el-button>
      </template>
    </el-dialog>
  </div>
</template>
