<template>
  <section id="features" class="py-24 px-4 sm:px-6 lg:px-8">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 bg-[#3FACF5]/[0.1] border border-[#3FACF5]/[0.2] rounded-full px-4 py-1.5 text-sm text-[#3FACF5] mb-6 font-medium">
          Everything You Need
        </div>
        <h2 class="text-4xl sm:text-5xl font-black tracking-tight mb-5">
          One place for every creative tool
        </h2>
        <p class="text-slate-400 text-xl max-w-2xl mx-auto leading-relaxed">
          From AI video generation to professional templates — everything a modern video creator needs, in one clean dashboard.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-5">
        <FeatureCard
          v-for="feature in features"
          :key="feature.title"
          v-bind="feature"
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import FeatureCard from './FeatureCard.vue'

const features = [
  {
    icon: '🎬',
    iconBg: 'bg-[#3FACF5]/15',
    title: 'AI Video Generation',
    description: 'Access Veo 3, Kling AI, Nano Banana, Runway ML and more top video AI models. Generate professional footage in seconds.',
  },
  {
    icon: '🖼️',
    iconBg: 'bg-sky-400/15',
    title: 'AI Image Studio',
    description: 'Create stunning visuals with the latest image generation models. Perfect for thumbnails, B-roll, and marketing assets.',
  },
  {
    icon: '🎵',
    iconBg: 'bg-cyan-400/15',
    title: 'AI Audio & Music',
    description: 'Generate royalty-free voiceovers, background music, and sound effects with ElevenLabs, Suno, and more.',
  },
  {
    icon: '📦',
    iconBg: 'bg-blue-500/15',
    title: '100,000+ Templates',
    description: 'Instantly download LUTs, SFX, text animations, transitions, and overlays built for professional video editors.',
  },
  {
    icon: '🔌',
    iconBg: 'bg-teal-500/15',
    title: 'DaVinci & Premiere Plugins',
    description: 'Native plugins for DaVinci Resolve and Adobe Premiere Pro. Access every tool without leaving your editor.',
  },
  {
    icon: '💳',
    iconBg: 'bg-green-500/15',
    title: 'Pay As You Go',
    description: 'No locked subscriptions. Buy credits when you need them and use them across any tool on the platform.',
  },
]
</script>
