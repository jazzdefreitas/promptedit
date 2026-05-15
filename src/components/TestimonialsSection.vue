<template>
  <section id="testimonials" class="py-24 px-4 sm:px-6 lg:px-8 bg-white/[0.015]">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <h2 class="text-4xl sm:text-5xl font-black tracking-tight mb-5">
          100,000+ creators can't be wrong
        </h2>
        <p class="text-slate-400 text-xl">Here's what they're saying about PromptEdit.</p>
      </div>

      <div class="grid md:grid-cols-3 gap-5">
        <TestimonialCard
          v-for="t in testimonials"
          :key="t.name"
          v-bind="t"
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import TestimonialCard from './TestimonialCard.vue'

const testimonials = [
  {
    quote: 'I used to spend $200+/month on separate Midjourney, ElevenLabs, and Runway subscriptions. PromptEdit cut that in half and everything is in one place now.',
    name: 'Marcus T.',
    role: 'YouTube Creator · 2.4M subscribers',
    avatarBg: 'bg-violet-600',
  },
  {
    quote: 'The template library alone is worth it. I downloaded 50 LUTs and text animations in my first session. The AI video tools are incredible on top of that.',
    name: 'Sarah K.',
    role: 'Freelance Video Editor',
    avatarBg: 'bg-fuchsia-600',
  },
  {
    quote: 'Being able to generate AI footage directly inside Premiere with the plugin is a game changer. My clients think I have a full production team.',
    name: 'James R.',
    role: 'Social Media Agency Owner',
    avatarBg: 'bg-blue-600',
  },
]
</script>
