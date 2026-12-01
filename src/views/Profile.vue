<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { Avatar, Calendar, Camera, CircleCheck, User, UserFilled } from '@element-plus/icons-vue'
import { getMe, updateUser, uploadAvatar } from '@/api/user'
import { DEFAULT_AVATAR } from '@/utils/avatar'
import { updateAuthUser } from '@/utils/auth'

const router = useRouter()

const user = ref(null)
const loading = ref(true)
const activeTab = ref('basic')

const profileForm = reactive({ nickname: '', avatar: '' })
const pwdForm = reactive({ oldPassword: '', newPassword: '', confirmPassword: '' })
const profileFormRef = ref(null)
const pwdFormRef = ref(null)
const savingProfile = ref(false)
const savingPwd = ref(false)

// 头像上传状态
const uploadingAvatar = ref(false)

const ROLE_TEXT = { USER: '普通用户', MERCHANT: '商家', ADMIN: '管理员' }
const roleText = computed(() => ROLE_TEXT[user.value?.role] || '-')
const statusText = computed(() =>
  user.value ? (Number(user.value.status) === 0 ? '已禁用' : '正常') : '-',
)
const saving = computed(() => (activeTab.value === 'basic' ? savingProfile.value : savingPwd.value))

const profileRules = {
  nickname: [
    { required: true, message: '请输入用户昵称', trigger: 'blur' },
    { max: 30, message: '昵称不能超过30个字符', trigger: 'blur' },
  ],
}

const pwdRules = {
  oldPassword: [{ required: true, message: '请输入旧密码', trigger: 'blur' }],
  newPassword: [
    { required: true, message: '请输入新密码', trigger: 'blur' },
    { min: 6, max: 32, message: '密码长度需为6-32位', trigger: 'blur' },
  ],
  confirmPassword: [
    {
      required: true,
      validator: (rule, value, callback) => {
        if (!value) return callback(new Error('请再次输入新密码'))
        if (value !== pwdForm.newPassword) return callback(new Error('两次输入的新密码不一致'))
        callback()
      },
      trigger: 'blur',
    },
  ],
}

// 上传头像到阿里云 OSS，成功后即时刷新展示与本地用户信息
const onUploadAvatar = async ({ file }) => {
  if (uploadingAvatar.value) return
  uploadingAvatar.value = true
  try {
    user.value = await uploadAvatar(file)
    profileForm.avatar = user.value.avatar || ''
    // 同步登录态 store，顶栏头像随上传结果即时刷新
    updateAuthUser(user.value)
    ElMessage.success('头像已更新')
  } catch (e) {
    ElMessage.error(e.message)
  } finally {
    uploadingAvatar.value = false
  }
}

// 日期展示：2026-08-22T13:58:00 -> 2026-08-22 13:58:00
const formatDateTime = (t) => (t ? String(t).replace('T', ' ').slice(0, 19) : '')

onMounted(async () => {
  try {
    user.value = await getMe()
    profileForm.nickname = user.value.nickname || ''
    profileForm.avatar = user.value.avatar || ''
  } catch (e) {
    ElMessage.error(e.message)
  } finally {
    loading.value = false
  }
})

// 保存昵称与头像地址；账号(username)是登录凭据，只读展示不可改
const onSaveProfile = async () => {
  try {
    await profileFormRef.value.validate()
  } catch {
    return
  }
  savingProfile.value = true
  try {
    await updateUser({ nickname: profileForm.nickname, avatar: profileForm.avatar })
    const me = await getMe()
    user.value = me
    updateAuthUser(me)
    ElMessage.success('资料已保存')
  } catch (e) {
    ElMessage.error(e.message)
  } finally {
    savingProfile.value = false
  }
}

const onSavePassword = async () => {
  try {
    await pwdFormRef.value.validate()
  } catch {
    return
  }
  savingPwd.value = true
  try {
    await updateUser({
      oldPassword: pwdForm.oldPassword,
      newPassword: pwdForm.newPassword,
    })
    pwdForm.oldPassword = ''
    pwdForm.newPassword = ''
    pwdForm.confirmPassword = ''
    pwdFormRef.value.clearValidate()
    ElMessage.success('密码修改成功')
  } catch (e) {
    ElMessage.error(e.message)
  } finally {
    savingPwd.value = false
  }
}

const onSave = () => (activeTab.value === 'basic' ? onSaveProfile() : onSavePassword())

// 关闭：回到进入本页前的页面，无站内历史时回首页
const onClose = () => {
  if (router.options.history.state.back) router.back()
  else router.push('/')
}
</script>

<template>
  <div class="page">
    <div v-loading="loading" class="page-container profile-container">
      <!-- 左栏：个人信息 -->
      <el-card shadow="never" class="profile-card">
        <template #header>
          <span class="card-title">个人信息</span>
        </template>
        <div class="avatar-block">
          <!-- 头像即换头像入口：悬停显示蒙层，点击选择图片 -->
          <el-upload
            class="avatar-uploader"
            :class="{ 'is-busy': uploadingAvatar }"
            :show-file-list="false"
            accept="image/png,image/jpeg,image/jpg,image/webp"
            :http-request="onUploadAvatar"
          >
            <div class="avatar-ring">
              <el-avatar :size="96" :src="profileForm.avatar || DEFAULT_AVATAR">
                {{ (profileForm.nickname || user?.username || 'U')[0].toUpperCase() }}
              </el-avatar>
              <div class="avatar-mask">
                <el-icon :size="18"><Camera /></el-icon>
                <span>{{ uploadingAvatar ? '上传中…' : '更换头像' }}</span>
              </div>
            </div>
          </el-upload>
        </div>
        <div class="info-list">
          <div class="info-row">
            <span class="info-label"><el-icon><User /></el-icon>用户名称</span>
            <span class="info-value">{{ user?.username || '-' }}</span>
          </div>
          <div class="info-row">
            <span class="info-label"><el-icon><Avatar /></el-icon>用户昵称</span>
            <span class="info-value">{{ user?.nickname || '未设置' }}</span>
          </div>
          <div class="info-row">
            <span class="info-label"><el-icon><CircleCheck /></el-icon>账号状态</span>
            <span class="info-value">{{ statusText }}</span>
          </div>
          <div class="info-row">
            <span class="info-label"><el-icon><UserFilled /></el-icon>用户角色</span>
            <span class="info-value">{{ roleText }}</span>
          </div>
          <div class="info-row">
            <span class="info-label"><el-icon><Calendar /></el-icon>创建日期</span>
            <span class="info-value">{{ formatDateTime(user?.createTime) || '-' }}</span>
          </div>
        </div>
      </el-card>

      <!-- 右栏：基本资料 / 修改密码 -->
      <el-card shadow="never" class="profile-card">
        <template #header>
          <span class="card-title">账号设置</span>
        </template>
        <el-tabs v-model="activeTab" class="setting-tabs">
          <el-tab-pane label="基本资料" name="basic">
            <el-form
              ref="profileFormRef"
              :model="profileForm"
              :rules="profileRules"
              label-width="96px"
              label-position="left"
              @submit.prevent
            >
              <el-form-item label="用户昵称" prop="nickname">
                <el-input
                  v-model.trim="profileForm.nickname"
                  placeholder="请输入用户昵称"
                  maxlength="30"
                  show-word-limit
                />
              </el-form-item>
            </el-form>
          </el-tab-pane>
          <el-tab-pane label="修改密码" name="password">
            <el-form
              ref="pwdFormRef"
              :model="pwdForm"
              :rules="pwdRules"
              label-width="96px"
              label-position="left"
              @submit.prevent
            >
              <el-form-item label="旧密码" prop="oldPassword">
                <el-input
                  v-model="pwdForm.oldPassword"
                  type="password"
                  placeholder="请输入旧密码"
                  show-password
                  autocomplete="current-password"
                />
              </el-form-item>
              <el-form-item label="新密码" prop="newPassword">
                <el-input
                  v-model="pwdForm.newPassword"
                  type="password"
                  placeholder="6-32位"
                  show-password
                  autocomplete="new-password"
                />
              </el-form-item>
              <el-form-item label="确认密码" prop="confirmPassword">
                <el-input
                  v-model="pwdForm.confirmPassword"
                  type="password"
                  placeholder="请再次输入新密码"
                  show-password
                  autocomplete="new-password"
                />
              </el-form-item>
            </el-form>
          </el-tab-pane>
        </el-tabs>
        <!-- 保存作用于当前 Tab：基本资料保存昵称，修改密码提交新密码 -->
        <div class="form-actions">
          <el-button type="primary" :loading="saving" @click="onSave">保存</el-button>
          <el-button type="danger" @click="onClose">关闭</el-button>
        </div>
      </el-card>
    </div>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
}
/* 左右两栏铺满页面宽度：左侧个人信息约 1 份、右侧设置约 2 份，
   左栏有最小宽度兜底，窄屏时切换为单列 */
.profile-container {
  display: grid;
  grid-template-columns: minmax(320px, 1fr) minmax(0, 2fr);
  gap: 24px;
  align-content: start;
}
/* 两张卡片等高：高度由较高一侧撑开，Tab 切换等内容变化只影响卡片内部排版 */
.profile-card {
  display: flex;
  flex-direction: column;
}
.profile-card :deep(.el-card__body) {
  flex: 1;
}
.card-title {
  font-weight: 700;
  font-size: 15px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}
.card-title::before {
  content: '';
  width: 4px;
  height: 16px;
  border-radius: 2px;
  background: var(--pv-ink);
}

/* 左栏：头像 + 信息列表 */
.avatar-block {
  display: flex;
  justify-content: center;
  padding: 10px 0 24px;
}
.avatar-uploader {
  cursor: pointer;
}
.avatar-ring {
  position: relative;
  border-radius: 50%;
}
.avatar-ring :deep(.el-avatar) {
  font-size: 30px;
  display: block;
}
/* 悬停/上传中在头像上盖一层提示，点击即弹图片选择 */
.avatar-mask {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: rgba(23, 24, 28, 0.58);
  color: #fff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  font-size: 11px;
  opacity: 0;
  transition: opacity 0.18s ease;
}
.avatar-uploader:hover .avatar-mask,
.avatar-uploader.is-busy .avatar-mask {
  opacity: 1;
}
.info-list {
  display: flex;
  flex-direction: column;
}
.info-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 12px 2px;
  border-top: 1px solid rgba(116, 132, 160, 0.16);
  font-size: 13px;
}
.info-label {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: var(--pv-text-secondary);
  flex-shrink: 0;
}
.info-value {
  color: var(--pv-text);
  text-align: right;
  overflow-wrap: anywhere;
}

/* 右栏：Tab 表单 */
.setting-tabs :deep(.el-tabs__header) {
  margin-bottom: 24px;
}
/* 右卡内容收成同一列：Tab、表单、按钮同宽；
   列宽按卡片 68% 收缩，窄屏以 520px 兜底并允许铺满 */
.setting-tabs {
  width: max(520px, 68%);
  max-width: 100%;
}
.setting-tabs :deep(.el-form) {
  width: 100%;
}
.form-actions {
  display: flex;
  gap: 12px;
  width: max(520px, 68%);
  max-width: 100%;
  /* 与表单输入区左缘对齐（label-width 96px） */
  padding-left: 96px;
}

@media (max-width: 900px) {
  .profile-container {
    grid-template-columns: 1fr;
  }
}
@media (max-width: 768px) {
  /* 窄屏 label 顶置，按钮与输入框一起回到整行 */
  .form-actions {
    padding-left: 0;
  }
}
/* 触屏无 hover：头像更换蒙层常显，提示可点击 */
@media (hover: none) {
  .avatar-mask {
    opacity: 1;
    background: rgba(23, 24, 28, 0.35);
  }
}
</style>
