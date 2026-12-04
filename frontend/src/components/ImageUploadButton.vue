<script setup lang="ts">
import { computed, ref } from 'vue'
import AppIcon from './AppIcon.vue'

const props = withDefaults(defineProps<{
  inputLabel: string
  buttonLabel?: string
  describedBy?: string
  accept?: string
  multiple?: boolean
  tile?: boolean
  droppable?: boolean
  disabled?: boolean
  uploading?: boolean
}>(), {
  buttonLabel: '添加图片',
  describedBy: undefined,
  accept: 'image/jpeg,image/png,image/webp',
})
const emit = defineEmits<{ select: [files: File[]] }>()
const input = ref<HTMLInputElement>()
const dragging = ref(false)
const disabled = computed(() => props.disabled || props.uploading)

/** 选择和拖放共用业务校验，清空文件输入以便失败后重选同一张。 */
function select(event: Event) {
  const field = event.target as HTMLInputElement
  const files = Array.from(field.files ?? [])
  field.value = ''
  if (!disabled.value && files.length) emit('select', files)
}

function dragOver(event: DragEvent) {
  const transfer = event.dataTransfer
  if (!(props.tile || props.droppable) || !transfer?.types.includes('Files')) return
  event.preventDefault()
  transfer.dropEffect = disabled.value ? 'none' : 'copy'
  dragging.value = !disabled.value
}

function drop(event: DragEvent) {
  dragging.value = false
  const files = Array.from(event.dataTransfer?.files ?? [])
  if (!(props.tile || props.droppable) || !files.length) return
  event.preventDefault()
  if (!disabled.value) emit('select', files)
}
</script>

<template>
  <div
    class="image-upload-control"
    :class="{ 'is-tile': tile, 'is-dragging': dragging }"
    @dragover="dragOver"
    @dragleave="dragging = false"
    @drop="drop"
  >
    <button
      type="button"
      class="button-secondary image-upload-trigger"
      :aria-describedby="describedBy"
      :aria-disabled="disabled ? 'true' : undefined"
      :aria-busy="uploading || undefined"
      @click="!disabled && input?.click()"
    >
      <span
        v-if="uploading"
        class="image-upload-spinner"
        aria-hidden="true"
      />
      <AppIcon
        v-else
        name="image"
      />
      <span class="image-upload-label">{{ uploading ? '正在上传…' : buttonLabel }}</span>
      <small v-if="tile && !disabled">或拖入{{ multiple ? '图片' : '一张图片' }}</small>
    </button>
    <input
      ref="input"
      type="file"
      hidden
      :accept="accept"
      :aria-label="inputLabel"
      :multiple="multiple"
      :disabled="disabled"
      @change="select"
    >
  </div>
</template>

<style scoped>
.image-upload-control { min-width: 0; }
.image-upload-control input { display: none; }
.image-upload-trigger { justify-content: center; min-height: 38px; gap: 7px; font-weight: 600; }
.image-upload-trigger > * { pointer-events: none; }
.image-upload-trigger[aria-disabled='true'] { cursor: default; color: var(--craft-muted); }
.image-upload-trigger[aria-disabled='true']:hover { background: var(--craft-surface); }
.image-upload-trigger[aria-busy='true'] { cursor: progress; }
.image-upload-trigger:focus-visible { outline-offset: 3px; }
.is-tile .image-upload-trigger {
  display: flex;
  flex-direction: column;
  width: 100%;
  aspect-ratio: var(--image-tile-ratio, 1);
  padding: 8px 4px;
  border: 1px dashed #c7bcad;
  border-radius: 10px;
  background: #faf9f6;
  color: #713f12;
  text-align: center;
}
.is-tile .image-upload-trigger :is(.app-icon, .image-upload-spinner) { width: 22px; height: 22px; }
.image-upload-trigger small { color: var(--craft-muted); font-size: 11px; font-weight: 400; }
.is-tile .image-upload-trigger:not([aria-disabled]):hover,
.is-dragging .image-upload-trigger:not([aria-disabled]) {
  border-color: #a16207;
  background: #fffbeb;
}
.is-tile .image-upload-trigger[aria-disabled='true'] { border-color: var(--craft-border); background: var(--craft-bg); color: var(--craft-muted); }
.image-upload-spinner {
  width: 16px;
  height: 16px;
  flex: 0 0 auto;
  border: 2px solid currentColor;
  border-right-color: transparent;
  border-radius: 50%;
  animation: image-upload-spin .7s linear infinite;
}
@keyframes image-upload-spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) { .image-upload-spinner { animation: none; } }
</style>
