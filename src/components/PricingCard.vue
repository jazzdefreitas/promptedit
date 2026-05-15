<template>
  <div
    class="relative rounded-2xl p-8"
    :class="featured
      ? 'bg-[#3FACF5]/[0.07] border border-[#3FACF5]/30'
      : 'bg-white/[0.03] border border-white/[0.1]'"
  >
    <div v-if="featured" class="absolute -top-3.5 left-1/2 -translate-x-1/2">
      <span class="bg-[#3FACF5] text-white text-xs font-bold px-4 py-1.5 rounded-full shadow-lg shadow-[#3FACF5]/30">
        MOST POPULAR
      </span>
    </div>

    <p class="text-sm font-medium mb-3" :class="featured ? 'text-[#3FACF5]' : 'text-slate-400'">
      {{ label }}
    </p>

    <div class="flex items-baseline gap-1 mb-1">
      <span class="text-5xl font-black">${{ price }}</span>
      <span class="text-slate-400 text-sm ml-1">{{ period }}</span>
    </div>

    <p class="text-green-400 text-sm mb-7 font-medium">{{ savings }}</p>

    <ul class="space-y-3.5 mb-8">
      <li
        v-for="item in features"
        :key="item"
        class="flex items-center gap-3 text-slate-300 text-sm"
      >
        <span
          class="w-5 h-5 rounded-full flex items-center justify-center flex-shrink-0 bg-[#3FACF5]/20"
        >
          <svg width="10" height="8" viewBox="0 0 10 8" fill="none">
            <path
              d="M1 4l3 3 5-6"
              stroke="#3FACF5"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </span>
        {{ item }}
      </li>
    </ul>

    <a
      href="#"
      class="block w-full text-center px-6 py-3.5 rounded-xl font-semibold transition-all text-sm"
      :class="featured
        ? 'bg-[#3FACF5] hover:bg-[#60bcf7] text-white hover:shadow-xl hover:shadow-[#3FACF5]/30'
        : 'bg-white/[0.07] hover:bg-white/[0.12] border border-white/[0.1] text-white'"
    >{{ cta }}</a>
  </div>
</template>

<script setup>
defineProps({
  label: { type: String, required: true },
  price: { type: [String, Number], required: true },
  period: { type: String, required: true },
  savings: { type: String, required: true },
  features: { type: Array, required: true },
  cta: { type: String, required: true },
  featured: { type: Boolean, default: false },
})
</script>
