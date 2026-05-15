<template>
  <section class="py-20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
        <div v-for="stat in stats" :key="stat.label">
          <div class="text-4xl sm:text-5xl font-black text-white mb-1 tracking-tight">{{ stat.value }}</div>
          <div class="text-slate-500 text-sm">{{ stat.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: '100K+', label: 'Active creators' },
  { value: '20+', label: 'AI models' },
  { value: '100K+', label: 'Templates & assets' },
  { value: '4.9★', label: 'Average rating' },
]
</script>
