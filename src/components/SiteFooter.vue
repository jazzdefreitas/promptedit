<template>
  <footer class="border-t border-white/[0.06] py-12 px-4 sm:px-6 lg:px-8">
    <div class="max-w-7xl mx-auto">
      <div class="flex flex-col md:flex-row items-center justify-between gap-6">
        <LogoMark size="sm" />

        <div class="flex flex-wrap items-center justify-center gap-6 text-slate-500 text-sm">
          <a href="#" class="hover:text-white transition-colors">Terms</a>
          <a href="#" class="hover:text-white transition-colors">Privacy</a>
          <a href="mailto:support@contentcreator.com" class="hover:text-white transition-colors">Support</a>
          <a
            href="https://contentcreator.com"
            target="_blank"
            rel="noopener"
            class="hover:text-white transition-colors"
          >ContentCreator.com</a>
        </div>

        <p class="text-slate-700 text-sm">© {{ year }} PromptEdit</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import LogoMark from './LogoMark.vue'

const year = new Date().getFullYear()
</script>
