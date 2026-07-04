<script setup lang="ts">
import { computed, ref } from 'vue'
import { storeToRefs } from 'pinia'
import { ElMessage } from 'element-plus'
import { useLogisticsStore } from '@/stores/logistics'
import type { Cargo, Vehicle } from '@/types'

const store = useLogisticsStore()
const { cargo, commands, vehicles } = storeToRefs(store)
const selectedCargoId = ref(cargo.value.find((item) => item.vehiclePlate)?.id || '')
const nextStatus = ref<Cargo['status']>('IN_TRANSIT')
const selectedCargo = computed(() => cargo.value.find((item) => item.id === selectedCargoId.value))
const commandStatus = { SENT: '已发送', RECEIVED: '待执行', EXECUTED: '已执行', REJECTED: '已拒绝', FAILED: '失败' }
const cargoStatus = { CREATED: '待装货', LOADED: '已装货', IN_TRANSIT: '运输中', DELIVERED: '已送达', CANCELLED: '已取消' }
const cargoDialog = ref(false)
const vehicleDialog = ref(false)
const driverDialog = ref(false)
const newCargo = ref({
  id: `SH-HZ-${Date.now().toString().slice(-6)}`,
  name: '电子产品',
  category: '电子产品',
  weight: 1200,
  origin: '上海仓储中心',
  destination: '杭州余杭物流中心',
  originLat: 31.2304,
  originLng: 121.4737,
  destinationLat: 30.2741,
  destinationLng: 120.1551,
})
const newVehicle = ref({
  plate: '',
  driver: '',
  phone: '',
  vehicleType: '厢式货车',
  capacity: 5000,
  deviceImei: '',
})
const newDriver = ref({
  name: '',
  phone: '',
  plate: '',
})

async function reportStatus() {
  if (!selectedCargoId.value) return
  try {
    await store.updateCargoStatus(selectedCargoId.value, nextStatus.value)
    ElMessage.success(`状态已上报：${cargoStatus[nextStatus.value]}`)
  } catch (error) { ElMessage.error(error instanceof Error ? error.message : '状态上报失败') }
}

function execute(id: string) {
  store.executeCommand(id)
  ElMessage.success('指令已确认执行，回执已发送')
}

async function createCargo() {
  try {
    await store.addCargo({
      id: newCargo.value.id,
      name: newCargo.value.name,
      category: newCargo.value.category,
      origin: newCargo.value.origin,
      destination: newCargo.value.destination,
      progress: 0,
      status: 'CREATED',
      eta: '待计算',
      weight: Number(newCargo.value.weight) || 0,
      originLat: Number(newCargo.value.originLat) || 0,
      originLng: Number(newCargo.value.originLng) || 0,
      destinationLat: Number(newCargo.value.destinationLat) || 0,
      destinationLng: Number(newCargo.value.destinationLng) || 0,
    })
    cargoDialog.value = false
    ElMessage.success('货物已新增')
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '新增货物失败')
  }
}

async function createVehicle(payload = newVehicle.value) {
  try {
    const vehicle: Vehicle = {
      plate: payload.plate,
      driver: payload.driver,
      phone: payload.phone,
      status: 'IDLE',
      speed: 0,
      lat: 31.2304,
      lng: 121.4737,
      location: '暂无位置',
      heartbeat: '刚刚',
      vehicleType: payload.vehicleType,
      capacity: Number(payload.capacity) || 0,
      deviceImei: payload.deviceImei,
    }
    await store.addVehicle(vehicle)
    vehicleDialog.value = false
    driverDialog.value = false
    ElMessage.success('车辆/司机档案已新增')
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '新增车辆失败')
  }
}

async function createDriver() {
  if (!newDriver.value.name || !newDriver.value.phone || !newDriver.value.plate) {
    ElMessage.warning('请填写司机姓名、电话和绑定车牌')
    return
  }
  await createVehicle({
    plate: newDriver.value.plate,
    driver: newDriver.value.name,
    phone: newDriver.value.phone,
    vehicleType: '厢式货车',
    capacity: 5000,
    deviceImei: `IMEI-${Date.now().toString().slice(-8)}`,
  })
}
</script>

<template>
  <div class="view-stack">
    <section class="driver-hero">
      <div><span class="section-kicker">DRIVER WORKBENCH</span><h2>司机任务工作台</h2><p>上报货物状态、查看调度指令并发送执行回执。</p></div>
      <div class="driver-online"><i></i><span>车载终端在线</span><strong>心跳刚刚</strong></div>
    </section>

    <section class="driver-grid">
      <article class="panel driver-create-card">
        <div class="panel-head"><div><span class="section-kicker">QUICK CREATE</span><h3>任务基础数据</h3></div><el-icon><CirclePlusFilled /></el-icon></div>
        <div class="quick-create-actions">
          <el-button type="primary" plain icon="Box" @click="cargoDialog = true">增加货物</el-button>
          <el-button type="success" plain icon="Van" @click="vehicleDialog = true">增加车辆</el-button>
          <el-button type="warning" plain icon="UserFilled" @click="driverDialog = true">增加司机</el-button>
        </div>
        <div class="current-shipment">
          <div><span>货物数</span><strong>{{ cargo.length }}</strong></div>
          <div><span>车辆数</span><strong>{{ vehicles.length }}</strong></div>
          <div><span>待执行指令</span><strong>{{ commands.filter(c => c.status === 'RECEIVED').length }}</strong></div>
        </div>
      </article>

      <article class="panel status-report-card">
        <div class="panel-head"><div><span class="section-kicker">STATUS REPORT</span><h3>货物状态上报</h3></div><el-icon><UploadFilled /></el-icon></div>
        <el-form label-position="top" size="large">
          <el-form-item label="当前运单">
            <el-select v-model="selectedCargoId" style="width: 100%">
              <el-option v-for="item in cargo.filter(c => c.vehiclePlate)" :key="item.id" :label="`${item.id} · ${item.name}`" :value="item.id" />
            </el-select>
          </el-form-item>
          <div v-if="selectedCargo" class="current-shipment">
            <div><span>承运车辆</span><strong>{{ selectedCargo.vehiclePlate }}</strong></div>
            <div><span>当前状态</span><strong>{{ cargoStatus[selectedCargo.status] }}</strong></div>
            <div><span>目的地</span><strong>{{ selectedCargo.destination }}</strong></div>
          </div>
          <el-form-item label="更新为">
            <div
              class="pill-radio-container driver-status-pills"
              :class="`status-${nextStatus.toLowerCase().replace('_', '-')}`"
            >
              <input id="driver-status-loaded" v-model="nextStatus" type="radio" value="LOADED">
              <label for="driver-status-loaded">已装货</label>
              <input id="driver-status-transit" v-model="nextStatus" type="radio" value="IN_TRANSIT">
              <label for="driver-status-transit">运输中</label>
              <input id="driver-status-delivered" v-model="nextStatus" type="radio" value="DELIVERED">
              <label for="driver-status-delivered">已送达</label>
              <span class="pill-indicator"></span>
            </div>
          </el-form-item>
          <el-button type="primary" icon="Upload" @click="reportStatus">确认上报状态</el-button>
        </el-form>
      </article>

      <article class="panel command-tasks">
        <div class="panel-head"><div><span class="section-kicker">COMMAND INBOX</span><h3>调度指令与执行回执</h3></div><span class="live-text"><i></i>实时接收</span></div>
        <div class="command-list">
          <article v-for="item in commands" :key="item.id">
            <span class="command-icon"><el-icon><Promotion /></el-icon></span>
            <div class="command-main"><span>{{ item.id }} · {{ item.createdAt }}</span><strong>{{ item.type }} · {{ item.plate }}</strong><p>{{ item.content }}</p></div>
            <span class="command-status" :class="item.status.toLowerCase()">{{ commandStatus[item.status] }}</span>
            <el-button v-if="item.status === 'RECEIVED'" type="primary" plain @click="execute(item.id)">确认执行</el-button>
            <small v-else-if="item.executedAt">执行于 {{ item.executedAt }}</small>
          </article>
        </div>
      </article>
    </section>

    <section class="panel safety-tip">
      <el-icon><Warning /></el-icon>
      <div><strong>安全提示</strong><p>请在车辆安全停靠后操作工作台。行驶过程中收到的指令将由车载终端语音播报。</p></div>
    </section>

    <el-dialog v-model="cargoDialog" title="增加货物" width="520px">
      <el-form label-position="top">
        <el-form-item label="货物编号"><el-input v-model="newCargo.id" /></el-form-item>
        <el-form-item label="货物名称"><el-input v-model="newCargo.name" /></el-form-item>
        <el-form-item label="重量 kg"><el-input-number v-model="newCargo.weight" :min="0" style="width: 100%" /></el-form-item>
        <el-form-item label="始发地"><el-input v-model="newCargo.origin" /></el-form-item>
        <el-form-item label="目的地"><el-input v-model="newCargo.destination" /></el-form-item>
      </el-form>
      <template #footer><el-button @click="cargoDialog = false">取消</el-button><el-button type="primary" @click="createCargo">保存货物</el-button></template>
    </el-dialog>

    <el-dialog v-model="vehicleDialog" title="增加车辆" width="520px">
      <el-form label-position="top">
        <el-form-item label="车牌号"><el-input v-model="newVehicle.plate" /></el-form-item>
        <el-form-item label="司机姓名"><el-input v-model="newVehicle.driver" /></el-form-item>
        <el-form-item label="司机电话"><el-input v-model="newVehicle.phone" /></el-form-item>
        <el-form-item label="车型"><el-input v-model="newVehicle.vehicleType" /></el-form-item>
        <el-form-item label="载重 kg"><el-input-number v-model="newVehicle.capacity" :min="0" style="width: 100%" /></el-form-item>
        <el-form-item label="设备 IMEI"><el-input v-model="newVehicle.deviceImei" /></el-form-item>
      </el-form>
      <template #footer><el-button @click="vehicleDialog = false">取消</el-button><el-button type="primary" @click="createVehicle()">保存车辆</el-button></template>
    </el-dialog>

    <el-dialog v-model="driverDialog" title="增加司机" width="480px">
      <el-form label-position="top">
        <el-form-item label="司机姓名"><el-input v-model="newDriver.name" /></el-form-item>
        <el-form-item label="司机电话"><el-input v-model="newDriver.phone" /></el-form-item>
        <el-form-item label="绑定车牌"><el-input v-model="newDriver.plate" /></el-form-item>
      </el-form>
      <template #footer><el-button @click="driverDialog = false">取消</el-button><el-button type="primary" @click="createDriver">保存司机</el-button></template>
    </el-dialog>
  </div>
</template>
