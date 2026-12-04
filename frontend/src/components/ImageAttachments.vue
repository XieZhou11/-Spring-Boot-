<script setup lang="ts" generic="T extends string | { id: string }">
import { computed, nextTick, ref, useId } from 'vue'
import AppIcon from './AppIcon.vue'
import ImageUploadButton from './ImageUploadButton.vue'

const props = defineProps<{
  label: string
  inputLabel?: string
  items: T[]
  max?: number
  hint?: string
  error?: string
  gallery?: boolean
  compact?: boolean
  cover?: boolean
  multiple?: boolean
  disabled?: boolean
  uploading?: boolean
}>()
const emit = defineEmits<{
  select: [files: File[]]
  remove: [index: number]
  move: [index: number, offset: number]
}>()
defineSlots<{ image: (props: { item: T; label: string }) => unknown }>()
const hintId = useId()
const grid = ref<HTMLElement>()
const selectionError = ref('')
const full = computed(() => props.max !== undefined && props.items.length >= props.max)
const locked = computed(() => props.disabled || props.uploading)

/** 拖放与文件选择沿用各表单原有的单选、多选和上传限制。 */
function pick(files: File[]) {
  if (locked.value || full.value) return
  selectionError.value = !props.multiple && files.length > 1 ? '请一次添加一张图片' : ''
  if (!selectionError.value) emit('select', files)
}

/** 移除缩略图后，将键盘焦点交给后一张或添加入口。 */
async function remove(index: number) {
  const previous = document.activeElement
  emit('remove', index)
  await nextTick()
  if (previous?.isConnected || !grid.value) return
  const actions = grid.value.querySelectorAll<HTMLButtonElement>('.image-attachments__remove')
  const next = actions[Math.min(index, actions.length - 1)] ?? grid.value.querySelector<HTMLButtonElement>('.image-upload-trigger')
  next?.focus({ preventScroll: true })
}
</script>

<template>
  <fieldset
    class="image-attachments"
    :class="{ 'image-attachments--gallery': gallery, 'image-attachments--compact': compact }"
  >
    <legend :class="compact ? 'sr-only' : 'image-attachments__heading'">
      <span>{{ label }}</span>
      <span
        class="image-attachments__count"
        aria-live="polite"
      >{{ items.length }}{{ max === undefined ? '' : ` / ${max}` }} 张</span>
    </legend>
    <p
      v-if="!compact"
      :id="hintId"
      class="image-attachments__hint"
    >
      JPG、PNG 或 WebP · 单张最多 5 MiB<span v-if="hint"> · {{ hint }}</span>
    </p>
    <div
      ref="grid"
      class="image-attachments__grid"
    >
      <div
        v-for="(item, index) in items"
        :key="typeof item === 'string' ? item : item.id"
        class="image-attachments__item"
      >
        <div class="image-attachments__preview">
          <slot
            name="image"
            :item="item"
            :label="`${label} ${index + 1}`"
          />
          <span
            v-if="cover && index === 0"
            class="image-attachments__cover"
          >封面</span>
          <button
            type="button"
            class="image-attachments__remove"
            :aria-label="`移除${label} ${index + 1}`"
            :disabled="locked"
            title="移除图片"
            @click="remove(index)"
          >
            <AppIcon name="close" />
          </button>
        </div>
        <div
          v-if="gallery && items.length > 1"
          class="image-attachments__order"
        >
          <button
            type="button"
            :aria-label="`${label}第${index + 1}张前移`"
            :disabled="locked || index === 0"
            title="前移"
            @click="emit('move', index, -1)"
          >
            <AppIcon name="arrow" />
          </button>
          <button
            type="button"
            :aria-label="`${label}第${index + 1}张后移`"
            :disabled="locked || index === items.length - 1"
            title="后移"
            @click="emit('move', index, 1)"
          >
            <AppIcon name="arrow" />
          </button>
        </div>
      </div>
      <ImageUploadButton
        v-if="!full || uploading"
        :input-label="inputLabel ?? label"
        :described-by="compact ? undefined : hintId"
        :multiple="multiple"
        :uploading="uploading"
        :disabled="disabled || full"
        :tile="!compact"
        :droppable="compact"
        @select="pick"
      />
    </div>
    <p
      v-if="uploading"
      class="image-attachments__status"
      role="status"
    >
      正在上传{{ label }}
    </p>
    <p
      v-if="selectionError || error"
      class="image-attachments__error"
      role="alert"
    >
      {{ selectionError || error }}
    </p>
  </fieldset>
</template>

<style scoped>
.image-attachments { --image-tile-width: 106px; --image-tile-ratio: 1; min-width: 0; padding: 0; margin: 0; border: 0; }
.image-attachments--gallery { --image-tile-width: 132px; --image-tile-ratio: 4 / 3; }
.image-attachments__heading { display: flex; width: 100%; padding: 0; justify-content: space-between; align-items: baseline; gap: 6px 12px; color: var(--craft-ink); font: 600 13px/1.5 var(--craft-font); }
.image-attachments__count { color: var(--craft-muted); font-size: 12px; font-variant-numeric: tabular-nums; font-weight: 500; white-space: nowrap; }
.image-attachments__hint { margin: 3px 0 10px; color: var(--craft-muted); font-size: 12px; line-height: 1.5; }
.image-attachments__grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, var(--image-tile-width)), 1fr)); align-items: start; gap: 9px; }
.image-attachments--compact .image-attachments__grid { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
.image-attachments--compact .image-attachments__item { width: 48px; }
.image-attachments--compact .image-attachments__remove { inset: 2px 2px auto auto; width: 24px; height: 24px; }
.image-attachments--gallery .image-attachments__grid > :deep(.image-upload-control:only-child) { grid-column: 1 / -1; }
.image-attachments--gallery .image-attachments__grid > :deep(.image-upload-control:only-child button) { min-height: 116px; aspect-ratio: auto; }
.image-attachments__item { min-width: 0; }
.image-attachments__preview {
  position: relative;
  aspect-ratio: var(--image-tile-ratio);
  display: grid;
  grid-template: minmax(0, 1fr) / minmax(0, 1fr);
  background: #f4f4f5;
  border: 1px solid var(--craft-border);
  border-radius: 10px;
}
.image-attachments__preview :deep(:is(.work-image, .comment-image, .private-image, .private-image > a)) {
  display: block;
  width: 100%;
  height: 100%;
  min-height: 0;
  margin: 0;
  border-radius: inherit;
}
.image-attachments__preview :deep(img) { display: block; width: 100%; height: 100%; border: 0; border-radius: 9px; object-fit: cover; }
.image-attachments__preview :deep(.private-image:has(.field-error)) { display: flex; flex-direction: column; }
.image-attachments__preview :deep(.private-image .image-placeholder) { width: 100%; height: 100%; flex: 1; min-height: 0; border: 0; background: transparent; }
.image-attachments__status, .image-attachments__preview :deep(.private-image figcaption) { position: absolute; width: 1px; height: 1px; clip-path: inset(50%); overflow: hidden; white-space: nowrap; }
.image-attachments__preview :deep(.private-image .field-error) { margin: 0; padding: 4px; font-size: 11px; overflow-wrap: anywhere; }
.image-attachments__cover { position: absolute; inset: 6px auto auto 6px; border-radius: 5px; padding: 2px 6px; background: #18181b; color: #fff; font-size: 11px; line-height: 1.5; pointer-events: none; }
.image-attachments__remove, .image-attachments__order button {
  display: grid;
  place-items: center;
  width: 29px;
  height: 29px;
  padding: 0;
  border: 1px solid var(--craft-border);
  border-radius: 7px;
  color: var(--craft-ink);
  background: var(--craft-surface);
}
.image-attachments__remove { position: absolute; inset: 5px 5px auto auto; }
.image-attachments__remove .app-icon, .image-attachments__order .app-icon { width: 15px; height: 15px; }
.image-attachments__remove:not(:disabled):hover { border-color: #fecaca; color: var(--error); background: #fef2f2; }
.image-attachments__order { display: flex; justify-content: center; gap: 5px; padding-top: 5px; }
.image-attachments__order button:first-child .app-icon { transform: rotate(180deg); }
.image-attachments__order button:not(:disabled):hover { background: var(--craft-bg); }
.image-attachments :is(.image-attachments__remove, .image-attachments__order button):focus-visible { outline-offset: 2px; }
.image-attachments :is(.image-attachments__remove, .image-attachments__order button):disabled { cursor: default; opacity: .5; }
.image-attachments__error { margin-top: 8px; font-size: 12px; color: var(--error); overflow-wrap: anywhere; }

@media (max-width: 600px) {
  .image-attachments--gallery { --image-tile-width: 115px; }
}
</style>
