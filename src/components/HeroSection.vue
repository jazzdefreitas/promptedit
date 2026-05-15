<template>
  <section class="relative pt-36 pb-24 px-4 sm:px-6 lg:px-8 overflow-hidden">
    <div class="absolute inset-0 pointer-events-none" aria-hidden="true">
      <div class="absolute top-0 left-1/2 -translate-x-1/2 w-[900px] h-[560px] bg-[#3FACF5]/[0.1] blur-[130px] rounded-full"></div>
      <div class="absolute top-48 right-1/4 w-[350px] h-[350px] bg-[#3FACF5]/[0.06] blur-[100px] rounded-full"></div>
    </div>

    <div class="relative max-w-7xl mx-auto text-center">
      <div class="inline-flex items-center gap-2 bg-white/[0.06] border border-white/[0.1] rounded-full px-4 py-1.5 text-sm text-slate-300 mb-8">
        <span class="w-2 h-2 bg-green-400 rounded-full animate-pulse-slow"></span>
        AI Marketplace for Video Creators
      </div>

      <h1 class="text-5xl sm:text-6xl lg:text-[72px] font-black leading-[1.05] tracking-tight mb-6 max-w-4xl mx-auto">
        Every AI Tool You Need.<br/>
        <span class="gradient-text">One Simple Platform.</span>
      </h1>

      <p class="text-xl text-slate-400 max-w-2xl mx-auto mb-10 leading-relaxed">
        Stop juggling subscriptions. Access Veo&nbsp;3, Kling&nbsp;AI, and 20+ AI models&nbsp;—
        plus 100,000+ professional templates&nbsp;— with one pay-as-you-go account.
      </p>

      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-20">
        <a
          href="#pricing"
          class="w-full sm:w-auto bg-[#3FACF5] hover:bg-[#60bcf7] text-white px-8 py-4 rounded-xl text-base font-semibold transition-all hover:scale-[1.02] shadow-xl shadow-[#3FACF5]/25"
        >Start Creating Free →</a>
        <a
          href="#features"
          class="w-full sm:w-auto bg-white/[0.06] hover:bg-white/[0.1] border border-white/[0.1] text-white px-8 py-4 rounded-xl text-base font-semibold transition-all"
        >See What's Inside</a>
      </div>

      <!-- Dashboard mockup -->
      <div class="relative max-w-5xl mx-auto">
        <div class="absolute -inset-px rounded-2xl bg-gradient-to-b from-white/10 to-transparent pointer-events-none"></div>
        <div class="bg-white/[0.03] border border-white/[0.08] rounded-2xl p-5 sm:p-8 backdrop-blur">
          <div class="flex items-center gap-2 mb-5">
            <div class="w-3 h-3 rounded-full bg-red-500/50"></div>
            <div class="w-3 h-3 rounded-full bg-yellow-500/50"></div>
            <div class="w-3 h-3 rounded-full bg-green-500/50"></div>
            <div class="ml-4 flex-1 max-w-xs bg-white/[0.05] border border-white/[0.08] rounded-md px-3 py-1.5 text-xs text-slate-500">
              promptedit.com/studio
            </div>
          </div>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
            <div
              v-for="tool in aiTools"
              :key="tool.name"
              class="group bg-white/[0.04] border border-white/[0.08] rounded-xl p-4 text-left cursor-pointer transition-all duration-200 hover:bg-white/[0.08] hover:border-[#3FACF5]/30 hover:shadow-lg hover:shadow-[#3FACF5]/10"
            >
              <div class="text-xl mb-2">{{ tool.emoji }}</div>
              <div class="text-sm font-semibold text-white leading-tight">{{ tool.name }}</div>
              <div class="text-xs text-slate-500 mt-1">{{ tool.credits }}&thinsp;credits</div>
              <div
                class="mt-3 inline-block text-[10px] font-medium px-2 py-0.5 rounded-full"
                :class="tool.badgeClass"
              >{{ tool.badge }}</div>
            </div>
          </div>
        </div>
        <div class="absolute bottom-0 left-0 right-0 h-28 bg-gradient-to-t from-[#08080f] to-transparent rounded-b-2xl pointer-events-none"></div>
      </div>
    </div>
  </section>
</template>

<script setup>
const aiTools = [
  { name: 'Veo 3',          emoji: '🎬', credits: '2–8',  badge: 'Video',    badgeClass: 'bg-violet-500/20 text-violet-400' },
  { name: 'Kling AI',       emoji: '🎥', credits: '3–12', badge: 'Video',    badgeClass: 'bg-violet-500/20 text-violet-400' },
  { name: 'Nano Banana',    emoji: '⚡', credits: '1–4',  badge: 'Video',    badgeClass: 'bg-violet-500/20 text-violet-400' },
  { name: 'Runway ML',      emoji: '🚀', credits: '2–6',  badge: 'Video',    badgeClass: 'bg-violet-500/20 text-violet-400' },
  { name: 'Midjourney',     emoji: '🖼️', credits: '1–3',  badge: 'Image',    badgeClass: 'bg-fuchsia-500/20 text-fuchsia-400' },
  { name: 'ElevenLabs',     emoji: '🎤', credits: '1–2',  badge: 'Audio',    badgeClass: 'bg-pink-500/20 text-pink-400' },
  { name: 'Suno AI',        emoji: '🎵', credits: '1–3',  badge: 'Music',    badgeClass: 'bg-pink-500/20 text-pink-400' },
  { name: '100K+ Templates',emoji: '📦', credits: 'Free', badge: 'Included', badgeClass: 'bg-green-500/20 text-green-400' },
]
</script>
