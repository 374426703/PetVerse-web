<script setup>
import { onMounted, reactive, ref } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import {
  createActivity,
  deleteActivity,
  getActivity,
  offlineActivity,
  pageActivities,
  publishActivity,
  updateActivity,
} from '@/api/activity'

const TYPE_OPTIONS = [
  { label: '限时折扣', value: 1 },
  { label: '满减', value: 2 },
  { label: '秒杀', value: 3 },
]

const STATUS_OPTIONS = [
  { label: '草稿', value: 0 },
  { label: '已发布', value: 1 },
  { label: '进行中', value: 2 },
  { label: '已结束', value: 3 },
  { label: '已下线', value: 4 },
]

const STATUS_TAG = { 0: 'info', 1: 'warning', 2: 'success', 3: 'info', 4: 'danger' }

const loading = ref(false)
const list = ref([])
const total = ref(0)
const dialogVisible = ref(false)
const saving = ref(false)
const editing = ref(false)

const query = reactive({ pageNum: 1, pageSize: 10, name: '', type: null, status: null })

const form = reactive({
  id: null,
  name: '',
  type: 1,
  ruleJson: '',
  beginTime: '',
  endTime: '',
  preheatSeconds: 300,
  joinCoupon: false,
  hot: false,
  bannerUrl: '',
  description: '',
  items: [],
})

const resetForm = () => {
  Object.assign(form, {
    id: null,
    name: '',
    type: 1,
    ruleJson: '',
    beginTime: '',
    endTime: '',
    preheatSeconds: 300,
    joinCoupon: false,
    hot: false,
    bannerUrl: '',
    description: '',
    items: [],
  })
}

const load = async () => {
  loading.value = true
  try {
    const res = await pageActivities(query)
    list.value = res.data?.list || []
    total.value = res.data?.total || 0
  } catch (e) {
    list.value = []
    total.value = 0
  } finally {
    loading.value = false
  }
}

const openCreate = () => {
  resetForm()
  editing.value = false
  dialogVisible.value = true
}

const openEdit = async (row) => {
  try {
    const res = await getActivity(row.id)
    const data = res.data || {}
    Object.assign(form, {
      id: data.id,
      name: data.name || '',
      type: data.type ?? 1,
      ruleJson: data.ruleJson || '',
      beginTime: data.beginTime || '',
      endTime: data.endTime || '',
      preheatSeconds: data.preheatSeconds ?? 300,
      joinCoupon: !!data.joinCoupon,
      hot: !!data.hot,
      bannerUrl: data.bannerUrl || '',
      description: data.description || '',
      items: (data.items || []).map((item) => ({
        productId: item.productId,
        merchantId: item.merchantId,
        activityPrice: item.activityPrice,
        originPrice: item.originPrice,
        stock: item.stock,
        limitPerUser: item.limitPerUser,
        sort: item.sort,
      })),
    })
    editing.value = true
    dialogVisible.value = true
  } catch (e) {
    ElMessage.error('加载活动详情失败')
  }
}

const addItem = () => {
  form.items.push({
    productId: null,
    merchantId: null,
    activityPrice: null,
    originPrice: null,
    stock: 0,
    limitPerUser: 1,
    sort: 0,
  })
}

const removeItem = (index) => {
  form.items.splice(index, 1)
}

const submit = async () => {
  if (!form.name) return ElMessage.warning('请填写活动名称')
  if (!form.beginTime || !form.endTime) return ElMessage.warning('请选择活动起止时间')
  if (!form.items.length) return ElMessage.warning('请至少配置一个活动商品')
  saving.value = true
  try {
    if (editing.value) {
      await updateActivity(form.id, form)
      ElMessage.success('修改成功')
    } else {
      await createActivity(form)
      ElMessage.success('创建成功')
    }
    dialogVisible.value = false
    load()
  } catch (e) {
    ElMessage.error(e?.message || '保存失败')
  } finally {
    saving.value = false
  }
}

const handlePublish = async (row) => {
  try {
    await publishActivity(row.id)
    ElMessage.success('已发布')
    load()
  } catch (e) {
    ElMessage.error(e?.message || '发布失败')
  }
}

const handleOffline = async (row) => {
  try {
    await ElMessageBox.confirm('下线后活动立即失效，已预热的 Redis 库存会被清理，确认下线？', '提示', {
      type: 'warning',
    })
    await offlineActivity(row.id)
    ElMessage.success('已下线')
    load()
  } catch (e) {
    if (e !== 'cancel') ElMessage.error(e?.message || '下线失败')
  }
}

const handleDelete = async (row) => {
  try {
    await ElMessageBox.confirm('仅草稿状态的活动可删除，确认删除？', '提示', { type: 'warning' })
    await deleteActivity(row.id)
    ElMessage.success('已删除')
    load()
  } catch (e) {
    if (e !== 'cancel') ElMessage.error(e?.message || '删除失败')
  }
}

onMounted(load)
</script>

<template>
  <div class="admin-activities">
    <div class="toolbar">
      <el-input v-model="query.name" placeholder="活动名称" clearable style="width: 200px" @change="load" />
      <el-select v-model="query.type" placeholder="活动类型" clearable style="width: 140px" @change="load">
        <el-option v-for="opt in TYPE_OPTIONS" :key="opt.value" :label="opt.label" :value="opt.value" />
      </el-select>
      <el-select v-model="query.status" placeholder="活动状态" clearable style="width: 140px" @change="load">
        <el-option v-for="opt in STATUS_OPTIONS" :key="opt.value" :label="opt.label" :value="opt.value" />
      </el-select>
      <el-button type="primary" @click="openCreate">新建活动</el-button>
    </div>

    <el-table :data="list" v-loading="loading" border style="width: 100%">
      <el-table-column prop="id" label="ID" width="170" />
      <el-table-column prop="name" label="活动名称" min-width="160" />
      <el-table-column label="类型" width="110">
        <template #default="{ row }">
          <el-tag size="small" :type="row.type === 3 ? 'danger' : row.type === 2 ? 'success' : 'warning'">
            {{ TYPE_OPTIONS.find((o) => o.value === row.type)?.label }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column label="状态" width="100">
        <template #default="{ row }">
          <el-tag size="small" :type="STATUS_TAG[row.status]">
            {{ STATUS_OPTIONS.find((o) => o.value === row.status)?.label }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column label="活动时间" width="320">
        <template #default="{ row }">
          {{ String(row.beginTime).replace('T', ' ').slice(0, 16) }}
          ~ {{ String(row.endTime).replace('T', ' ').slice(0, 16) }}
        </template>
      </el-table-column>
      <el-table-column label="操作" width="230" fixed="right">
        <template #default="{ row }">
          <el-button v-if="row.status === 0" link type="primary" @click="openEdit(row)">编辑</el-button>
          <el-button v-if="row.status === 0" link type="success" @click="handlePublish(row)">发布</el-button>
          <el-button v-if="row.status === 1 || row.status === 2" link type="warning" @click="handleOffline(row)">
            下线
          </el-button>
          <el-button v-if="row.status === 0" link type="danger" @click="handleDelete(row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <el-pagination
      v-model:current-page="query.pageNum"
      v-model:page-size="query.pageSize"
      :total="total"
      layout="total, prev, pager, next"
      style="margin-top: 12px; justify-content: flex-end"
      @current-change="load"
    />

    <el-dialog v-model="dialogVisible" :title="editing ? '编辑活动' : '新建活动'" width="760px">
      <el-form :model="form" label-width="110px">
        <el-form-item label="活动名称">
          <el-input v-model="form.name" maxlength="50" show-word-limit />
        </el-form-item>
        <el-form-item label="活动类型">
          <el-radio-group v-model="form.type">
            <el-radio v-for="opt in TYPE_OPTIONS" :key="opt.value" :value="opt.value">{{ opt.label }}</el-radio>
          </el-radio-group>
        </el-form-item>
        <el-form-item v-if="form.type === 2" label="满减规则">
          <el-input
            v-model="form.ruleJson"
            type="textarea"
            :rows="3"
            placeholder='{"tiers":[{"threshold":20000,"discount":3000}]}（金额单位：分）'
          />
        </el-form-item>
        <el-form-item label="开始时间">
          <el-date-picker v-model="form.beginTime" type="datetime" value-format="YYYY-MM-DDTHH:mm:ss" />
        </el-form-item>
        <el-form-item label="结束时间">
          <el-date-picker v-model="form.endTime" type="datetime" value-format="YYYY-MM-DDTHH:mm:ss" />
        </el-form-item>
        <el-form-item v-if="form.type === 3" label="预热秒数">
          <el-input-number v-model="form.preheatSeconds" :min="60" :max="3600" />
          <span class="tip">活动开始前多少秒把库存写入 Redis</span>
        </el-form-item>
        <el-form-item label="叠加优惠券">
          <el-switch v-model="form.joinCoupon" />
          <span class="tip">秒杀活动固定不可叠加</span>
        </el-form-item>
        <el-form-item label="热门活动">
          <el-switch v-model="form.hot" />
        </el-form-item>
        <el-form-item label="活动说明">
          <el-input v-model="form.description" type="textarea" :rows="2" maxlength="500" show-word-limit />
        </el-form-item>

        <el-form-item label="活动商品">
          <el-button size="small" @click="addItem">添加商品</el-button>
          <div class="items-editor">
            <div v-for="(item, index) in form.items" :key="index" class="item-row">
              <el-input v-model.number="item.productId" placeholder="商品ID" style="width: 120px" />
              <el-input v-model.number="item.merchantId" placeholder="商家ID" style="width: 120px" />
              <el-input v-model.number="item.activityPrice" placeholder="活动价(元)" style="width: 110px" />
              <el-input v-model.number="item.originPrice" placeholder="原价(元)" style="width: 110px" />
              <el-input v-model.number="item.stock" placeholder="库存" style="width: 90px" />
              <el-button link type="danger" @click="removeItem(index)">移除</el-button>
            </div>
          </div>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="saving" @click="submit">保存</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<style scoped>
.admin-activities {
  padding: 16px;
}

.toolbar {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.tip {
  margin-left: 8px;
  font-size: 12px;
  color: #909399;
}

.items-editor {
  margin-top: 8px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  width: 100%;
}

.item-row {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}
</style>
