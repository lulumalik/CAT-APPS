<template>
  <Teleport to="body">
    <div
      v-if="imageUrl"
      class="fixed inset-0 z-[99999] flex items-center justify-center p-4 sm:p-6 bg-black/85 backdrop-blur-sm transition-[opacity] duration-200 animate-fadeIn"
      @click="close"
    >
      <button
        type="button"
        class="fixed top-4 right-4 z-10 inline-flex h-10 w-10 items-center justify-center rounded-lg border border-white/15 bg-black/60 text-white hover:bg-black/80 transition-colors focus:outline-none focus:ring-2 focus:ring-white/40 cursor-pointer"
        title="Tutup (Esc)"
        aria-label="Tutup gambar"
        @click="close"
      >
        <X class="w-5 h-5" :stroke-width="1.5" />
      </button>

      <div class="relative max-w-5xl max-h-[88dvh] flex flex-col items-center justify-center" @click.stop>
        <img
          :src="imageUrl"
          :alt="alt || 'Soal Gambar'"
          class="max-h-[84dvh] max-w-[92vw] w-auto h-auto object-contain rounded-xl shadow-2xl border border-white/12"
        />
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { onMounted, onUnmounted } from 'vue'
import { X } from 'lucide-vue-next'

const props = defineProps({
  imageUrl: { type: String, default: '' },
  alt: { type: String, default: '' },
})

const emit = defineEmits(['close'])

const close = () => {
  emit('close')
}

const handleKeyDown = (e) => {
  if (e.key === 'Escape') {
    close()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})
</script>

<style scoped>
@keyframes fadeIn {
  from { opacity: 0; transform: scale(0.97); }
  to { opacity: 1; transform: scale(1); }
}
.animate-fadeIn {
  animation: fadeIn 0.2s ease-out forwards;
}
</style>
