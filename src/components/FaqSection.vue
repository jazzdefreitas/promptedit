<template>
  <section id="faq" class="py-24 px-4 sm:px-6 lg:px-8">
    <div class="max-w-2xl mx-auto">
      <div class="text-center mb-16">
        <h2 class="text-4xl font-black tracking-tight mb-4">Frequently asked questions</h2>
        <p class="text-slate-400">Everything you need to know before getting started.</p>
      </div>

      <div class="space-y-2">
        <FaqItem
          v-for="faq in faqs"
          :key="faq.question"
          :question="faq.question"
          :answer="faq.answer"
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import FaqItem from './FaqItem.vue'

const faqs = [
  {
    question: 'What AI tools are included?',
    answer: 'PromptEdit gives you access to 20+ top AI models including Google Veo 3, Kling AI, Nano Banana, Runway ML, ElevenLabs, Suno AI, and more. New models are added every month.',
  },
  {
    question: 'How do credits work?',
    answer: "Credits are a universal currency across all tools on the platform. Different operations cost different amounts based on the complexity of the generation. You'll always see the credit cost before confirming anything.",
  },
  {
    question: 'Do credits expire?',
    answer: "No. Credits you purchase as a one-time pack never expire. Monthly subscribers get credits refreshed each billing cycle, with the +20% bonus applied to every credit purchase.",
  },
  {
    question: 'Which editing software does this work with?',
    answer: 'We have native plugins for DaVinci Resolve and Adobe Premiere Pro. All templates are compatible with Final Cut Pro, After Effects, and every major NLE on the market.',
  },
  {
    question: 'Is there a money-back guarantee?',
    answer: "Yes. We offer a 30-day money-back guarantee on all purchases. If you're not completely satisfied for any reason, contact support@contentcreator.com and we'll refund you in full.",
  },
  {
    question: 'Can I use PromptEdit for commercial projects?',
    answer: 'Absolutely. Everything generated through PromptEdit — AI videos, images, audio, and templates — comes with a full commercial license. Use it for client work, ads, social media, or anything else.',
  },
]
</script>
