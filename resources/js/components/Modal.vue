<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="show" class="fixed inset-0 z-50 overflow-y-auto">
        <!-- Backdrop -->
        <div class="fixed inset-0 bg-black/55 backdrop-blur-[2px] transition-opacity" @click="handleBackdropClick"></div>
        
        <!-- Modal Container -->
        <div class="flex min-h-full items-end sm:items-center justify-center p-0 sm:p-4">
          <div class="relative bg-white rounded-t-2xl sm:rounded-2xl shadow-xl shadow-black/15 max-w-md w-full transform transition-[opacity,transform] border border-[#DCE6F2]">
            <!-- Icon -->
            <div class="pt-6 px-6 text-center">
              <div class="mx-auto w-12 h-12 rounded-xl flex items-center justify-center" :class="iconBgClass">
                <component :is="iconComponent" class="h-6 w-6" :stroke-width="1.5" />
              </div>
            </div>

            <!-- Content -->
            <div class="px-6 py-4 text-center">
              <h3 class="text-lg sm:text-xl font-semibold text-[#1D2B4F] mb-2">{{ title }}</h3>
              <p class="text-sm text-[#4B5565] leading-relaxed">{{ message }}</p>
            </div>

            <!-- Actions -->
            <div class="px-6 pb-6 pt-2 flex gap-3" :class="hasCancelAction ? 'flex-row' : 'flex-col'">
              <button
                v-if="hasCancelAction"
                @click="handleCancel"
                class="flex-1 h-10 px-4 rounded-lg border border-[#DCE6F2] bg-white text-sm text-[#1D2B4F] font-medium hover:bg-[#F5F7FA] transition-colors cursor-pointer"
              >
                {{ cancelText }}
              </button>
              <button
                @click="handleConfirm"
                class="flex-1 h-10 inline-flex items-center justify-center gap-2 px-4 rounded-lg text-sm font-medium text-white transition-colors cursor-pointer"
                :class="confirmButtonClass"
              >
                <Trash2 v-if="type === 'danger'" class="h-4 w-4" :stroke-width="1.5" />
                {{ confirmText }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { computed } from 'vue'
import { CircleAlert, CircleCheckBig, CircleHelp, CircleX, Info, Trash2 } from 'lucide-vue-next'

const props = defineProps({
  show: {
    type: Boolean,
    default: false
  },
  type: {
    type: String,
    default: 'alert', // 'alert', 'confirm', 'success', 'error', 'warning', 'danger'
    validator: (value) => ['alert', 'confirm', 'success', 'error', 'warning', 'danger'].includes(value)
  },
  title: {
    type: String,
    default: 'Notification'
  },
  message: {
    type: String,
    default: ''
  },
  confirmText: {
    type: String,
    default: 'OK'
  },
  cancelText: {
    type: String,
    default: 'Cancel'
  },
  closeOnBackdrop: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['confirm', 'cancel', 'close'])

const hasCancelAction = computed(() => ['confirm', 'danger', 'warning'].includes(props.type))

const iconComponent = computed(() => {
  switch (props.type) {
    case 'success': return CircleCheckBig
    case 'error': return CircleX
    case 'warning': return CircleAlert
    case 'confirm': return CircleHelp
    case 'danger': return CircleAlert
    default: return Info
  }
})

const iconBgClass = computed(() => {
  switch (props.type) {
    case 'success': return 'bg-green-100 text-green-600'
    case 'error': return 'bg-red-100 text-red-600'
    case 'warning': return 'bg-yellow-100 text-yellow-600'
    case 'confirm': return 'bg-blue-100 text-blue-600'
    case 'danger': return 'bg-red-100 text-red-600'
    default: return 'bg-gray-100 text-gray-600'
  }
})

const confirmButtonClass = computed(() => {
  switch (props.type) {
    case 'success': return 'bg-[#16a34a] hover:bg-[#15803d]'
    case 'error': return 'bg-[#dc2626] hover:bg-[#b91c1c]'
    case 'warning': return 'bg-[#d97706] hover:bg-[#b45309]'
    case 'confirm': return 'bg-[#123B8F] hover:bg-[#0f3178]'
    case 'danger': return 'bg-[#dc2626] hover:bg-[#b91c1c]'
    default: return 'bg-[#123B8F] hover:bg-[#0f3178]'
  }
})

const handleConfirm = () => {
  emit('confirm')
  emit('close')
}

const handleCancel = () => {
  emit('cancel')
  emit('close')
}

const handleBackdropClick = () => {
  if (props.closeOnBackdrop) {
    emit('close')
  }
}
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .transform,
.modal-leave-active .transform {
  transition: all 0.3s ease;
}

.modal-enter-from .transform,
.modal-leave-to .transform {
  opacity: 0;
  transform: scale(0.95);
}
</style>
