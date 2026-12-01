<script setup lang="ts">
import { computed, nextTick, reactive, ref, useId } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import AppIcon from '@/components/AppIcon.vue'
import AuthField from '@/components/AuthField.vue'
import { useAuthStore } from '@/stores/auth'
import { useAuthForm } from '@/composables/useAuthForm'
import { normalizeEmail, safeRedirect, validateEmail, validatePassword } from '@/utils/auth'

const route = useRoute()
const router = useRouter()
const auth = useAuthStore()
const form = reactive({ email: '', password: '' })
const { errors, message, submitting, validate, showError } = useAuthForm()
// 演示版正文以当前账号和交易功能为依据。
const policies = {
  terms: {
    title: '用户服务协议',
    paragraphs: [
      '匠心集提供手工作品的分享、现货交易、定制需求发布和履约沟通服务。注册使用 QQ 或 163 邮箱，请妥善保管密码和邮箱验证码。',
      '请如实填写作品、定制需求和报价信息，尊重他人的作品与隐私。涉及违规内容时，可以使用平台内的举报入口。',
      '当前项目使用模拟支付、退款和结算。可在订单内查看履约进度并提交售后申请。',
    ],
  },
  privacy: {
    title: '隐私政策',
    paragraphs: [
      '平台使用邮箱和昵称建立账号，并通过邮箱验证码验证注册和找回密码。密码以加盐哈希保存，登录会话使用 Cookie 维持。',
      '邮箱和收货信息不对外公开。下单时会保存该订单的收货信息，创作者仅在发货所需范围内查看。',
      '可在个人中心查看、修改个人资料和管理收货地址。退出登录或重置密码可以结束相应登录会话。',
    ],
  },
}
const activePolicy = ref<keyof typeof policies>('terms')
const policyDialog = ref<HTMLDialogElement>()
const policyTitleId = useId()

async function openPolicy(policy: keyof typeof policies) {
  activePolicy.value = policy
  await nextTick()
  policyDialog.value?.showModal()
}

const notice = computed(() => {
  if (route.query.notice === 'registered') return '注册成功，欢迎加入匠心集。请登录你的账号。'
  if (route.query.notice === 'reset') return '密码已重置，请使用新密码登录。'
  if (route.query.reason === 'expired') return '登录状态已失效，请重新登录。'
  if (route.query.reason === 'connection') return '暂时无法连接服务，请稍后重试。'
  return ''
})

/** 登录成功只使用服务端会话信息，回跳前再次约束站内地址。 */
async function submit() {
  if (submitting.value) return
  if (
    !(await validate({
      email: validateEmail(form.email),
      password: validatePassword(form.password),
    }))
  )
    return
  submitting.value = true
  try {
    await auth.signIn({ email: normalizeEmail(form.email), password: form.password })
    form.password = ''
    const target = safeRedirect(route.query.redirect)
    await router.replace(router.resolve(target).meta.requiresAuth ? target : '/')
  } catch (error) {
    showError(error)
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <h1>欢迎回到匠心集</h1>
  <p
    v-if="notice"
    class="craft-auth__feedback"
    role="status"
  >
    {{ notice }}
  </p>
  <form
    class="craft-auth__form"
    novalidate
    :aria-busy="submitting"
    @submit.prevent="submit"
  >
    <AuthField
      v-model="form.email"
      label="邮箱地址"
      type="email"
      autocomplete="username"
      inputmode="email"
      placeholder="请输入 QQ / 163 邮箱"
      :error="errors.email"
      :disabled="submitting"
    />
    <AuthField
      v-model="form.password"
      label="密码"
      type="password"
      autocomplete="current-password"
      placeholder="请输入密码"
      :error="errors.password"
      :disabled="submitting"
    />
    <p
      v-if="message"
      class="craft-auth__feedback"
      role="alert"
    >
      {{ message }}
    </p>
    <button
      class="craft-auth__submit"
      type="submit"
      :disabled="submitting"
    >
      {{ submitting ? '正在登录…' : '登录' }}
    </button>
  </form>
  <footer class="craft-auth__login-footer">
    <div class="craft-auth__policy-links">
      <button
        v-for="(policy, key) in policies"
        :key="key"
        type="button"
        aria-haspopup="dialog"
        @click="openPolicy(key)"
      >
        《{{ policy.title }}》
      </button>
    </div>
    <p class="craft-auth__trust">
      <span><AppIcon name="lock" />密码安全存储</span>
      <span aria-hidden="true">|</span>
      <span>匠心集官方平台</span>
    </p>
  </footer>
  <dialog
    ref="policyDialog"
    class="craft-auth__policy-dialog"
    :aria-labelledby="policyTitleId"
  >
    <h2 :id="policyTitleId">
      {{ policies[activePolicy].title }}
    </h2>
    <p class="craft-auth__policy-version">
      项目演示版
    </p>
    <p
      v-for="paragraph in policies[activePolicy].paragraphs"
      :key="paragraph"
    >
      {{ paragraph }}
    </p>
    <form method="dialog">
      <button
        type="submit"
        class="button-secondary"
        autofocus
      >
        关闭
      </button>
    </form>
  </dialog>
</template>
