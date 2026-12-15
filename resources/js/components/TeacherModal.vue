<template>
  <Teleport to="body">
    <Transition name="teacher-modal-fade">
      <div
        v-if="isOpen"
        class="teacher-modal-overlay fixed inset-0 z-[130] flex items-end sm:items-center justify-center bg-black/60 p-0 sm:p-4 backdrop-blur-[2px]"
        role="dialog"
        aria-modal="true"
        aria-labelledby="teacher-modal-title"
        @click.self="closeModal"
      >
        <div
          class="teacher-modal-panel w-full sm:max-w-5xl flex flex-col overflow-hidden rounded-t-2xl sm:rounded-2xl border border-white/12 bg-[#141726] shadow-2xl shadow-black/35 max-h-[92dvh] sm:max-h-[min(88dvh,840px)]"
          @click.stop
        >
          <!-- List Header -->
          <div
            v-if="!selectedTeacher"
            class="shrink-0 border-b border-white/10 bg-[#181c2e] px-4 py-4 sm:px-6 sm:py-5"
          >
            <div class="flex items-start justify-between gap-4">
              <div>
                <h3 id="teacher-modal-title" class="text-lg sm:text-xl font-semibold tracking-tight text-[#eef0f5]">
                  Daftar Pengajar
                </h3>
                <p class="mt-1 text-xs sm:text-sm text-[#a3a9b8]">
                  Pilih pengajar untuk melihat profil dan pengalaman mengajar
                </p>
              </div>
              <button
                type="button"
                class="inline-flex h-9 w-9 shrink-0 items-center justify-center rounded-lg border border-white/15 bg-white/5 text-[#eef0f5] transition-colors hover:bg-white/10 focus:outline-none focus:ring-2 focus:ring-[#2F6BFF]/60 cursor-pointer"
                aria-label="Tutup"
                @click="closeModal"
              >
                <XIcon class="h-4 w-4" :stroke-width="1.5" />
              </button>
            </div>
          </div>

          <!-- List Grid -->
          <div
            v-if="!selectedTeacher"
            class="teacher-modal-scroll flex-1 min-h-0 overflow-y-auto overscroll-contain p-4 sm:p-6"
          >
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
              <button
                v-for="teacher in teachers"
                :key="teacher.id"
                type="button"
                class="group flex h-full flex-col rounded-xl border border-[#DCE6F2] bg-white p-2.5 sm:p-3 text-left transition-colors duration-150 hover:border-[#2F6BFF] focus:outline-none focus:ring-2 focus:ring-[#2F6BFF]/40 cursor-pointer"
                @click="selectedTeacher = teacher"
              >
                <div class="aspect-[3/4] w-full overflow-hidden rounded-lg bg-[#eef1f6]">
                  <img
                    :src="teacher.image"
                    :alt="teacher.name"
                    class="h-full w-full object-cover object-top"
                  />
                </div>
                <div class="mt-2.5 sm:mt-3 flex flex-1 flex-col justify-between gap-1">
                  <h4 class="text-xs sm:text-sm font-semibold leading-snug text-[#1D2B4F] line-clamp-2">
                    {{ teacher.name }}
                  </h4>
                  <p class="text-[11px] sm:text-xs font-medium leading-snug text-[#123B8F] line-clamp-2">
                    {{ teacher.role }}
                  </p>
                </div>
              </button>
            </div>
          </div>

          <!-- Detail View -->
          <div v-else class="flex flex-col flex-1 min-h-0">
            <!-- Sticky Top Action Bar -->
            <div class="shrink-0 flex items-center justify-between gap-3 border-b border-white/10 bg-[#181c2e] px-4 py-3 sm:px-6">
              <button
                type="button"
                class="inline-flex h-9 items-center gap-2 rounded-lg border border-white/15 bg-white/5 px-3 text-xs sm:text-sm font-medium text-[#eef0f5] transition-colors hover:bg-white/10 focus:outline-none focus:ring-2 focus:ring-[#2F6BFF]/60 cursor-pointer"
                @click="selectedTeacher = null"
              >
                <ArrowLeft class="h-4 w-4" :stroke-width="1.5" />
                <span>Kembali ke daftar</span>
              </button>
              <button
                type="button"
                class="inline-flex h-9 w-9 shrink-0 items-center justify-center rounded-lg border border-white/15 bg-white/5 text-[#eef0f5] transition-colors hover:bg-white/10 focus:outline-none focus:ring-2 focus:ring-[#2F6BFF]/60 cursor-pointer"
                aria-label="Tutup detail pengajar"
                @click="closeModal"
              >
                <XIcon class="h-4 w-4" :stroke-width="1.5" />
              </button>
            </div>

            <div class="teacher-modal-scroll flex-1 min-h-0 overflow-y-auto overscroll-contain">
              <div class="grid grid-cols-1 md:grid-cols-[280px_1fr] min-h-full">
                <!-- Sidebar Identity -->
                <aside class="bg-[#F5F7FA] p-4 sm:p-6 border-b md:border-b-0 md:border-r border-[#DCE6F2]">
                  <div class="mx-auto max-w-[220px] md:max-w-none overflow-hidden rounded-xl border border-[#DCE6F2] bg-white">
                    <img
                      :src="selectedTeacher.image"
                      :alt="selectedTeacher.name"
                      class="aspect-[3/4] w-full object-cover object-top block"
                    />
                  </div>

                  <div class="mt-4 pb-4 border-b border-[#DCE6F2]">
                    <h4 class="text-lg sm:text-xl font-semibold leading-snug text-[#1D2B4F]">
                      {{ selectedTeacher.name }}
                    </h4>
                    <p class="mt-1 text-xs sm:text-sm font-medium text-[#123B8F]">
                      {{ selectedTeacher.role }}
                    </p>
                  </div>

                  <div class="mt-4 text-xs sm:text-sm text-[#4B5565]">
                    <p class="font-medium text-[#1D2B4F]">Tempat, tanggal lahir</p>
                    <p class="mt-0.5 tabular-nums">{{ selectedTeacher.birthPlaceDate || '-' }}</p>
                  </div>
                </aside>

                <!-- Main CV Content -->
                <section class="bg-[#141726] p-5 sm:p-7 space-y-6 text-[#eef0f5]">
                  <div>
                    <h5 class="text-sm font-semibold text-[#eef0f5] pb-2 border-b border-white/12">
                      Profil
                    </h5>
                    <p class="mt-3 text-sm leading-relaxed text-[#a3a9b8]">
                      {{ selectedTeacher.name }} merupakan pengajar {{ selectedTeacher.role }} di Pratistha Cendekia
                      Prestasi yang berperan dalam pembinaan peserta secara terarah.
                    </p>
                  </div>

                  <div>
                    <h5 class="text-sm font-semibold text-[#eef0f5] pb-2 border-b border-white/12">
                      Pendidikan
                    </h5>
                    <ul class="mt-3 space-y-2 text-sm leading-relaxed text-[#d1d5e0] list-disc pl-4">
                      <li v-for="item in selectedTeacher.education" :key="item">{{ item }}</li>
                    </ul>
                  </div>

                  <div>
                    <h5 class="text-sm font-semibold text-[#eef0f5] pb-2 border-b border-white/12">
                      Pengalaman mengajar
                    </h5>
                    <ul class="mt-3 space-y-2 text-sm leading-relaxed text-[#d1d5e0] list-disc pl-4">
                      <li v-for="item in selectedTeacher.teaching" :key="item">{{ item }}</li>
                    </ul>
                  </div>
                </section>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, watch, onBeforeUnmount } from 'vue'
import { ArrowLeft, X as XIcon } from 'lucide-vue-next'

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false,
  },
  teachers: {
    type: Array,
    default: () => [],
  },
  cvTemplateUrl: {
    type: String,
    required: true,
  },
})

const emit = defineEmits(['close'])
const selectedTeacher = ref(null)

const closeModal = () => {
  selectedTeacher.value = null
  emit('close')
}

const setBodyScrollLock = (locked) => {
  if (typeof document === 'undefined') return
  document.body.style.overflow = locked ? 'hidden' : ''
}

watch(
  () => props.isOpen,
  (isOpen) => {
    setBodyScrollLock(isOpen)
    if (!isOpen) selectedTeacher.value = null
  },
)

onBeforeUnmount(() => {
  setBodyScrollLock(false)
})
</script>

<style scoped>
.teacher-modal-fade-enter-active,
.teacher-modal-fade-leave-active {
  transition: opacity 0.2s cubic-bezier(0.22, 1, 0.36, 1), transform 0.2s cubic-bezier(0.22, 1, 0.36, 1);
}

.teacher-modal-fade-enter-from,
.teacher-modal-fade-leave-to {
  opacity: 0;
  transform: translateY(8px);
}

.teacher-modal-scroll {
  -webkit-overflow-scrolling: touch;
}
</style>
