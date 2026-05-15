<template>
  <img
    :src="logo"
    :class="size === 'sm' ? 'h-7' : 'h-8'"
    class="w-auto"
    alt="PromptEdit"
  />
</template>

<script setup>
import logo from '../assets/logo.png'

defineProps({
  size: { type: String, default: 'md' },
})
</script>
