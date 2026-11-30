<script setup lang="ts">
import { computed, onBeforeUnmount, ref } from 'vue'
import { uploadCommentImage } from '@/api/interaction'
import type { ImageVO } from '@/types/creator'
import type { ReportInput } from '@/types/report'
import CommentImage from './CommentImage.vue'
import ImageAttachments from './ImageAttachments.vue'
import { ApiError } from '@/utils/request'

/** 通用举报表单：理由、说明与证据图片，提交动作由调用方决定目标接口。 */
const props = defineProps<{
  submitLabel?: string
  maxImages?: number
  evidence?: boolean
  submitReport: (input: ReportInput) => Promise<void>
  prepareVerification: (input: ReportInput) => Promise<() => Promise<boolean>>
}>()

const reason = ref('COPYRIGHT')
const description = ref('')
const images = ref<ImageVO[]>([])
const busy = ref(false)
const uploading = ref(false)
const uploadError = ref('')
const error = ref('')
const unknown = ref(false)
const locked = computed(() => busy.value || uploading.value || unknown.value)
let verifyAttempt: (() => Promise<boolean>) | undefined
let active = true

const maxImages = props.maxImages ?? 6

/** 上传证据图片，复用作品评论私有图片通道。 */
async function upload([file]: File[]) {
  if (!file || locked.value || images.value.length >= maxImages) return
  if (!['image/jpeg', 'image/png', 'image/webp'].includes(file.type) || file.size > 5 * 1024 * 1024) {
    uploadError.value = '请选择不超过 5 MiB 的 JPEG、PNG 或 WebP 图片'
    return
  }
  uploading.value = true
  uploadError.value = ''
  try {
    const image = await uploadCommentImage(file)
    if (active) images.value.push(image)
  } catch (failure) { if (active) uploadError.value = failure instanceof Error ? failure.message : '图片上传失败' }
  finally { uploading.value = false }
}

function input(): ReportInput {
  return { reasonCode: reason.value, description: description.value.trim(), imageIds: images.value.map(image => image.id) }
}

/** 说明与图片至少一项，请求成功后清空草稿。 */
async function submit() {
  if (locked.value) return
  if (!description.value.trim() && !images.value.length) { error.value = '举报说明和证据图片至少填写一项'; return }
  busy.value = true; error.value = ''
  try {
    const material = input()
    verifyAttempt = undefined
    verifyAttempt = await props.prepareVerification(material)
    if (!active) return
    await props.submitReport(material)
    description.value = ''; images.value = []; uploadError.value = ''
  } catch (failure) {
    if (!active) return
    unknown.value = !!verifyAttempt && failure instanceof ApiError && failure.status === 0
    error.value = unknown.value ? '提交结果未知，请先核对已提交的材料。' : failure instanceof Error ? failure.message : '提交失败'
  } finally { busy.value = false }
}

/** 核对持久化材料后才允许重新提交丢失响应的操作。 */
async function verify() {
  if (busy.value || !verifyAttempt) return
  busy.value = true
  try {
    if (await verifyAttempt()) { description.value = ''; images.value = []; uploadError.value = ''; error.value = '' }
    else if (active) error.value = '尚未查到本次材料，已保留输入，可在核对后重试。'
    unknown.value = false
  } catch (failure) { if (active) error.value = failure instanceof Error ? failure.message : '核对失败' }
  finally { busy.value = false }
}

onBeforeUnmount(() => { active = false })
</script>
<template>
  <form
    class="report-dialog"
    @submit.prevent="submit"
  >
    <label v-if="!evidence">举报理由<select
      v-model="reason"
      :disabled="locked"
    ><option value="COPYRIGHT">盗图</option><option value="FALSE_ADVERTISING">虚假宣传</option><option value="OFFSITE">站外引流</option><option value="ABUSE">辱骂</option><option value="OTHER">其他</option></select></label>
    <label>{{ evidence ? '材料说明' : '说明' }}<textarea
      v-model="description"
      maxlength="1000"
      :disabled="locked"
      placeholder="描述需要核实的问题；也可仅附图片证据"
    /></label>
    <ImageAttachments
      label="证据图片"
      :items="images"
      :max="maxImages"
      :disabled="locked"
      :uploading="uploading"
      :error="uploadError"
      @select="upload"
      @remove="images.splice($event, 1)"
    >
      <template #image="{ item, label }">
        <CommentImage
          :image="item"
          :label="`举报${label}`"
          retry-label="重新读取证据图片"
        />
      </template>
    </ImageAttachments>
    <p
      v-if="error"
      class="field-error"
      role="alert"
    >
      {{ error }}
    </p>
    <button
      class="button-primary"
      :disabled="locked"
    >
      {{ busy ? '正在提交…' : submitLabel ?? '提交举报' }}
    </button>
    <button
      v-if="unknown"
      type="button"
      class="button-secondary"
      :disabled="busy"
      @click="verify"
    >
      核对材料
    </button>
  </form>
</template>
<style scoped>
.report-dialog { display: grid; gap: 14px; margin-top: 12px; padding: 16px; border: 1px solid var(--craft-border); border-radius: 10px; background: var(--craft-bg); }
.report-dialog > label { display: grid; gap: 5px; font-size: 13px; font-weight: 600; }
.report-dialog textarea { width: 100%; min-height: 88px; padding: 10px; border: 1px solid var(--craft-border); border-radius: 8px; background: var(--craft-surface); color: var(--craft-ink); font: 400 14px/1.5 var(--craft-font); resize: vertical; }
.report-dialog select { justify-self: start; min-width: min(160px, 100%); }
.report-dialog > :is(.button-primary, .button-secondary) { justify-self: end; min-height: 38px; padding-inline: 14px; }
</style>
