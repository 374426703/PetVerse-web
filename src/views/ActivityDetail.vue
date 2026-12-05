<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { getActivityDetail } from '@/api/activity'
import SeckillButton from '@/components/SeckillButton.vue'

const route = useRoute()
const router = useRouter()

const loading = ref(false)
const activity = ref(null)
const now = ref(Math.floor(Date.now() / 1000))
let timer = null

const TYPE_LABEL = { 1: '限时折扣', 2: '满减', 3: '秒杀' }
const TYPE_TAG = { 1: 'warning', 2: 'success', 3: 'danger' }

const isSeckill = computed(() => activity.value?.type === 3)

/** 是否在可抢时间窗内（以服务端 epoch 为准） */
const inWindow = computed(() => {
  if (!activity.value) return false
  return now.value >= activity.value.beginTimeEpoch && now.value <= activity.value.endTimeEpoch
})

const countdown = computed(() => {
  if (!activity.value) return ''
  const target = now.value < activity.value.beginTimeEpoch
    ? activity.value.beginTimeEpoch
    : activity.value.endTimeEpoch
  let remain = Math.max(target - now.value, 0)
  if (remain === 0) return ''
  const days = Math.floor(remain / 86400)
  remain %= 86400
  const hours = String(Math.floor(remain / 3600)).padStart(2, '0')
  remain %= 3600
  const minutes = String(Math.floor(remain / 60)).padStart(2, '0')
  const seconds = String(remain % 60).padStart(2, '0')
  const prefix = now.value < activity.value.beginTimeEpoch ? '距开抢' : '距结束'
  return days > 0 ? `${prefix} ${days}天 ${hours}:${minutes}:${seconds}` : `${prefix} ${hours}:${minutes}:${seconds}`
})

const load = async () => {
  loading.value = true
  try {
    const res = await getActivityDetail(route.params.id)
    activity.value = res.data || null
  } catch (e) {
    activity.value = null
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  load()
  timer = setInterval(() => {
    now.value = Math.floor(Date.now() / 1000)
  }, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="activity-detail" v-loading="loading">
    <el-empty v-if="!loading && !activity" description="活动不存在或已下线" />

    <template v-if="activity">
      <div class="head">
        <div class="head-left">
          <h2>{{ activity.name }}</h2>
          <el-tag :type="TYPE_TAG[activity.type]" size="small">{{ TYPE_LABEL[activity.type] }}</el-tag>
          <el-tag v-if="activity.joinCoupon" type="info" size="small" effect="plain">可叠加优惠券</el-tag>
        </div>
        <div class="countdown">{{ countdown }}</div>
      </div>

      <p v-if="activity.ruleDesc" class="rule">{{ activity.ruleDesc }}</p>
      <p v-if="activity.description" class="desc">{{ activity.description }}</p>

      <div class="time-range">
        活动时间：{{ String(activity.beginTime).replace('T', ' ').slice(0, 16) }}
        ~ {{ String(activity.endTime).replace('T', ' ').slice(0, 16) }}
      </div>

      <h3 class="section-title">活动商品</h3>
      <el-empty v-if="!(activity.items || []).length" description="该活动暂未配置商品" />

      <div class="items">
        <div v-for="item in activity.items || []" :key="item.id" class="item">
          <div class="item-main" @click="router.push(`/shop/product/${item.productId}`)">
            <div class="item-name">{{ item.productName || `商品 #${item.productId}` }}</div>
            <div class="price-row">
              <span class="activity-price">¥{{ item.activityPrice }}</span>
              <s class="origin-price">¥{{ item.originPrice }}</s>
            </div>
            <div class="stock-row">
              库存 {{ item.stock }} · 已售 {{ item.soldNum || 0 }}
              <span v-if="isSeckill" class="limit">限购 {{ item.limitPerUser }} 件</span>
            </div>
          </div>
          <div class="item-action">
            <!-- 秒杀商品走秒杀链路，隐藏常规购买入口 -->
            <SeckillButton
              v-if="isSeckill"
              :activity-id="activity.id"
              :product-id="item.productId"
              :stock="item.stock"
              :disabled="!inWindow"
              :begin-time-epoch="activity.beginTimeEpoch"
              :end-time-epoch="activity.endTimeEpoch"
            />
            <el-button v-else type="primary" @click="router.push(`/shop/product/${item.productId}`)">
              去购买
            </el-button>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<style scoped>
.activity-detail {
  max-width: 1080px;
  margin: 0 auto;
  padding: 16px;
  min-height: 300px;
}

.head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
}

.head-left {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.head-left h2 {
  margin: 0;
  font-size: 20px;
  font-weight: 500;
}

.countdown {
  font-size: 15px;
  color: #e6a23c;
  font-variant-numeric: tabular-nums;
}

.rule {
  margin: 10px 0 0;
  font-size: 14px;
  color: #f56c6c;
}

.desc {
  margin: 6px 0 0;
  font-size: 13px;
  color: #909399;
  line-height: 1.6;
}

.time-range {
  margin-top: 10px;
  font-size: 13px;
  color: #909399;
}

.section-title {
  margin: 20px 0 10px;
  font-size: 15px;
  font-weight: 500;
}

.items {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  border: 1px solid #ebeef5;
  border-radius: 12px;
  padding: 12px 14px;
  background: #fff;
}

.item-main {
  flex: 1;
  cursor: pointer;
}

.item-name {
  font-size: 14px;
  color: #303133;
}

.price-row {
  margin-top: 6px;
  display: flex;
  align-items: baseline;
  gap: 8px;
}

.activity-price {
  font-size: 18px;
  font-weight: 500;
  color: #f56c6c;
}

.origin-price {
  font-size: 13px;
  color: #c0c4cc;
}

.stock-row {
  margin-top: 4px;
  font-size: 12px;
  color: #909399;
}

.limit {
  margin-left: 8px;
  color: #e6a23c;
}
</style>
