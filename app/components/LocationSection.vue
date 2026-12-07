<template>
  <div 
    id="lokasi" 
    class="relative overflow-hidden w-full border-t border-zinc-800/80 bg-black pt-24 pb-20 lg:py-24"
  >
    <!-- LATAR BELAKANG: GLOW EMERALD & POLA TITIK HALUS (Ringan untuk Mobile) -->
    <div class="absolute inset-0 pointer-events-none z-0 overflow-hidden select-none">
      <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,rgba(16,185,129,0.16),rgba(0,0,0,0)_70%)]"></div>
      <div 
        class="absolute inset-0 opacity-15"
        style="background-image: radial-gradient(#10b981 1px, transparent 1px); background-size: 28px 28px;"
      ></div>
      <div class="absolute inset-x-0 top-0 h-24 bg-gradient-to-b from-black to-transparent"></div>
      <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-black to-transparent"></div>
    </div>

    <!-- KONTEN UTAMA -->
    <div class="relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-12 lg:px-8 lg:py-8">
      
      <!-- Header Bagian Lokasi -->
      <div class="text-center max-w-3xl mx-auto mb-10 lg:mb-14">
        <h2 class="text-3xl sm:text-4xl font-black tracking-tight mb-3 text-white">
          Kunjungi <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 to-teal-500">Bengkel Kami</span>
        </h2>
        <p class="text-slate-300 text-sm sm:text-base font-light leading-relaxed max-w-2xl mx-auto">
          Datang langsung ke bengkel kami di Sukodono, Sidoarjo untuk pengecekan dan konsultasi kerusakan motor maupun perangkat elektronik Anda.
        </p>
      </div>

      <!-- Grid 2 Kolom: Detail Lokasi & Peta Interaktif -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 w-full items-stretch">
        
        <!-- KOLOM KIRI: DETAIL ALAMAT & JAM OPERASIONAL -->
        <div class="lg:col-span-5 bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 p-6 sm:p-8 rounded-2xl shadow-xl flex flex-col justify-between gap-6">
          <div>
            <!-- Nama Workshop -->
            <div class="flex items-start gap-3.5 mb-5">
              <div class="w-11 h-11 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400 shrink-0 mt-0.5">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                </svg>
              </div>
              <div>
                <h3 class="text-xl sm:text-2xl font-bold text-white leading-tight">
                  SAM SERVICE
                </h3>
                <p class="text-emerald-400 text-xs font-mono tracking-wider uppercase mt-0.5">
                  Samsul Servis • Motor & Elektronik
                </p>
              </div>
            </div>

            <!-- Alamat Lengkap -->
            <div class="bg-black/50 border border-zinc-800/80 rounded-xl p-4 mb-6">
              <div class="text-[11px] font-mono uppercase tracking-wider text-slate-400 mb-1">
                Alamat Lengkap
              </div>
              <p class="text-slate-200 text-sm leading-relaxed">
                {{ alamatLengkap }}
              </p>
            </div>
            
            <!-- Jam Operasional -->
            <div class="space-y-3 border-t border-zinc-800 pt-5">
              <div class="text-[11px] font-mono uppercase tracking-wider text-slate-400 mb-2">
                Jam Operasional
              </div>
              <div class="flex items-center justify-between gap-2 text-xs sm:text-sm">
                <span class="text-slate-400">Senin - Kamis</span>
                <span class="text-white font-semibold">07:30 - 15:00 WIB</span>
              </div>
              <div class="flex items-center justify-between gap-2 text-xs sm:text-sm">
                <span class="text-slate-400">Sabtu - Minggu</span>
                <span class="text-white font-semibold">07:30 - 15:00 WIB</span>
              </div>
              <div class="flex items-center justify-between gap-2 text-xs sm:text-sm">
                <span class="text-slate-400">Jum'at</span>
                <span class="px-2.5 py-0.5 rounded-md bg-orange-500/15 border border-orange-500/30 text-orange-400 font-semibold text-xs">
                  Libur / Tutup
                </span>
              </div>
            </div>
          </div>

          <!-- Tombol Aksi -->
          <div class="flex flex-col sm:flex-row gap-3 pt-2">
            <a 
              href="https://maps.app.goo.gl/HXNbQbowcFPUMQ936" 
              target="_blank" 
              rel="noopener noreferrer"
              class="flex-1 py-3.5 px-5 bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs sm:text-sm tracking-wider uppercase rounded-xl transition-all text-center flex items-center justify-center gap-2 shadow-[0_0_20px_rgba(16,185,129,0.3)]"
            >
              <span>Buka Google Maps</span>
              <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
              </svg>
            </a>

            <button 
              @click="salinAlamat"
              type="button"
              class="py-3.5 px-4 bg-zinc-800 hover:bg-zinc-700 text-slate-200 font-semibold text-xs sm:text-sm rounded-xl border border-zinc-700 transition-colors flex items-center justify-center gap-2 cursor-pointer shrink-0"
            >
              <svg v-if="!terkopi" class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/>
              </svg>
              <svg v-else class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/>
              </svg>
              <span>{{ terkopi ? 'Tersalin!' : 'Salin Alamat' }}</span>
            </button>
          </div>
        </div>

        <!-- KOLOM KANAN: PETA GOOGLE MAPS INTERAKTIF -->
        <div class="lg:col-span-7 bg-zinc-950 border border-zinc-800 hover:border-emerald-500/40 transition-colors rounded-2xl min-h-[320px] sm:min-h-[380px] lg:min-h-[440px] relative overflow-hidden shadow-2xl flex flex-col">
          <!-- Label Lokasi Melayang di Pojok Kiri Atas -->
          <div class="absolute top-3 left-3 z-10 bg-black/80 border border-zinc-700/80 px-3 py-1.5 rounded-lg flex items-center gap-2 pointer-events-none">
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span class="text-[11px] font-medium text-slate-200">Anggaswangi, Sukodono, Sidoarjo</span>
          </div>

          <iframe
            title="Peta Lokasi Samsul Servis"
            src="https://maps.google.com/maps?q=Samsul+Servis,+HMMP%2B427,+Anggaswangi,+Sukodono,+Sidoarjo&hl=id&z=16&output=embed"
            class="w-full h-full flex-1 min-h-[320px] sm:min-h-[380px] border-0 opacity-90 hover:opacity-100 transition-opacity"
            allowfullscreen=""
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>

      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const alamatLengkap = 'HMMP+427, Anggaswangi, Kec. Sukodono, Kabupaten Sidoarjo, Jawa Timur 61258'
const terkopi = ref(false)

const salinAlamat = async () => {
  try {
    await navigator.clipboard.writeText(alamatLengkap)
    terkopi.value = true
    setTimeout(() => {
      terkopi.value = false
    }, 2000)
  } catch (err) {
    console.error('Gagal menyalin alamat:', err)
  }
}
</script>