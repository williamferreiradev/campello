<template>
  <footer class="bg-[#07080A] border-t border-[#22252D] text-gray-400 py-16 relative overflow-hidden">
    <!-- Subtle glow background -->
    <div class="absolute bottom-0 right-0 w-[300px] h-[300px] bg-[#FF5A1F]/5 rounded-full blur-[100px] pointer-events-none" />
    <div class="absolute top-0 left-0 w-[400px] h-[400px] bg-[#F59E0B]/3 rounded-full blur-[120px] pointer-events-none" />

    <div class="max-w-7xl mx-auto px-6 relative z-10">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
        
        <!-- About Column -->
        <div class="flex flex-col gap-6">
          <a href="#inicio" class="flex items-center gap-3 group" @click.prevent="scrollTo('inicio')">
            <div class="w-10 h-10 bg-gradient-to-tr from-[#FF5A1F] to-[#F59E0B] rounded-xl flex items-center justify-center shadow-[0_4px_15px_rgba(255,90,31,0.3)]">
              <svg class="w-6 h-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 2 12 22Z" />
              </svg>
            </div>
            <div class="flex flex-col leading-none">
              <span class="text-lg font-extrabold text-white tracking-tight" style="font-family: 'Orbitron', sans-serif;">
                CAMPELLO<span class="text-[#FF5A1F]">PNEUS</span>
              </span>
              <span class="text-[9px] text-[#F59E0B] font-bold uppercase tracking-[0.2em] mt-1">Select Centro Automotivo</span>
            </div>
          </a>
          <p class="text-sm leading-relaxed text-gray-500">
            Cuidamos do seu carro com excelência! Alinhamento 3D, balanceamento, suspensão, pneus nacionais e importados e muito mais. Performance e segurança que você confia.
          </p>
          <!-- Social Link -->
          <div class="flex gap-4">
            <a href="https://instagram.com/campello_pneus1" target="_blank" class="w-10 h-10 rounded-xl bg-[#14161A] border border-[#22252D] hover:border-[#FF5A1F] hover:text-[#FF5A1F] flex items-center justify-center transition-all duration-300">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.051.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/>
              </svg>
            </a>
            <a href="https://wa.me/message/IPGIT7ZRZSKQK1" target="_blank" class="w-10 h-10 rounded-xl bg-[#14161A] border border-[#22252D] hover:border-[#F59E0B] hover:text-[#F59E0B] flex items-center justify-center transition-all duration-300">
              <!-- WhatsApp Icon SVG -->
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946C.06 5.348 5.397.01 12.008.01c3.202.001 6.212 1.246 8.477 3.513 2.262 2.268 3.507 5.28 3.505 8.484-.004 6.657-5.34 11.997-11.953 11.997-2.005-.001-3.973-.502-5.725-1.457L0 24zm6.59-4.846c1.6.95 3.188 1.449 4.825 1.451 5.436 0 9.86-4.37 9.864-9.799.002-2.63-1.023-5.101-2.885-6.967C16.57 2.022 14.09 1 11.993 1c-5.43 0-9.852 4.37-9.856 9.799-.001 1.761.47 3.479 1.365 5.011L2.502 21.5l5.965-1.566z"/>
              </svg>
            </a>
          </div>
        </div>

        <!-- Quick Links -->
        <div class="flex flex-col gap-6 lg:pl-8">
          <h3 class="text-white font-bold uppercase tracking-wider text-sm" style="font-family: 'Orbitron', sans-serif;">Navegação</h3>
          <ul class="flex flex-col gap-3 text-sm">
            <li><a href="#inicio" class="hover:text-white transition-colors" @click.prevent="scrollTo('inicio')">Início</a></li>
            <li><a href="#sobre" class="hover:text-white transition-colors" @click.prevent="scrollTo('sobre')">Sobre Nós</a></li>
            <li><a href="#servicos" class="hover:text-white transition-colors" @click.prevent="scrollTo('servicos')">Serviços</a></li>
            <li><a href="#portfolio" class="hover:text-white transition-colors" @click.prevent="scrollTo('portfolio')">Portfólio</a></li>
            <li><a href="#depoimentos" class="hover:text-white transition-colors" @click.prevent="scrollTo('depoimentos')">Depoimentos</a></li>
            <li><a href="#contato" class="hover:text-white transition-colors" @click.prevent="scrollTo('contato')">Contato</a></li>
          </ul>
        </div>

        <!-- Contact Info -->
        <div class="flex flex-col gap-6">
          <h3 class="text-white font-bold uppercase tracking-wider text-sm" style="font-family: 'Orbitron', sans-serif;">Fale Conosco</h3>
          <ul class="flex flex-col gap-4 text-sm">
            <li class="flex items-start gap-3">
              <svg class="w-5 h-5 text-[#FF5A1F] shrink-0 mt-0.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span>Av. dos Pinheirais, 1043<br/>Ao lado da antiga Maré Mansa<br/>Parnamirim - RN</span>
            </li>
            <li class="flex items-center gap-3">
              <svg class="w-5 h-5 text-[#FF5A1F]" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.94.725l.548 2.2a1 1 0 01-.321.988l-1.305.98a10.582 10.582 0 004.872 4.872l.98-1.305a1 1 0 01.988-.321l2.2.548a1 1 0 01.725.94V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
              <a href="tel:8422261283" class="hover:text-white transition-colors">(84) 2226-1283</a>
            </li>
          </ul>
        </div>

        <!-- Business Hours -->
        <div class="flex flex-col gap-6">
          <h3 class="text-white font-bold uppercase tracking-wider text-sm" style="font-family: 'Orbitron', sans-serif;">Funcionamento</h3>
          <ul class="flex flex-col gap-3 text-sm">
            <li class="flex justify-between border-b border-[#22252D] pb-2">
              <span class="text-gray-500">Segunda - Sexta:</span>
              <span class="text-white font-semibold">08:00 - 18:00</span>
            </li>
            <li class="flex justify-between border-b border-[#22252D] pb-2">
              <span class="text-gray-500">Sábado:</span>
              <span class="text-white font-semibold">08:00 - 13:00</span>
            </li>
            <li class="flex justify-between">
              <span class="text-gray-500">Domingo:</span>
              <span class="text-red-500 font-semibold">Fechado</span>
            </li>
          </ul>
        </div>

      </div>

      <!-- Divider -->
      <div class="border-t border-[#22252D] pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-gray-600 font-semibold">
        <p>© 2026 Campello Pneus. Todos os direitos reservados.</p>
        <p>Desenvolvido por <a href="https://github.com/williamferreiradev" target="_blank" class="hover:text-white transition-colors">William Ferreira</a></p>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
function scrollTo(id: string) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
</script>
