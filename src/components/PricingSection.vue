<template>
  <section id="pricing" class="py-24 px-4 sm:px-6 lg:px-8 relative overflow-hidden">
    <div class="absolute inset-0 pointer-events-none" aria-hidden="true">
      <div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-[700px] h-[400px] bg-[#3FACF5]/[0.07] blur-[110px] rounded-full"></div>
    </div>

    <div class="relative max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 bg-[#3FACF5]/[0.1] border border-[#3FACF5]/[0.2] rounded-full px-4 py-1.5 text-sm text-[#3FACF5] mb-6 font-medium">
          Simple Pricing
        </div>
        <h2 class="text-4xl sm:text-5xl font-black tracking-tight mb-5">
          Pay only for what you use
        </h2>
        <p class="text-slate-400 text-xl">No locked subscriptions. Credits never expire.</p>
      </div>

      <div class="grid md:grid-cols-2 gap-6 max-w-3xl mx-auto">
        <PricingCard v-bind="starter" />
        <PricingCard v-bind="pro" :featured="true" />
      </div>

      <p class="text-center text-slate-600 text-sm mt-8">
        30-day money-back guarantee &nbsp;·&nbsp; No credit card required to browse
      </p>
    </div>
  </section>
</template>

<script setup>
import PricingCard from './PricingCard.vue'

const starter = {
  label: 'Starter Pack',
  price: 98,
  period: 'one-time',
  savings: 'Get $110 in credits — save 10%',
  cta: 'Get Starter Pack',
  features: [
    '$110 in platform credits',
    'Access to all 20+ AI models',
    'Full template library included',
    'Plugin downloads included',
    'Credits never expire',
  ],
}

const pro = {
  label: 'Pro Monthly',
  price: 49,
  period: '/month',
  savings: '+20% bonus credits on every purchase',
  cta: 'Start Pro Monthly',
  features: [
    'Everything in Starter',
    '+20% bonus on every credit purchase',
    'Priority generation queue',
    'Faster processing speeds',
    'Early access to new AI models',
  ],
}
</script>
