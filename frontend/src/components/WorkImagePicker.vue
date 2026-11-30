<script setup lang="ts">
import { ref } from 'vue'
import ImageAttachments from './ImageAttachments.vue'
import WorkImage from './WorkImage.vue'
import { uploadWorkImage } from '@/api/work'

const props = defineProps<{ label: string; max: number; disabled?: boolean; cover?: boolean }>()
const ids = defineModel<string[]>({ required: true })
const emit = defineEmits<{ uploading: [busy: boolean] }>()
const loading = ref(false)
const error = ref('')
/** 串行真实上传；部分失败保留已成功图片，不清空原有顺序。 */
async function upload(files: File[]) {
  if (props.disabled || loading.value) return
  error.value = ''
  loading.value = true
  emit('uploading', true)
  try {
    for (const file of files) {
      if (ids.value.length >= props.max) throw new Error(`最多选择 ${props.max} 张图片`)
      if (!['image/jpeg', 'image/png', 'image/webp'].includes(file.type)) throw new Error('请选择 JPEG、PNG 或 WebP 图片')
      if (file.size > 5 * 1024 * 1024) throw new Error('单张图片不可超过 5 MiB')
      const image = await uploadWorkImage(file)
      ids.value = [...ids.value, image.id]
    }
  } catch (failure) { error.value = failure instanceof Error ? failure.message : '上传失败，请重试' }
  finally { loading.value = false; emit('uploading', false) }
}
function move(index: number, offset: number) {
  const next = [...ids.value]
  const target = index + offset
  if (target < 0 || target >= next.length) return
  ;[next[index], next[target]] = [next[target]!, next[index]!]
  ids.value = next
}
</script>
<template>
  <ImageAttachments
    :label="label"
    :items="ids"
    :max="max"
    :hint="cover ? '首张为封面，可调整顺序' : '可选的尺寸补充说明'"
    :cover="cover"
    :disabled="disabled"
    :uploading="loading"
    :error="error"
    multiple
    gallery
    @select="upload"
    @move="move"
    @remove="index => ids = ids.filter((_, i) => i !== index)"
  >
    <template #image="{ item, label: imageLabel }">
      <WorkImage
        :image-id="item"
        :label="imageLabel"
      />
    </template>
  </ImageAttachments>
</template>
