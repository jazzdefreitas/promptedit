<template>
  <div class="card-hover group bg-white/[0.03] border border-white/[0.07] rounded-2xl p-7">
    <div
      class="w-12 h-12 rounded-xl flex items-center justify-center text-2xl mb-5"
      :class="iconBg"
    >{{ icon }}</div>
    <h3 class="text-lg font-bold text-white mb-2">{{ title }}</h3>
    <p class="text-slate-400 text-sm leading-relaxed">{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  icon: { type: String, required: true },
  iconBg: { type: String, required: true },
  title: { type: String, required: true },
  description: { type: String, required: true },
})
</script>
