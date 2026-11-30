<script setup lang="ts">
import { ref } from 'vue'
import { uploadApplicationImage } from '@/api/creator'
import ImageAttachments from './ImageAttachments.vue'
import PrivateApplicationImage from '@/components/PrivateApplicationImage.vue'

const props = defineProps<{ label: string; disabled?: boolean; error?: string }>()
const images = defineModel<string[]>({ required: true })
const emit = defineEmits<{ busy: [value: boolean] }>()
const uploading = ref(false)
const uploadError = ref('')

/** 上传成功才绑定文件编号；单张失败不丢弃已有图片和其他输入。 */
async function choose(files: File[]) {
  if (props.disabled || uploading.value) return
  uploadError.value = ''
  uploading.value = true
  emit('busy', true)
  try {
    for (const file of files) {
      if (!['image/jpeg', 'image/png', 'image/webp'].includes(file.type)) {
        uploadError.value = '请选择 JPEG、PNG 或 WebP 图片'
        break
      }
      if (file.size > 5 * 1024 * 1024) {
        uploadError.value = '单张图片最多 5 MiB'
        break
      }
      const result = await uploadApplicationImage(file)
      images.value = [...images.value, result.id]
    }
  } catch (failure) {
    uploadError.value = failure instanceof Error ? failure.message : '图片上传失败，请重试'
  } finally {
    uploading.value = false
    emit('busy', false)
  }
}
</script>

<template>
  <ImageAttachments
    :label="label"
    :input-label="`上传${label}`"
    :items="images"
    :error="uploadError || error"
    :disabled="disabled"
    :uploading="uploading"
    hint="至少 1 张"
    multiple
    @select="choose"
    @remove="index => images = images.filter((_, i) => i !== index)"
  >
    <template #image="{ item, label: imageLabel }">
      <PrivateApplicationImage
        :image-id="item"
        :label="imageLabel"
      />
    </template>
  </ImageAttachments>
</template>
