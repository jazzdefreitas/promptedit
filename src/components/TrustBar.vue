<template>
  <section class="py-12 border-y border-white/[0.06]">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <p class="text-center text-slate-600 text-xs font-semibold tracking-widest uppercase mb-8">
        Powered by the world's best AI models
      </p>
      <div class="flex flex-wrap items-center justify-center gap-6 md:gap-12">
        <span
          v-for="brand in partners"
          :key="brand"
          class="text-slate-500 hover:text-slate-300 transition-colors font-semibold text-sm sm:text-base cursor-default"
        >{{ brand }}</span>
      </div>
    </div>
  </section>
</template>

<script setup>
const partners = ['Google Veo', 'Kling AI', 'Nano Banana', 'Runway ML', 'ElevenLabs', 'Suno AI']
</script>
