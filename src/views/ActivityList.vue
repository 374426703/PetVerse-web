<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { getCurrentActivities } from '@/api/activity'

const router = useRouter()

const loading = ref(false)
const activities = ref([])
const now = ref(Math.floor(Date.now() / 1000))
let timer = null

const TYPE_LABEL = { 1: '限时折扣', 2: '满减', 3: '秒杀' }
const TYPE_TAG = { 1: 'warning', 2: 'success', 3: 'danger' }

/** 活动状态文案：以服务端时间戳为准，避免客户端时钟偏差 */
const phaseText = (activity) => {
  if (now.value < activity.beginTimeEpoch) return '即将开始'
  if (now.value > activity.endTimeEpoch) return '已结束'
  return '进行中'
}

const phaseType = (activity) => {
  if (now.value < activity.beginTimeEpoch) return 'info'
  if (now.value > activity.endTimeEpoch) return 'info'
  return 'danger'
}

/** 倒计时文案：未开始显示距开抢，进行中显示距结束 */
const countdown = (activity) => {
  const target = now.value < activity.beginTimeEpoch ? activity.beginTimeEpoch : activity.endTimeEpoch
  let remain = Math.max(target - now.value, 0)
  if (remain === 0) return ''
  const days = Math.floor(remain / 86400)
  remain %= 86400
  const hours = String(Math.floor(remain / 3600)).padStart(2, '0')
  remain %= 3600
  const minutes = String(Math.floor(remain / 60)).padStart(2, '0')
  const seconds = String(remain % 60).padStart(2, '0')
  const prefix = now.value < activity.beginTimeEpoch ? '距开抢' : '距结束'
  return days > 0 ? `${prefix} ${days}天 ${hours}:${minutes}:${seconds}` : `${prefix} ${hours}:${minutes}:${seconds}`
}

const seckillActivities = computed(() => activities.value.filter((a) => a.type === 3))
const normalActivities = computed(() => activities.value.filter((a) => a.type !== 3))

const load = async () => {
  loading.value = true
  try {
    const res = await getCurrentActivities()
    activities.value = res.data || []
  } catch (e) {
    activities.value = []
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  load()
  // 每秒刷新倒计时（服务端时间戳为基准，前端只做差值展示）
  timer = setInterval(() => {
    now.value = Math.floor(Date.now() / 1000)
  }, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="activity-list">
    <div class="page-head">
      <h2>活动专区</h2>
      <el-button text @click="load">刷新</el-button>
    </div>

    <el-empty v-if="!loading && !activities.length" description="当前暂无进行中的活动" />

    <template v-if="seckillActivities.length">
      <h3 class="section-title">秒杀活动</h3>
      <div class="cards">
        <div
          v-for="activity in seckillActivities"
          :key="activity.id"
          class="card seckill"
          @click="router.push(`/activities/${activity.id}`)"
        >
          <div class="card-head">
            <span class="name">{{ activity.name }}</span>
            <el-tag :type="TYPE_TAG[activity.type]" size="small">{{ TYPE_LABEL[activity.type] }}</el-tag>
          </div>
          <p v-if="activity.description" class="desc">{{ activity.description }}</p>
          <div class="meta">
            <el-tag :type="phaseType(activity)" size="small" effect="plain">{{ phaseText(activity) }}</el-tag>
            <span class="countdown">{{ countdown(activity) }}</span>
          </div>
          <div class="items-preview">
            <span v-for="item in (activity.items || []).slice(0, 3)" :key="item.id" class="item-chip">
              ¥{{ item.activityPrice }} <s>¥{{ item.originPrice }}</s>
            </span>
          </div>
        </div>
      </div>
    </template>

    <template v-if="normalActivities.length">
      <h3 class="section-title">优惠活动</h3>
      <div class="cards">
        <div
          v-for="activity in normalActivities"
          :key="activity.id"
          class="card"
          @click="router.push(`/activities/${activity.id}`)"
        >
          <div class="card-head">
            <span class="name">{{ activity.name }}</span>
            <el-tag :type="TYPE_TAG[activity.type]" size="small">{{ TYPE_LABEL[activity.type] }}</el-tag>
          </div>
          <p v-if="activity.ruleDesc" class="desc">{{ activity.ruleDesc }}</p>
          <p v-else-if="activity.description" class="desc">{{ activity.description }}</p>
          <div class="meta">
            <el-tag :type="phaseType(activity)" size="small" effect="plain">{{ phaseText(activity) }}</el-tag>
            <span class="countdown">{{ countdown(activity) }}</span>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<style scoped>
.activity-list {
  max-width: 1080px;
  margin: 0 auto;
  padding: 16px;
}

.page-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

.page-head h2 {
  margin: 0;
  font-size: 20px;
  font-weight: 500;
}

.section-title {
  margin: 20px 0 10px;
  font-size: 15px;
  font-weight: 500;
  color: #303133;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 12px;
}

.card {
  border: 1px solid #ebeef5;
  border-radius: 12px;
  padding: 14px;
  cursor: pointer;
  background: #fff;
  transition: border-color 0.2s;
}

.card:hover {
  border-color: #409eff;
}

.card.seckill {
  border-color: #fbc4c4;
  background: #fffafa;
}

.card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.name {
  font-size: 15px;
  font-weight: 500;
  color: #303133;
}

.desc {
  margin: 8px 0 0;
  font-size: 13px;
  color: #909399;
  line-height: 1.6;
}

.meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10px;
}

.countdown {
  font-size: 13px;
  color: #e6a23c;
  font-variant-numeric: tabular-nums;
}

.items-preview {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 10px;
}

.item-chip {
  font-size: 12px;
  color: #f56c6c;
  background: #fef0f0;
  border-radius: 4px;
  padding: 2px 6px;
}

.item-chip s {
  color: #c0c4cc;
  margin-left: 2px;
}
</style>
