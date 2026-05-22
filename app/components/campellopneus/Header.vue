<template>
  <header :class="['fixed top-0 left-0 right-0 z-50 transition-all duration-500', scrolled ? 'bg-[#0A0B0D]/90 backdrop-blur-xl border-b border-[#22252D] shadow-lg py-4' : 'bg-transparent py-6']">
    <div class="max-w-7xl mx-auto px-6 flex items-center justify-between">

      <!-- Logo -->
      <a href="#inicio" class="flex items-center gap-3 group" @click.prevent="scrollTo('inicio')">
        <div class="relative w-10 h-10 bg-gradient-to-tr from-[#FF5A1F] to-[#F59E0B] rounded-xl flex items-center justify-center shadow-[0_4px_15px_rgba(255,90,31,0.3)] group-hover:shadow-[0_6px_20px_rgba(255,90,31,0.5)] transition-all duration-300">
          <!-- Tire Icon -->
          <svg class="w-6 h-6 text-white animate-spin-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 2 12 22Z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6V12L16 14" />
            <circle cx="12" cy="12" r="3" fill="currentColor" />
          </svg>
        </div>
        <div class="flex flex-col leading-none">
          <span class="text-xl font-extrabold text-white tracking-tight" style="font-family: 'Orbitron', sans-serif;">
            CAMPELLO<span class="text-[#FF5A1F]">PNEUS</span>
          </span>
          <span class="text-[9px] text-[#F59E0B] font-bold uppercase tracking-[0.2em] mt-1">Centro Automotivo Select</span>
        </div>
      </a>

      <!-- Nav desktop -->
      <nav class="hidden lg:flex items-center gap-1 bg-[#14161A]/80 backdrop-blur-md px-2 py-1.5 rounded-full border border-[#22252D] shadow-inner">
        <a v-for="item in navItems" :key="item.id" :href="`#${item.id}`"
          :class="['relative px-5 py-2 text-[13px] font-semibold rounded-full transition-all duration-300',
            activeSection === item.id
              ? 'text-white bg-gradient-to-r from-[#FF5A1F] to-[#F59E0B] shadow-md shadow-[#FF5A1F]/20'
              : 'text-gray-400 hover:text-white hover:bg-white/5']"
          @click.prevent="scrollTo(item.id)">
          {{ item.label }}
        </a>
      </nav>

      <!-- CTA -->
      <div class="hidden lg:flex items-center gap-4">
        <a href="https://wa.me/message/IPGIT7ZRZSKQK1" target="_blank"
          class="relative inline-flex items-center gap-2 bg-gradient-to-r from-[#FF5A1F] to-[#F59E0B] hover:from-[#FF4500] hover:to-[#D4AF37] text-white font-bold px-6 py-2.5 rounded-full transition-all duration-300 text-sm overflow-hidden shadow-[0_4px_15px_rgba(255,90,31,0.3)] hover:shadow-[0_6px_20px_rgba(255,90,31,0.5)] hover:-translate-y-0.5">
          <span>Agendar Agora</span>
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
          </svg>
        </a>
      </div>

      <!-- Hambúrguer -->
      <button class="lg:hidden flex flex-col gap-1.5 p-2 rounded-lg hover:bg-white/5 transition-colors" @click="mobileOpen = !mobileOpen">
        <span :class="['block w-6 h-[2px] bg-white transition-all duration-300', mobileOpen ? 'rotate-45 translate-y-2' : '']" />
        <span :class="['block w-6 h-[2px] bg-white transition-all duration-300', mobileOpen ? 'opacity-0' : '']" />
        <span :class="['block w-6 h-[2px] bg-white transition-all duration-300', mobileOpen ? '-rotate-45 -translate-y-2' : '']" />
      </button>
    </div>

    <!-- Mobile Nav -->
    <Transition enter-active-class="transition-all duration-300 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition-all duration-200" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
      <div v-if="mobileOpen" class="lg:hidden bg-[#0A0B0D]/95 backdrop-blur-2xl border-t border-[#22252D] px-6 pb-8 pt-6 shadow-2xl absolute w-full left-0">
        <nav class="flex flex-col gap-2 mb-8">
          <a v-for="item in navItems" :key="item.id"
            :class="['px-5 py-4 text-sm font-semibold rounded-xl transition-all duration-200 border border-transparent',
              activeSection === item.id ? 'text-white bg-gradient-to-r from-[#FF5A1F] to-[#F59E0B]' : 'text-gray-400 hover:bg-white/5 hover:text-white']"
            @click.prevent="scrollTo(item.id); mobileOpen = false">{{ item.label }}</a>
        </nav>
        <a href="https://wa.me/message/IPGIT7ZRZSKQK1" target="_blank"
          class="flex items-center justify-center gap-2 bg-gradient-to-r from-[#FF5A1F] to-[#F59E0B] text-white font-bold py-4 rounded-xl shadow-[0_4px_15px_rgba(255,90,31,0.3)]">
          <span>Agendar no WhatsApp</span>
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
          </svg>
        </a>
      </div>
    </Transition>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const navItems = [
  { id: 'inicio',     label: 'Início' },
  { id: 'sobre',      label: 'Sobre Nós' },
  { id: 'servicos',   label: 'Serviços' },
  { id: 'portfolio',  label: 'Portfólio' },
  { id: 'depoimentos', label: 'Depoimentos' },
  { id: 'contato',    label: 'Contato' },
]

const scrolled = ref(false)
const mobileOpen = ref(false)
const activeSection = ref('inicio')

function onScroll() {
  scrolled.value = window.scrollY > 20
  for (const item of [...navItems].reverse()) {
    const el = document.getElementById(item.id)
    if (el && window.scrollY >= el.offsetTop - 120) { 
      activeSection.value = item.id
      break 
    }
  }
}

function scrollTo(id: string) { 
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' }) 
}

onMounted(() => window.addEventListener('scroll', onScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.animate-spin-slow {
  animation: spin 8s linear infinite;
}
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
</style>
