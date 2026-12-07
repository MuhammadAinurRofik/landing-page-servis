<template>
  <div id="beranda" class="relative w-full min-h-[100dvh] overflow-hidden flex flex-col justify-center bg-black text-white select-none pt-16 lg:pt-0">
    
    <!-- LATAR BELAKANG & GAMBAR -->
    <div class="absolute inset-0 z-0 pointer-events-none">
      <img 
        src="/images/workbench.jpg" 
        alt="Workshop Background" 
        class="w-full h-full object-cover filter brightness-90 contrast-105 object-[65%_center] md:object-[75%_center]"
      />
      <!-- Gradasi Khusus Mobile: Gelap di atas & bawah, transparan di tengah agar mesin terlihat -->
      <div class="absolute inset-0 bg-gradient-to-b from-black/95 via-black/50 to-black/90 md:hidden"></div>
      <!-- Gradasi Khusus Desktop: Gelap pekat di kiri, memudar ke kanan -->
      <div class="absolute inset-0 hidden md:block bg-gradient-to-r from-black/95 via-black/70 to-transparent"></div>
    </div>

    <!-- KONTEN UTAMA -->
    <div class="relative z-10 max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 py-12 md:py-24 flex flex-col justify-center animate-fade-in-up">
      
      <!-- Rata tengah di mobile (text-center), rata kiri di desktop (md:text-left) -->
      <div class="max-w-3xl mx-auto md:mx-0 text-center md:text-left w-full px-4 sm:px-0">
        <!-- Judul Utama -->
        <h1 class="text-4xl sm:text-5xl lg:text-7xl font-black tracking-tight mb-4 md:mb-8 leading-[1.1] drop-shadow-2xl">
          Servis Motor & <br />
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">
            Alat Elektronik
          </span>
        </h1>

        <!-- Deskripsi -->
        <p class="text-slate-200 text-sm sm:text-xl max-w-xl mx-auto md:mx-0 mb-6 md:mb-12 leading-relaxed font-light drop-shadow-lg">
          Menggabungkan keahlian mekanik mesin kendaraan dan diagnosis presisi elektronik dalam satu meja kerja profesional yang terpercaya.
        </p>

        <!-- Tombol Aksi: Grid 2 kolom di mobile, sejajar (flex) di desktop -->
        <div class="grid grid-cols-2 sm:flex sm:flex-wrap gap-2.5 sm:gap-4 mb-0 md:mb-4">
          
          <!-- Tombol 1: Servis Motor (Oranye) -->
          <button @click="scrollToMotor" class="px-3 py-3 sm:px-7 sm:py-4 bg-orange-500 hover:bg-orange-600 text-white font-bold text-xs sm:text-sm tracking-wide rounded-xl transition-all shadow-[0_0_20px_rgba(249,115,22,0.4)] hover:shadow-[0_0_30px_rgba(249,115,22,0.6)] flex items-center justify-center gap-1.5 sm:gap-2 group cursor-pointer whitespace-nowrap">
            <span>Servis Motor</span>
            <svg class="w-4 h-4 sm:w-5 sm:h-5 group-hover:translate-x-1 transition-transform shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
            </svg>
          </button>

          <!-- Tombol 2: Servis Elektronik (Biru) -->
          <button @click="scrollToElektronik" class="px-3 py-3 sm:px-7 sm:py-4 bg-blue-500 hover:bg-blue-600 text-white font-bold text-xs sm:text-sm tracking-wide rounded-xl transition-all shadow-[0_0_20px_rgba(59,130,246,0.4)] hover:shadow-[0_0_30px_rgba(59,130,246,0.6)] flex items-center justify-center gap-1.5 sm:gap-2 group cursor-pointer whitespace-nowrap">
            <span>Servis Elektronik</span>
            <svg class="w-4 h-4 sm:w-5 sm:h-5 group-hover:translate-x-1 transition-transform shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
            </svg>
          </button>

          <!-- Tombol 3: Lokasi (Lebar penuh col-span-2 di mobile, oranye + ikon pin) -->
          <button @click="scrollToLokasi" class="col-span-2 px-4 py-3 sm:px-7 sm:py-4 bg-orange-500 hover:bg-orange-600 text-white font-bold text-xs sm:text-sm tracking-wide rounded-xl transition-all shadow-[0_0_20px_rgba(249,115,22,0.4)] hover:shadow-[0_0_30px_rgba(249,115,22,0.6)] flex items-center justify-center gap-2 group cursor-pointer">
            <svg class="w-4 h-4 sm:w-5 sm:h-5 text-white shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
            </svg>
            <span>Lokasi</span>
          </button>

        </div>
      </div>

      <!-- FITUR BADGE DI BAWAH TOMBOL -->
      <div class="flex flex-col sm:flex-row gap-2.5 sm:gap-6 mt-4 w-full sm:w-fit mx-auto md:mx-0 sm:bg-black/50 sm:backdrop-blur-md sm:p-4 sm:rounded-2xl sm:shadow-xl sm:border sm:border-slate-700/50 px-4">
        
        <!-- Item 1: Akurasi Tinggi -->
        <div class="flex items-center justify-center sm:justify-start gap-2 w-full sm:w-auto bg-black/75 sm:bg-transparent backdrop-blur-md sm:backdrop-blur-none py-3 px-4 sm:p-0 rounded-xl sm:rounded-none border border-zinc-800/80 sm:border-none shadow-lg sm:shadow-none text-slate-200 text-xs sm:text-base font-semibold sm:font-medium">
          <svg class="w-4 h-4 sm:w-5 sm:h-5 text-orange-500 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          <span>Akurasi Tinggi</span>
        </div>
        
        <!-- Item 2: Jam Buka -->
        <div class="flex items-center justify-center sm:justify-start gap-2 w-full sm:w-auto bg-black/75 sm:bg-transparent backdrop-blur-md sm:backdrop-blur-none py-3 px-4 sm:p-0 rounded-xl sm:rounded-none border border-zinc-800/80 sm:border-none shadow-lg sm:shadow-none text-slate-200 text-xs sm:text-base font-semibold sm:font-medium">
          <svg class="w-4 h-4 sm:w-5 sm:h-5 text-orange-500 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          <span>Buka Pukul 07:30 - 15:00</span>
        </div>
        
        <!-- Item 3: Libur Hari Jum'at (dengan ikon kalender) -->
        <div class="flex items-center justify-center sm:justify-start gap-2 w-full sm:w-auto bg-black/75 sm:bg-transparent backdrop-blur-md sm:backdrop-blur-none py-3 px-4 sm:p-0 rounded-xl sm:rounded-none border border-zinc-800/80 sm:border-none shadow-lg sm:shadow-none text-slate-200 text-xs sm:text-base font-semibold sm:font-medium">
          <svg class="w-4 h-4 sm:w-5 sm:h-5 text-orange-500 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
          </svg>
          <span>Libur Hari Jum'at</span>
        </div>
        
      </div>

    </div>
  </div>
</template>

<script setup>
const scrollToMotor = () => {
  document.getElementById('motor')?.scrollIntoView({ behavior: 'smooth' })
}

const scrollToElektronik = () => {
  document.getElementById('elektronik')?.scrollIntoView({ behavior: 'smooth' })
}

const scrollToLokasi = () => {
  document.getElementById('lokasi')?.scrollIntoView({ behavior: 'smooth' })
}

const scrollToPermak = () => {
  document.getElementById('permakan')?.scrollIntoView({ behavior: 'smooth' })
}

const scrollToKopi = () => {
  document.getElementById('kopi')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<style scoped>
.animate-fade-in-up {
  animation: fadeInUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>