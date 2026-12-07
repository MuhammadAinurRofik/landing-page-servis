<template>
  <div class="relative w-full h-[100dvh] overflow-hidden bg-black font-sans select-none">
    
    <!-- 1. KONTEN HALAMAN (Di belakang pintu) -->
    <div class="absolute inset-0 z-0 overflow-y-auto bg-black">
      <Navbar />
      <div>
        <slot />
      </div>
    </div>

    <!-- 2. PINTU HARMONIKA KIRI (Tema Besi Hitam & Zinc Metalik) -->
    <div
      @mousedown="startDrag"
      @touchstart.passive="startDrag"
      class="absolute top-0 left-0 w-1/2 h-full z-20 flex cursor-grab active:cursor-grabbing touch-none"
      :style="{ transform: `translateX(-${(openPercentage / 100) * 92}%)`, transition: isDragging ? 'none' : 'transform 0.5s ease-out' }"
    >
      <!-- Mobile: 3 bilah, Tablet (sm): 5 bilah, Desktop (lg): 8 bilah -->
      <div 
        v-for="i in 8" 
        :key="'kiri-'+i" 
        :class="i > 5 ? 'hidden lg:flex' : (i > 3 ? 'hidden sm:flex' : 'flex')"
        class="flex-1 h-full bg-gradient-to-r from-zinc-900 via-zinc-700 to-zinc-900 border-r border-black/80 relative flex-col justify-evenly overflow-hidden shadow-[inset_0_0_20px_rgba(0,0,0,0.9)]"
      >
        <!-- Mobile: 8 baris silangan agar rapat memenuhi layar tinggi HP, Desktop: 6 baris -->
        <div 
          v-for="j in 8" 
          :key="'silang-kiri-'+i+'-'+j" 
          :class="j > 6 ? 'lg:hidden' : ''"
          class="relative w-full flex-1 lg:flex-none lg:h-24 pointer-events-none"
        >
          <!-- Silangan Besi Tebal (Sudut lebih tajam di mobile agar membentuk pola belah ketupat rapi) -->
          <div class="absolute top-1/2 left-[-55%] sm:left-[-25%] w-[210%] sm:w-[150%] h-1.5 sm:h-2 bg-zinc-800 rotate-[58deg] sm:rotate-45 border-t border-zinc-600/30 border-b border-black/90 shadow-sm"></div>
          <div class="absolute top-1/2 left-[-55%] sm:left-[-25%] w-[210%] sm:w-[150%] h-1.5 sm:h-2 bg-zinc-800 -rotate-[58deg] sm:-rotate-45 border-t border-zinc-600/30 border-b border-black/90 shadow-sm"></div>
          <!-- Paku Keling 3D -->
          <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-2.5 h-2.5 sm:w-3.5 sm:h-3.5 rounded-full bg-gradient-to-br from-zinc-400 to-zinc-700 border border-black shadow-[0_2px_4px_rgba(0,0,0,0.8)]"></div>
        </div>
      </div>

      <!-- Tiang Utama Kiri (Lebih ramping di mobile: w-7, Desktop tetap w-12) -->
      <div class="w-7 sm:w-10 lg:w-12 h-full bg-gradient-to-r from-zinc-800 to-black border-l-2 border-zinc-600 z-10 shadow-2xl relative flex items-center justify-end shrink-0">
         <div class="absolute right-0 top-1/2 -translate-y-1/2 w-5 h-16 sm:w-7 sm:h-20 bg-gradient-to-r from-zinc-700 to-zinc-600 border-y border-l border-zinc-500/30 rounded-l-md shadow-[inset_2px_0_5px_rgba(255,255,255,0.1),-3px_3px_5px_rgba(0,0,0,0.8)] flex items-center justify-center">
            <div class="w-2 h-6 sm:w-3 sm:h-8 bg-black rounded-full shadow-inner"></div>
         </div>
         <div class="w-2.5 h-28 sm:w-4 sm:h-40 bg-black/60 rounded-l-full shadow-[inset_2px_0_4px_rgba(0,0,0,0.9)] border-l border-zinc-900 mr-1.5 sm:mr-2 pointer-events-none"></div>
      </div>
    </div>

    <!-- 3. PINTU HARMONIKA KANAN (Tema Besi Hitam & Zinc Metalik) -->
    <div
      @mousedown="startDrag"
      @touchstart.passive="startDrag"
      class="absolute top-0 right-0 w-1/2 h-full z-20 flex cursor-grab active:cursor-grabbing touch-none"
      :style="{ transform: `translateX(${(openPercentage / 100) * 92}%)`, transition: isDragging ? 'none' : 'transform 0.5s ease-out' }"
    >
      <!-- Tiang Utama Kanan -->
      <div class="w-7 sm:w-10 lg:w-12 h-full bg-gradient-to-r from-black to-zinc-800 border-r-2 border-zinc-600 z-10 shadow-2xl relative flex items-center justify-start shrink-0">
         <div class="absolute left-0 top-1/2 -translate-y-1/2 w-5 h-16 sm:w-7 sm:h-20 bg-gradient-to-r from-zinc-600 to-zinc-700 border-y border-r border-zinc-500/30 rounded-r-md shadow-[inset_-2px_0_5px_rgba(255,255,255,0.1),3px_3px_5px_rgba(0,0,0,0.8)] flex items-center justify-center">
            <div class="w-2 h-6 sm:w-3 sm:h-8 bg-black rounded-full shadow-inner"></div>
         </div>
         <div class="w-2.5 h-28 sm:w-4 sm:h-40 bg-black/60 rounded-r-full shadow-[inset_-2px_0_4px_rgba(0,0,0,0.9)] border-r border-zinc-900 ml-1.5 sm:ml-2 pointer-events-none"></div>
      </div>

      <div 
        v-for="i in 8" 
        :key="'kanan-'+i" 
        :class="i > 5 ? 'hidden lg:flex' : (i > 3 ? 'hidden sm:flex' : 'flex')"
        class="flex-1 h-full bg-gradient-to-r from-zinc-900 via-zinc-700 to-zinc-900 border-l border-black/80 relative flex-col justify-evenly overflow-hidden shadow-[inset_0_0_20px_rgba(0,0,0,0.9)]"
      >
        <div 
          v-for="j in 8" 
          :key="'silang-kanan-'+i+'-'+j" 
          :class="j > 6 ? 'lg:hidden' : ''"
          class="relative w-full flex-1 lg:flex-none lg:h-24 pointer-events-none"
        >
          <div class="absolute top-1/2 left-[-55%] sm:left-[-25%] w-[210%] sm:w-[150%] h-1.5 sm:h-2 bg-zinc-800 rotate-[58deg] sm:rotate-45 border-t border-zinc-600/30 border-b border-black/90 shadow-sm"></div>
          <div class="absolute top-1/2 left-[-55%] sm:left-[-25%] w-[210%] sm:w-[150%] h-1.5 sm:h-2 bg-zinc-800 -rotate-[58deg] sm:-rotate-45 border-t border-zinc-600/30 border-b border-black/90 shadow-sm"></div>
          <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-2.5 h-2.5 sm:w-3.5 sm:h-3.5 rounded-full bg-gradient-to-br from-zinc-400 to-zinc-700 border border-black shadow-[0_2px_4px_rgba(0,0,0,0.8)]"></div>
        </div>
      </div>
    </div>

    <!-- 4. GEMBOK KUNINGAN TUA (Skala lebih pas di mobile) -->
    <div 
      :class="openPercentage > 5 ? 'opacity-0 pointer-events-none scale-75 translate-y-10' : 'opacity-100 scale-90 sm:scale-100 translate-y-0'"
      class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-30 transition-all duration-500 cursor-pointer drop-shadow-[0_15px_15px_rgba(0,0,0,0.8)] flex flex-col items-center group -mt-2"
      @click="bukaGembokLaluPintu"
    >
      <!-- Besi U (Shackle) Gembok Baja -->
      <div
        class="w-12 h-14 border-[7px] border-zinc-300 rounded-t-full border-b-0 transition-all duration-300 origin-bottom-right shadow-[inset_0_2px_5px_rgba(255,255,255,0.6)]"
        :class="isUnlocked ? '-translate-y-6 rotate-12' : 'translate-y-2 group-hover:-translate-y-0'"
      ></div>

      <!-- Badan Gembok Kuningan -->
      <div class="w-20 h-16 bg-gradient-to-b from-amber-600 via-amber-700 to-amber-900 rounded-lg relative shadow-xl border-2 border-amber-950 flex flex-col items-center justify-center z-10 hover:brightness-110 transition-all">
         <div class="absolute top-2 w-16 h-px bg-amber-400/50"></div>
         <!-- Lubang Kunci Klasik -->
         <div class="w-4 h-4 bg-black rounded-full relative mt-1 border border-amber-950 shadow-inner">
            <div class="absolute -bottom-3 left-1/2 -translate-x-1/2 w-2 h-4 bg-black rounded-b-sm border-b border-x border-amber-950"></div>
         </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const openPercentage = ref(0)
const isDragging = ref(false)
const startX = ref(0)
const isUnlocked = ref(false) 

const bukaGembokLaluPintu = () => {
  if(openPercentage.value > 0) return
  isUnlocked.value = true
  setTimeout(() => { openPercentage.value = 100 }, 300)
}

const startDrag = (e) => {
  isDragging.value = true
  isUnlocked.value = true 
  startX.value = e.type.includes('mouse') ? e.pageX : e.touches[0].pageX
}

const onDrag = (e) => {
  if (!isDragging.value) return
  const currentX = e.type.includes('mouse') ? e.pageX : e.touches[0].pageX
  const center = window.innerWidth / 2
  const distanceFromCenter = Math.abs(currentX - center)
  openPercentage.value = Math.max(0, Math.min((distanceFromCenter / center) * 100, 100))
}

const stopDrag = (e) => {
  if (!isDragging.value) return
  isDragging.value = false
  const currentX = e.type.includes('mouse') ? e.pageX : e.changedTouches[0].pageX
  const dragDistance = Math.abs(currentX - startX.value)
  
  if (dragDistance < 10) {
    if (openPercentage.value === 0) {
      bukaGembokLaluPintu()
    } else {
      openPercentage.value = 0
      setTimeout(() => { isUnlocked.value = false }, 500) 
    }
  } else {
    if (openPercentage.value > 50) {
      openPercentage.value = 100
    } else {
      openPercentage.value = 0
      setTimeout(() => { isUnlocked.value = false }, 500) 
    }
  }
}

onMounted(() => {
  window.addEventListener('mousemove', onDrag)
  window.addEventListener('mouseup', stopDrag)
  window.addEventListener('touchmove', onDrag, { passive: true })
  window.addEventListener('touchend', stopDrag)
})
onUnmounted(() => {
  window.removeEventListener('mousemove', onDrag)
  window.removeEventListener('mouseup', stopDrag)
  window.removeEventListener('touchmove', onDrag)
  window.removeEventListener('touchend', stopDrag)
})
</script>