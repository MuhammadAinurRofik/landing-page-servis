<template>
  <nav class="sticky top-0 w-full bg-transparent backdrop-blur-sm border-b border-white/10 z-50 transition-all duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        
        <!-- BAGIAN KIRI: LOGO & NAMA BENGKEL -->
        <a @click="scrollToSection('beranda')" class="flex-shrink-0 flex items-center gap-3 cursor-pointer group">
          <svg class="w-8 h-8 text-orange-500 group-hover:rotate-90 transition-transform duration-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
          </svg>
          <span class="text-2xl font-black text-white tracking-widest">
            SAM<span class="text-orange-500">SERVICE</span>
          </span>
        </a>

        <!-- BAGIAN TENGAH: MENU LINK (Desktop) -->
        <div class="hidden md:flex space-x-10 items-center font-medium">
          
          <!-- Beranda -->
          <a 
            @click="scrollToSection('beranda')" 
            :class="[activeSection === 'beranda' ? 'text-orange-400 font-semibold' : 'text-gray-300 hover:text-white']" 
            class="transition-colors relative group py-2 cursor-pointer"
          >
            Beranda
            <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-orange-400 transition-all group-hover:w-full" :class="{ 'w-full': activeSection === 'beranda' }"></span>
          </a>

          <!-- Servis Motor -->
          <a 
            @click="scrollToSection('motor')" 
            :class="[activeSection === 'motor' ? 'text-orange-400 font-semibold' : 'text-gray-300 hover:text-orange-400']" 
            class="transition-colors relative group py-2 cursor-pointer"
          >
            Servis Motor
            <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-orange-400 transition-all group-hover:w-full" :class="{ 'w-full': activeSection === 'motor' }"></span>
          </a>

          <!-- Servis Elektronik -->
          <a 
            @click="scrollToSection('elektronik')" 
            :class="[activeSection === 'elektronik' ? 'text-orange-400 font-semibold' : 'text-gray-300 hover:text-orange-400']" 
            class="transition-colors relative group py-2 cursor-pointer"
          >
            Servis Elektronik
            <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-orange-400 transition-all group-hover:w-full" :class="{ 'w-full': activeSection === 'elektronik' }"></span>
          </a>

          <!-- Permak -->
          <a 
            @click="scrollToSection('permak')" 
            :class="[activeSection === 'permak' ? 'text-orange-400 font-semibold' : 'text-gray-300 hover:text-orange-400']" 
            class="transition-colors relative group py-2 cursor-pointer"
          >
            Permak
            <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-orange-400 transition-all group-hover:w-full" :class="{ 'w-full': activeSection === 'permak' }"></span>
          </a>

          <!-- Kopi -->
          <a 
            @click="scrollToSection('kopi')" 
            :class="[activeSection === 'kopi' ? 'text-orange-400 font-semibold' : 'text-gray-300 hover:text-orange-400']" 
            class="transition-colors relative group py-2 cursor-pointer"
          >
            Kopi
            <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-orange-400 transition-all group-hover:w-full" :class="{ 'w-full': activeSection === 'kopi' }"></span>
          </a>

          <!-- Lokasi -->
          <a 
            @click="scrollToSection('lokasi')" 
            :class="[activeSection === 'lokasi' ? 'text-orange-400 font-semibold' : 'text-gray-300 hover:text-orange-400']" 
            class="transition-colors relative group py-2 cursor-pointer"
          >
            Lokasi
            <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-orange-400 transition-all group-hover:w-full" :class="{ 'w-full': activeSection === 'lokasi' }"></span>
          </a>

        </div>

        <!-- BAGIAN KANAN: TOMBOL KONTAK -->
        <div class="hidden md:block">
          <button class="bg-orange-500 hover:bg-orange-600 text-white px-6 py-2.5 rounded-lg font-semibold transition-all shadow-[0_0_15px_rgba(249,115,22,0.4)] hover:shadow-[0_0_25px_rgba(249,115,22,0.6)] hover:-translate-y-1 flex items-center gap-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path></svg>
            Hubungi Kami
          </button>
        </div>

        <!-- TOMBOL HAMBURGER (Mobile) -->
        <div class="md:hidden flex items-center">
          <button @click="isOpenMobile = !isOpenMobile" class="text-gray-300 hover:text-white focus:outline-none p-2">
            <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path v-if="!isOpenMobile" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
              <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

      </div>
    </div>

    <!-- MENU DROPDOWN MOBILE -->
    <div v-if="isOpenMobile" class="md:hidden bg-slate-950/95 backdrop-blur-xl border-b border-white/10 px-4 pt-2 pb-6 space-y-3 transition-all">
      <a 
        @click="scrollToSection('beranda')" 
        class="block px-3 py-2 rounded-md text-base font-medium cursor-pointer"
        :class="[activeSection === 'beranda' ? 'bg-orange-500/10 text-orange-400 font-semibold' : 'text-gray-200 hover:bg-gray-800 hover:text-orange-400']"
      >
        Beranda
      </a>
      <a 
        @click="scrollToSection('motor')" 
        class="block px-3 py-2 rounded-md text-base font-medium cursor-pointer"
        :class="[activeSection === 'motor' ? 'bg-orange-500/10 text-orange-400 font-semibold' : 'text-gray-200 hover:bg-gray-800 hover:text-orange-400']"
      >
        Servis Motor
      </a>
      <a 
        @click="scrollToSection('elektronik')" 
        class="block px-3 py-2 rounded-md text-base font-medium cursor-pointer"
        :class="[activeSection === 'elektronik' ? 'bg-orange-500/10 text-orange-400 font-semibold' : 'text-gray-200 hover:bg-gray-800 hover:text-orange-400']"
      >
        Servis Elektronik
      </a>
      <a 
        @click="scrollToSection('permak')" 
        class="block px-3 py-2 rounded-md text-base font-medium cursor-pointer"
        :class="[activeSection === 'permak' ? 'bg-orange-500/10 text-orange-400 font-semibold' : 'text-gray-200 hover:bg-gray-800 hover:text-orange-400']"
      >
        Permak
      </a>
      <a 
        @click="scrollToSection('kopi')" 
        class="block px-3 py-2 rounded-md text-base font-medium cursor-pointer"
        :class="[activeSection === 'kopi' ? 'bg-orange-500/10 text-orange-400 font-semibold' : 'text-gray-200 hover:bg-gray-800 hover:text-orange-400']"
      >
        Kopi
      </a>
      <a 
        @click="scrollToSection('lokasi')" 
        class="block px-3 py-2 rounded-md text-base font-medium cursor-pointer"
        :class="[activeSection === 'lokasi' ? 'bg-orange-500/10 text-orange-400 font-semibold' : 'text-gray-200 hover:bg-gray-800 hover:text-orange-400']"
      >
        Lokasi
      </a>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const route = useRoute()
const isOpenMobile = ref(false)
const activeSection = ref('beranda')

const scrollToSection = (sectionId) => {
  isOpenMobile.value = false
  const element = document.getElementById(sectionId)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
    activeSection.value = sectionId
  }
}

const handleScroll = () => {
  if (route.path !== '/') return
  const scrollContainer = document.querySelector('.overflow-y-auto')
  const scrollTop = scrollContainer ? scrollContainer.scrollTop : window.scrollY

  const beranda = document.getElementById('beranda')
  const motor = document.getElementById('motor')
  const elektronik = document.getElementById('elektronik')
  const lokasi = document.getElementById('lokasi')

  if (lokasi && scrollTop >= lokasi.offsetTop - 200) {
    activeSection.value = 'lokasi'
  } else if (elektronik && scrollTop >= elektronik.offsetTop - 200) {
    activeSection.value = 'elektronik'
  } else if (motor && scrollTop >= motor.offsetTop - 200) {
    activeSection.value = 'motor'
  } else {
    activeSection.value = 'beranda'
  }
}

onMounted(() => {
  const scrollContainer = document.querySelector('.overflow-y-auto')
  if (scrollContainer) {
    scrollContainer.addEventListener('scroll', handleScroll)
  } else {
    window.addEventListener('scroll', handleScroll)
  }
})

onUnmounted(() => {
  const scrollContainer = document.querySelector('.overflow-y-auto')
  if (scrollContainer) {
    scrollContainer.removeEventListener('scroll', handleScroll)
  } else {
    window.removeEventListener('scroll', handleScroll)
  }
})
</script>