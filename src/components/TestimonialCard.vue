<template>
  <div class="card-hover bg-white/[0.03] border border-white/[0.07] rounded-2xl p-7">
    <div class="flex gap-0.5 mb-5">
      <svg
        v-for="n in 5"
        :key="n"
        width="14" height="14" viewBox="0 0 14 14" fill="#facc15"
      ><path d="M7 1l1.8 3.6L13 5.3l-3 2.9.7 4.1L7 10.4l-3.7 1.9L4 8.2 1 5.3l4.2-.7L7 1z"/></svg>
    </div>
    <p class="text-slate-300 mb-7 leading-relaxed text-sm italic">"{{ quote }}"</p>
    <div class="flex items-center gap-3">
      <div
        class="w-10 h-10 rounded-full flex items-center justify-center text-white font-bold text-sm flex-shrink-0"
        :class="avatarBg"
      >{{ name[0] }}</div>
      <div>
        <p class="text-white text-sm font-semibold">{{ name }}</p>
        <p class="text-slate-500 text-xs">{{ role }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  quote: { type: String, required: true },
  name: { type: String, required: true },
  role: { type: String, required: true },
  avatarBg: { type: String, required: true },
})
</script>
