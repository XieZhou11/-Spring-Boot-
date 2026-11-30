<script setup lang="ts">
import { usePageActivation } from '@/utils/pageActivation'
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { onBeforeRouteLeave, onBeforeRouteUpdate, useRoute, useRouter, type RouteLocationResolved } from 'vue-router'
import AppIcon from '@/components/AppIcon.vue'
import ChatAvatar from '@/components/ChatAvatar.vue'
import HistoryBackLink from '@/components/HistoryBackLink.vue'
import { useListQuery } from '@/composables/useListQuery'
import { useHistoryReturn } from '@/composables/useHistoryReturn'
import PrivateImage from '@/components/PrivateImage.vue'
import { getProfile } from '@/api/account'
import { getConversation, getMessages, readConversation, sendMessage, uploadPrivateImage } from '@/api/customRequest'
import { getOrder } from '@/api/quote'
import { useNotificationsStore } from '@/stores/notifications'
import { useAuthStore } from '@/stores/auth'
import { requestStatus } from '@/utils/customRequest'
import { orderStatus, progressNodeName } from '@/utils/quote'
import { readConversationDraft, saveConversationDraft, type ConversationAttempt } from '@/utils/conversationDraft'
import { ApiError } from '@/utils/request'
import type { ChatMessageVO, ConversationVO } from '@/types/customRequest'
import '@/assets/styles/custom-request.css'
import { useConfirmation } from '@/composables/useConfirmation'
import { hasOrderReturn } from '@/utils/orderDetail'
import { imageRenewalDelay } from '@/utils/imageExpiry'

const confirm = useConfirmation()
const route = useRoute(); const router = useRouter(); const notifications = useNotificationsStore(); const auth = useAuthStore()
const { page } = useListQuery()
const { source } = useHistoryReturn()
const conversation = ref<ConversationVO>(); const messages = ref<ChatMessageVO[]>([]); const hasOlder = ref(false)
const ownAvatarUrl = ref(''); const otherAvatarUrl = ref('')
const loading = ref(false); const olderLoading = ref(false); const sending = ref(false); const uploading = ref(false); const uncertain = ref(false)
const content = ref(''); const error = ref(''); const loadError = ref(''); const readError = ref(''); const transcript = ref<HTMLElement>()
const hasNewMessages = ref(false)
const imageInput = ref<HTMLInputElement>()
const referencedNode = ref<{ id: string; nodeCode: string }>(); const referenceLoading = ref(false); const referenceError = ref('')
let referenceRevision = 0; let restoredReferenceId: string | undefined; let activeDraftId = ''; let activeDraftUserId = ''
let generation = 0; let refreshing = false; let refreshAgain = false; let disposed = false; let observer: IntersectionObserver | undefined
// HTTP已补齐游标独立于乐观合并的发送结果，避免自己的较新消息跳过断线缺口。
let syncCursor: string | undefined
let readTimer: ReturnType<typeof setTimeout> | undefined; let desiredRead = '0'; let acknowledgedRead = '0'; let readingGeneration: number | undefined
const attempt = ref<ConversationAttempt>()
const pendingImages = computed(() => attempt.value?.kind === 'images')
const imageDisabled = computed(() => sending.value || uploading.value || uncertain.value || pendingImages.value || !conversation.value?.canSend)
const id = () => String(route.params.id)
const orderEnded = computed(() => ['COMPLETED', 'CANCELLED', 'REFUNDED'].includes(conversation.value?.orderStatus || ''))
const canReturnToOrder = computed(() => !!(conversation.value?.orderId && hasOrderReturn(router, route, conversation.value.orderId)))
function returnToOrder() { if (canReturnToOrder.value) router.back() }
const conversationList = computed(() => ({ path: '/messages/conversations', query: page.value > 1 ? { page: String(page.value) } : undefined }))
/** 仅同一需求的实际来路可作为会话的上一级。 */
function acceptsRequestDetail(location: RouteLocationResolved) {
  return location.name === 'custom-request-detail' && location.params.id === conversation.value?.requestId
}
function acceptsConversationList(location: RouteLocationResolved) { return location.path === conversationList.value.path }
const requestSource = computed(() => source(acceptsRequestDetail))
/** 同一会话的本人消息共用一个签名。离开时取消续签，忽略尚未返回的个人资料。 */
watch(() => {
  const userId = auth.session?.userId
  return userId && messages.value.some(message => message.senderId === userId) ? userId : undefined
}, (userId, _previous, onCleanup) => {
  ownAvatarUrl.value = ''
  if (!userId) return
  let active = true
  let timer: ReturnType<typeof setTimeout> | undefined
  onCleanup(() => { active = false; clearTimeout(timer) })

  async function refreshOwnAvatar() {
    try {
      const profile = await getProfile()
      if (!active) return
      ownAvatarUrl.value = profile.avatarUrl || ''
      const delay = imageRenewalDelay(profile.avatarExpiresAt)
      if (ownAvatarUrl.value && delay !== undefined) timer = setTimeout(() => void refreshOwnAvatar(), delay)
    } catch { if (active) ownAvatarUrl.value = '' }
  }
  void refreshOwnAvatar()
})

/** 续签只读取会话详情里的头像字段，避免重新补拉消息或覆盖实时交易状态。 */
watch(conversation, (detail, _previous, onCleanup) => {
  otherAvatarUrl.value = detail?.otherAvatarUrl || ''
  if (!detail) return
  const conversationId = detail.id
  let active = true
  let timer: ReturnType<typeof setTimeout> | undefined
  onCleanup(() => { active = false; clearTimeout(timer) })

  function schedule(expiresAt: string | null) {
    const delay = imageRenewalDelay(expiresAt)
    if (otherAvatarUrl.value && delay !== undefined) timer = setTimeout(() => void refreshOtherAvatar(), delay)
  }
  async function refreshOtherAvatar() {
    try {
      const result = await getConversation(conversationId)
      if (!active) return
      otherAvatarUrl.value = result.otherAvatarUrl || ''
      schedule(result.otherAvatarExpiresAt)
    } catch { if (active) otherAvatarUrl.value = '' }
  }
  schedule(detail.otherAvatarExpiresAt)
})

/** 交易卡片：订单会话优先展示订单快照，其次需求状态；两者都没有时不渲染。 */
const tradeCard = computed(() => {
  const current = conversation.value
  if (!current) return null
  if (current.orderId && (current.orderTitle || current.orderStatus)) {
    return {
      kind: 'order' as const,
      title: current.orderTitle || '关联订单',
      amount: current.orderAmount,
      statusText: orderStatus[current.orderStatus || ''] || current.orderStatus || '',
      coverImageId: current.orderCoverImageId,
      orderId: current.orderId,
      pendingPay: current.orderStatus === 'PENDING_PAY',
      action: current.canPayOrder ? '去支付' : '查看订单',
    }
  }
  if (current.requestId && (current.requestTitle || current.requestStatus)) {
    return {
      kind: 'request' as const,
      title: current.requestTitle || '关联需求',
      amount: null,
      statusText: requestStatus[current.requestStatus || ''] || current.requestStatus || '',
      coverImageId: null,
      requestId: current.requestId,
      action: '查看需求',
    }
  }
  return null
})
const chatTimeZone = 'Asia/Shanghai'
const chatDay = new Intl.DateTimeFormat('zh-CN', { timeZone: chatTimeZone, year: 'numeric', month: 'numeric', day: 'numeric' })
const chatDateLabel = new Intl.DateTimeFormat('zh-CN', { timeZone: chatTimeZone, month: 'numeric', day: 'numeric' })
const chatTime = new Intl.DateTimeFormat('zh-CN', { timeZone: chatTimeZone, hour: '2-digit', minute: '2-digit', hourCycle: 'h23' })
/** 日期分隔和时间标签统一按上海时区，连续消息在同一分钟内只显示一次时间。 */
const messageGroups = computed(() => {
  const groups: Array<{ key: string; minute: number; time: string; dayLabel: string; messages: ChatMessageVO[] }> = []
  const now = Date.now()
  const today = chatDay.format(now)
  const yesterday = chatDay.format(now - 86_400_000)
  const minuteRuns = new Map<number, number>()
  let previousDay = ''
  for (const message of messages.value) {
    const date = new Date(message.createdAt)
    const minute = Math.floor(date.getTime() / 60_000)
    const existing = groups.at(-1)
    if (existing?.minute === minute) {
      existing.messages.push(message)
      continue
    }
    const day = chatDay.format(date)
    const dayLabel = day === previousDay ? '' : day === today ? '今天' : day === yesterday ? '昨天' : chatDateLabel.format(date)
    // 向上补历史时，同一分钟的前置消息应复用已有分组和未变更的气泡。
    const run = minuteRuns.get(minute) || 0
    minuteRuns.set(minute, run + 1)
    groups.push({ key: `${minute}-${run}`, minute, time: chatTime.format(date), dayLabel, messages: [message] })
    previousDay = day
  }
  return groups
})
/** 引用只附加到原草稿，不替换正文，也不在跳转后自动发送消息。 */
async function resolveReference() {
  const current = ++referenceRevision
  const requested = uncertain.value && attempt.value?.kind === 'text'
    ? attempt.value.body.referencedNodeId
    : typeof route.query.progressNodeId === 'string' ? route.query.progressNodeId : restoredReferenceId
  restoredReferenceId = requested
  referencedNode.value = undefined; referenceError.value = ''; referenceLoading.value = false
  if (!requested || !conversation.value?.orderId) return
  referenceLoading.value = true
  try {
    const detail = await getOrder(conversation.value.orderId)
    if (current !== referenceRevision) return
    const node = detail.progressNodes.find(value => value.id === requested)
    if (!node) { restoredReferenceId = undefined; referenceError.value = '所引用的进度不属于当前订单，未附加引用。'; return }
    referencedNode.value = { id: node.id, nodeCode: node.nodeCode }
  } catch (failure) { if (current === referenceRevision) referenceError.value = failure instanceof Error ? failure.message : '节点引用读取失败，请重试' }
  finally { if (current === referenceRevision) referenceLoading.value = false }
}
function keepDraft() {
  if (!activeDraftUserId || activeDraftUserId !== auth.session?.userId || !activeDraftId) return
  const currentAttempt = attempt.value
  saveConversationDraft(activeDraftUserId, activeDraftId, {
    content: content.value,
    referencedNodeId: referencedNode.value?.id ?? restoredReferenceId,
    attempt: currentAttempt ? { kind: currentAttempt.kind, body: { ...currentAttempt.body, imageIds: [...currentAttempt.body.imageIds] } } : undefined,
    uncertain: uncertain.value,
  })
}
/** 唯一编号去重，字符串大整数比较避免序号精度丢失。 */
function merge(items: ChatMessageVO[]) { const map = new Map(messages.value.map(message => [message.id, message])); for (const message of items) map.set(message.id, message); messages.value = [...map.values()].sort((a, b) => BigInt(a.seqNo) < BigInt(b.seqNo) ? -1 : 1) }
function atBottom() { const node = transcript.value; return !node || node.scrollHeight - node.scrollTop - node.clientHeight < 70 }
function clearLatestHint() { if (atBottom()) hasNewMessages.value = false }

function scrollToLatest() {
  if (transcript.value) transcript.value.scrollTop = transcript.value.scrollHeight
  hasNewMessages.value = false
}

function showLatest() {
  scrollToLatest()
  transcript.value?.focus({ preventScroll: true })
}

async function observe(scrollBottom: boolean) {
  const expected = generation
  await nextTick()
  if (disposed || expected !== generation) return
  if (scrollBottom) scrollToLatest()
  observer?.disconnect()
  // 只把在当前可见窗口实际出现的消息推进已读；隐藏标签页不消耗未读。
  observer = new IntersectionObserver(entries => {
    if (expected !== generation || document.visibilityState !== 'visible' || !document.hasFocus()) return
    for (const entry of entries) { const seq = (entry.target as HTMLElement).dataset.seq; if (entry.isIntersecting && seq && BigInt(seq) > BigInt(desiredRead)) desiredRead = seq }
    clearTimeout(readTimer); readTimer = setTimeout(() => void markRead(), 150)
  }, { threshold: 0.15 })
  transcript.value?.querySelectorAll('[data-seq]').forEach(node => observer!.observe(node))
}
async function markRead() {
  if (readingGeneration === generation || disposed || !conversation.value || BigInt(desiredRead) <= BigInt(acknowledgedRead) || document.visibilityState !== 'visible' || !document.hasFocus()) return
  const current = generation; const target = desiredRead; readingGeneration = current
  try { await readConversation(id(), target); if (current === generation) { acknowledgedRead = target; readError.value = ''; void notifications.refreshChatUnread() } }
  catch { if (current === generation) readError.value = '已读状态同步失败，点击重试。' }
  finally { if (readingGeneration === current) readingGeneration = undefined; if (current === generation && !readError.value && BigInt(desiredRead) > BigInt(acknowledgedRead)) void markRead() }
}
/** 每页补拉到达时判断是否贴近底部，保留等待响应期间滚动过的阅读位置。 */
async function refresh(initial = false) {
  if (refreshing) { refreshAgain = true; return }
  refreshing = true; const current = generation; loading.value = true
  try {
    const detail = await getConversation(id())
    if (current !== generation) return
    const previousOrderId = conversation.value?.orderId
    conversation.value = detail; acknowledgedRead = detail.readSeq || '0'
    if (initial || previousOrderId !== detail.orderId) void resolveReference()
    let cursor = initial ? undefined : syncCursor
    do {
      const result = await getMessages(id(), cursor ? { afterSeq: cursor } : undefined)
      if (current !== generation) return
      const latest = messages.value.at(-1)
      const follow = !cursor || atBottom()
      if (!follow && latest && result.items.some(message => BigInt(message.seqNo) > BigInt(latest.seqNo))) hasNewMessages.value = true
      if (result.items.length) merge(result.items)
      syncCursor = result.items.at(-1)?.seqNo || cursor || '0'
      if (!cursor) hasOlder.value = result.hasMore
      await observe(follow)
      if (current !== generation || !cursor) break
      if (!result.hasMore || !result.items.length) break
      cursor = result.items.at(-1)!.seqNo
    } while (!disposed)
    if (current === generation) loadError.value = ''
  } catch (failure) { if (current === generation) loadError.value = failure instanceof Error ? failure.message : '消息读取失败' }
  finally { refreshing = false; loading.value = false; if (refreshAgain && !disposed) { refreshAgain = false; void refresh() } }
}
async function older() {
  if (!messages.value.length || olderLoading.value) return
  const current = generation; olderLoading.value = true
  const node = transcript.value; const height = node?.scrollHeight || 0
  try { const result = await getMessages(id(), { beforeSeq: messages.value[0]!.seqNo }); if (current !== generation) return; merge(result.items); hasOlder.value = result.hasMore; await observe(false); if (node) node.scrollTop += node.scrollHeight - height }
  catch (failure) { if (current === generation) loadError.value = failure instanceof Error ? failure.message : '历史消息读取失败' }
  finally { olderLoading.value = false }
}
async function send() {
  if (sending.value || uploading.value || (!conversation.value?.canSend && !uncertain.value)) return
  if (uncertain.value || pendingImages.value) {
    if (attempt.value) await deliver(attempt.value)
    return
  }
  if (referenceLoading.value || referenceError.value) return
  const text = content.value.trim()
  if (!text || text.length > 500) { error.value = '请输入 1—500 字文字，或上传图片'; return }
  const referencedNodeId = referencedNode.value?.id
  const previous = attempt.value?.body
  if (!previous || previous.content !== text || previous.referencedNodeId !== referencedNodeId) {
    attempt.value = { kind: 'text', body: { content: text, imageIds: [], referencedNodeId, clientMessageKey: crypto.randomUUID() } }
  }
  if (attempt.value) await deliver(attempt.value)
}

/** 一次选择发为一条纯图片消息。全部上传成功后才提交，文字草稿保持独立。 */
async function sendImages(event: Event) {
  const input = event.currentTarget as HTMLInputElement
  const files = Array.from(input.files ?? [])
  input.value = ''
  if (!files.length || imageDisabled.value) return
  error.value = ''
  if (files.length > 3) { error.value = '最多上传 3 张图片'; return }
  if (files.some(file => file.size > 5 * 1024 * 1024)) { error.value = '每张图片不能超过 5MB'; return }

  const current = generation
  const conversationId = id()
  const imageIds: string[] = []
  uploading.value = true
  try {
    for (const file of files) {
      const image = await uploadPrivateImage(file, conversationId)
      if (current !== generation) return
      imageIds.push(image.id)
    }
  } catch (failure) {
    if (current === generation) error.value = `${failure instanceof Error ? failure.message : '图片上传失败'}。请重新选择图片。`
    return
  } finally {
    if (current === generation) uploading.value = false
  }
  attempt.value = { kind: 'images', body: { content: '', imageIds, clientMessageKey: crypto.randomUUID() } }
  await deliver(attempt.value)
}

function discardPendingImages() {
  attempt.value = undefined
  error.value = ''
  keepDraft()
}

/** 文字和图片走同一发送入口，重试严格复用原消息与幂等键。 */
async function deliver(message: ConversationAttempt) {
  error.value = ''
  sending.value = true
  const current = generation
  try {
    const result = await sendMessage(id(), message.body)
    if (current !== generation) return
    merge([result])
    if (message.kind === 'text') {
      content.value = ''
      referencedNode.value = undefined
      restoredReferenceId = undefined
    }
    attempt.value = undefined
    uncertain.value = false
    await observe(true); void refresh()
  } catch (failure) {
    if (current !== generation) return
    uncertain.value = !(failure instanceof ApiError) || !failure.status || failure.status >= 500
    const recovery = message.kind === 'images' ? '。图片可重试发送。' : '。输入已保留。'
    error.value = `${failure instanceof Error ? failure.message : '发送失败'}${uncertain.value ? '。发送结果未知，请重试确认；同一条消息不会重复发送。' : recovery}`
    if (failure instanceof ApiError && failure.retryAfter) error.value += ` 请在 ${failure.retryAfter} 秒后重试。`
    if (!uncertain.value) void refresh()
  } finally {
    if (current === generation) {
      sending.value = false
      keepDraft()
    }
  }
}
function focused() { if (document.visibilityState === 'visible') { void refresh(); void observe(false); if (!notifications.connected) void notifications.reconnect() } }
watch(() => notifications.chatUpdate, update => {
  if (update.all || update.conversationIds.includes(id())) void refresh()
})
watch([() => route.params.id, () => auth.session?.userId], () => {
  if (!route.path.startsWith('/messages/conversations/')) return
  activeDraftId = id(); activeDraftUserId = auth.session?.userId || ''
  generation++; referenceRevision++; observer?.disconnect(); clearTimeout(readTimer); syncCursor = undefined; messages.value = []; conversation.value = undefined; content.value = ''; uploading.value = false; sending.value = false; error.value = ''; loadError.value = ''; readError.value = ''; referencedNode.value = undefined; referenceError.value = ''; referenceLoading.value = false; attempt.value = undefined; uncertain.value = false; desiredRead = '0'; acknowledgedRead = '0'
  hasNewMessages.value = false
  const draft = auth.session?.userId ? readConversationDraft(auth.session.userId, id()) : undefined
  if (draft) { content.value = draft.content; attempt.value = draft.attempt; uncertain.value = draft.uncertain; restoredReferenceId = draft.referencedNodeId }
  else restoredReferenceId = undefined
  if (activeDraftUserId) void refresh(true)
}, { immediate: true })
watch(() => route.query.progressNodeId, () => { if (conversation.value) void resolveReference() })
let lastCompositionEnd = Number.NEGATIVE_INFINITY
function rememberCompositionEnd() { lastCompositionEnd = performance.now() }

/** 组字期间保留原生选词，组字完成后的伴随回车只拦截一次。 */
async function handleComposerEnter(event: KeyboardEvent) {
  if (event.defaultPrevented || event.shiftKey || event.isComposing || event.keyCode === 229) return
  event.preventDefault()
  if (performance.now() - lastCompositionEnd < 50) {
    lastCompositionEnd = Number.NEGATIVE_INFINITY
    return
  }
  if (event.repeat) return
  const field = event.currentTarget as HTMLTextAreaElement
  await send()
  await nextTick()
  // 发送期间禁用输入框会丢失焦点，用户未转向其他控件时恢复连续输入。
  if (field.isConnected && document.activeElement === document.body) field.focus({ preventScroll: true })
}

async function canLeave() {
  if (!auth.session) return true
  if (sending.value || uploading.value) return false
  const allowed = !(content.value || pendingImages.value || uncertain.value) || await confirm({ title: '离开会话？', message: '还有未发送或结果未确认的消息。草稿将在本次使用期间保留。', confirmLabel: '确认离开' })
  if (allowed) keepDraft()
  return allowed
}
onBeforeRouteLeave(canLeave)
onBeforeRouteUpdate(to => to.params.id === route.params.id || canLeave())
onBeforeUnmount(() => { keepDraft(); disposed = true; generation++; referenceRevision++; observer?.disconnect(); clearTimeout(readTimer) })
usePageActivation(focused)
</script>
<template>
  <div class="conversation-current">
    <button
      v-if="canReturnToOrder"
      type="button"
      class="conversation-order-back button-secondary"
      @click="returnToOrder"
    >
      <span aria-hidden="true">←</span> 返回订单
    </button>
    <HistoryBackLink
      v-if="requestSource && !canReturnToOrder"
      :fallback="requestSource.fullPath"
      :accept="acceptsRequestDetail"
      class="conversation-back is-primary-return"
    >
      <span aria-hidden="true">←</span> 返回需求详情
    </HistoryBackLink>
    <HistoryBackLink
      v-else
      :fallback="conversationList"
      :accept="acceptsConversationList"
      class="conversation-back"
      :class="{ 'is-primary-return': !canReturnToOrder }"
    >
      <span aria-hidden="true">←</span> 返回会话列表
    </HistoryBackLink>
    <header class="conversation-header">
      <div>
        <h2>{{ conversation?.otherNickname || '交易会话' }}</h2>
      </div>
      <div class="conversation-tools">
        <button
          type="button"
          class="button-secondary"
          :disabled="loading"
          @click="refresh()"
        >
          刷新消息
        </button>
        <button
          v-if="!notifications.connected"
          type="button"
          class="inline-button conversation-reconnect"
          @click="notifications.reconnect"
        >
          重新连接
        </button>
      </div>
    </header>
    <!-- 交易上下文常驻卡片：买家进入会话即可看到成交对象、金额和当前状态。 -->
    <section
      v-if="tradeCard"
      class="conversation-trade-card"
      :aria-label="tradeCard.kind === 'order' ? '关联订单信息' : '关联需求信息'"
    >
      <PrivateImage
        v-if="tradeCard.coverImageId"
        :image-id="tradeCard.coverImageId"
        scope="stock"
        :order-id="tradeCard.orderId"
        :label="`${tradeCard.title}封面`"
        class="trade-card-cover"
      />
      <div class="trade-card-main">
        <RouterLink
          class="trade-card-title"
          :to="tradeCard.kind === 'order' ? `/orders/${tradeCard.orderId}` : `/requests/${tradeCard.requestId}`"
        >{{ tradeCard.title }}</RouterLink>
        <div class="trade-card-meta">
          <span
            class="trade-card-status"
            :class="{ 'is-pay': tradeCard.pendingPay }"
          >{{ tradeCard.statusText }}</span>
          <span
            v-if="tradeCard.amount"
            class="trade-card-amount"
          >¥ {{ tradeCard.amount }}</span>
        </div>
      </div>
      <RouterLink
        class="button-primary trade-card-action"
        :to="tradeCard.kind === 'order' ? `/orders/${tradeCard.orderId}` : `/requests/${tradeCard.requestId}`"
      >{{ tradeCard.action }} <AppIcon name="arrow" /></RouterLink>
    </section>
    <p
      v-if="loadError"
      class="form-alert"
      role="alert"
    >
      {{ loadError }}
    </p>
    <p
      v-if="readError"
      class="chat-state"
      role="status"
    >
      <button
        type="button"
        class="inline-button"
        @click="markRead"
      >
        {{ readError }}
      </button>
    </p>
    <p
      v-if="!conversation && loading"
      class="account-loading"
      role="status"
    >
      正在读取会话…
    </p>
    <div
      v-if="conversation"
      class="chat-panel"
    >
      <p
        v-if="!conversation.canSend"
        class="chat-state"
        role="status"
      >
        <AppIcon name="lock" />
        {{ conversation.sendDisabledReason || conversation.archiveReason || '会话已归档，只能查阅历史记录。' }}
      </p>
      <p
        v-else-if="orderEnded"
        class="chat-state"
      >
        订单已结束，双方仍可沟通与补充证据。
      </p>
      <div
        ref="transcript"
        class="chat-transcript"
        role="log"
        aria-label="沟通消息"
        aria-live="polite"
        tabindex="0"
        @scroll.passive="clearLatestHint"
      >
        <button
          v-if="hasOlder"
          type="button"
          class="inline-button chat-older"
          :disabled="olderLoading"
          @click="older"
        >
          {{ olderLoading ? '读取中…' : '加载更早消息' }}
        </button><p
          v-if="!messages.length"
          class="chat-empty"
        >
          {{ loading ? '正在读取消息…' : '暂无消息' }}
        </p><template
          v-for="group in messageGroups"
          :key="group.key"
        >
          <div
            v-if="group.dayLabel"
            class="chat-day-divider"
            role="separator"
          >
            {{ group.dayLabel }}
          </div>
          <time
            class="chat-group-time"
            :datetime="group.messages[0]!.createdAt"
          >
            {{ group.time }}
          </time>
          <article
            v-for="message in group.messages"
            :key="message.id"
            :data-seq="message.seqNo"
            class="chat-message"
            :class="{ mine: message.senderId === auth.session?.userId }"
          >
            <ChatAvatar
              class="chat-message-avatar"
              :url="message.senderId === auth.session?.userId ? ownAvatarUrl : otherAvatarUrl"
              :nickname="message.senderId === auth.session?.userId ? auth.session?.nickname : conversation.otherNickname"
              :label="message.senderId === auth.session?.userId ? '我的头像' : `${conversation.otherNickname}的头像`"
            />
            <div class="chat-message-body">
              <div class="chat-bubble">
                <RouterLink
                  v-if="message.referencedNodeId && conversation.orderId"
                  class="progress-reference"
                  :to="`/orders/${conversation.orderId}#progress-${message.referencedNodeId}`"
                >引用进度：{{ progressNodeName[message.referencedNodeCode || ''] || '制作节点' }} ↗</RouterLink>
                <p v-if="message.content">
                  {{ message.content }}
                </p>
                <div
                  v-if="message.imageIds.length"
                  class="request-images"
                >
                  <PrivateImage
                    v-for="(imageId, index) in message.imageIds"
                    :key="imageId"
                    :image-id="imageId"
                    scope="chat"
                    :label="`消息图片 ${index + 1}`"
                  />
                </div>
              </div>
            </div>
          </article>
        </template>
      </div>
      <div
        v-if="hasNewMessages"
        class="chat-latest"
      >
        <button
          type="button"
          class="button-secondary"
          @click="showLatest"
        >
          查看最新消息 <AppIcon name="arrow" />
        </button>
      </div>
      <form
        v-if="conversation.canSend || pendingImages || uncertain"
        class="chat-compose"
        @submit.prevent="send"
      >
        <p
          v-if="error"
          class="form-alert"
          role="alert"
        >
          {{ error }}
        </p>
        <p
          v-if="referenceLoading"
          class="field-help"
        >
          正在核验节点引用…
        </p><p
          v-if="referenceError"
          class="form-alert"
          role="alert"
        >
          {{ referenceError }} <button
            type="button"
            class="inline-button"
            @click="resolveReference"
          >
            重新核验引用
          </button><button
            type="button"
            class="inline-button"
            @click="referenceError = ''; restoredReferenceId = undefined"
          >
            取消引用
          </button>
        </p>
        <div
          v-if="referencedNode"
          class="progress-reference"
        >
          引用进度：{{ progressNodeName[referencedNode.nodeCode] || referencedNode.nodeCode }}<button
            type="button"
            class="inline-button"
            :disabled="sending || uncertain"
            @click="referencedNode = undefined; restoredReferenceId = undefined"
          >
            移除引用
          </button>
        </div>
        <label class="chat-input-field">
          <span class="visually-hidden">沟通内容</span>
          <textarea
            v-model="content"
            rows="2"
            maxlength="500"
            :disabled="sending || uncertain || pendingImages"
            placeholder="输入消息…"
            aria-label="沟通内容"
            enterkeyhint="send"
            @compositionend="rememberCompositionEnd"
            @keydown.enter="handleComposerEnter"
          />
        </label>
        <div class="chat-compose-toolbar">
          <button
            type="button"
            class="chat-image-button"
            aria-label="消息图片上传"
            :title="uploading ? '正在上传图片' : '上传图片'"
            :aria-busy="uploading"
            :disabled="imageDisabled"
            @click="imageInput?.click()"
          >
            <span
              v-if="uploading"
              class="chat-image-spinner"
              aria-hidden="true"
            />
            <AppIcon
              v-else
              name="image"
            />
          </button>
          <input
            ref="imageInput"
            type="file"
            accept="image/jpeg,image/png,image/webp"
            multiple
            hidden
            aria-label="消息图片"
            :disabled="imageDisabled"
            @change="sendImages"
          >
          <span class="field-help">{{ content.length }} / 500</span>
          <button
            v-if="pendingImages && !uncertain && !sending"
            type="button"
            class="inline-button"
            @click="discardPendingImages"
          >
            放弃本次图片
          </button>
          <button
            type="submit"
            class="button-primary chat-send-button"
            :disabled="sending || uploading || (!uncertain && (!conversation.canSend || (!pendingImages && (referenceLoading || !!referenceError))))"
          >
            {{ sending ? '正在发送…' : uncertain ? '重试确认发送' : pendingImages ? '重试发送图片' : '发送' }}
            <AppIcon name="arrow" />
          </button>
        </div>
      </form>
    </div>
  </div>
</template>
