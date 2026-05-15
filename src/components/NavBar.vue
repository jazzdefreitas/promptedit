<template>
  <nav class="fixed top-0 left-0 right-0 z-50 border-b border-white/[0.06] bg-[#08080f]/80 backdrop-blur-xl">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <LogoMark />

        <div class="hidden md:flex items-center gap-8">
          <a
            v-for="link in links"
            :key="link.label"
            :href="link.href"
            class="text-slate-400 hover:text-white transition-colors text-sm font-medium"
          >{{ link.label }}</a>
        </div>

        <div class="flex items-center gap-3">
          <a href="#" class="hidden sm:block text-slate-400 hover:text-white transition-colors text-sm font-medium">
            Log in
          </a>
          <a
            href="#pricing"
            class="bg-[#3FACF5] hover:bg-[#60bcf7] text-white px-4 py-2 rounded-lg text-sm font-semibold transition-all hover:shadow-lg hover:shadow-[#3FACF5]/30"
          >Get Started</a>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
import LogoMark from './LogoMark.vue'

const links = [
  { label: 'Features', href: '#features' },
  { label: 'Pricing', href: '#pricing' },
  { label: 'Reviews', href: '#testimonials' },
  { label: 'FAQ', href: '#faq' },
]
</script>
