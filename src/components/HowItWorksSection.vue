<template>
  <section id="how-it-works" class="py-24 px-4 sm:px-6 lg:px-8 bg-white/[0.015]">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <h2 class="text-4xl sm:text-5xl font-black tracking-tight mb-5">
          Up and running in minutes
        </h2>
        <p class="text-slate-400 text-xl">No setup. No confusion. Just create.</p>
      </div>

      <div class="grid md:grid-cols-3 gap-8 relative">
        <div
          class="hidden md:block absolute top-8 left-[calc(16.666%+1rem)] right-[calc(16.666%+1rem)] h-px bg-gradient-to-r from-transparent via-white/10 to-transparent"
          aria-hidden="true"
        ></div>
        <div
          v-for="(step, index) in steps"
          :key="step.title"
          class="text-center relative"
        >
          <div class="w-16 h-16 rounded-2xl bg-[#3FACF5]/10 border border-[#3FACF5]/20 flex items-center justify-center mx-auto mb-6">
            <span class="text-[#3FACF5] font-black text-xl">{{ index + 1 }}</span>
          </div>
          <h3 class="text-xl font-bold text-white mb-3">{{ step.title }}</h3>
          <p class="text-slate-400 leading-relaxed text-sm max-w-xs mx-auto">{{ step.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const steps = [
  {
    title: 'Browse the AI Studio',
    description: 'Explore 20+ AI models across video, image, audio, and more — all organized in one clean, fast dashboard.',
  },
  {
    title: 'Generate with Credits',
    description: 'Use credits across any tool. Pay only for what you actually create. No wasted monthly fees.',
  },
  {
    title: 'Export & Publish',
    description: 'Download your content instantly. Ready to use in DaVinci Resolve, Premiere Pro, Final Cut, or anywhere else.',
  },
]
</script>
