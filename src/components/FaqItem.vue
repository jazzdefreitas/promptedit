<template>
  <div
    class="border border-white/[0.08] rounded-xl overflow-hidden transition-colors"
    :class="{ 'border-white/20 bg-white/[0.03]': open }"
  >
    <button
      @click="open = !open"
      class="w-full flex items-center justify-between px-6 py-5 text-left hover:bg-white/[0.03] transition-colors"
    >
      <span class="font-semibold text-white text-sm pr-4">{{ question }}</span>
      <span
        class="text-slate-400 text-lg flex-shrink-0 transition-transform duration-200 leading-none"
        :style="{ transform: open ? 'rotate(45deg)' : 'rotate(0deg)' }"
      >+</span>
    </button>
    <div
      v-show="open"
      class="px-6 pb-6 text-slate-400 text-sm leading-relaxed border-t border-white/[0.06] pt-4"
    >{{ answer }}</div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  question: { type: String, required: true },
  answer: { type: String, required: true },
})

const open = ref(false)
</script>
