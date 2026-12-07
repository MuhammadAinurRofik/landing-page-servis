<template>
  <div 
    id="permak" 
    ref="sectionRef"
    class="relative overflow-hidden w-full border-t border-zinc-800/80 bg-black pt-24 pb-20 lg:py-24"
  >
    <!-- LATAR BELAKANG: GLOW ROSE + CANVAS ANIMASI JAHITAN & ANYAMAN KAIN -->
    <div class="absolute inset-0 pointer-events-none z-0 overflow-hidden select-none">
      <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,rgba(244,63,94,0.16),rgba(0,0,0,0)_70%)]"></div>

      <canvas ref="canvasRef" class="w-full h-full block"></canvas>

      <div class="absolute inset-x-0 top-0 h-24 bg-gradient-to-b from-black to-transparent"></div>
      <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-black to-transparent"></div>
    </div>

    <!-- KONTEN UTAMA: KONSEP 1 (BENTO GRID) -->
    <div class="relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8">
      
      <!-- Header -->
      <div class="text-center max-w-3xl mx-auto mb-10 lg:mb-12">
        <h2 class="text-3xl sm:text-4xl font-black tracking-tight mb-3 text-white">
          Jasa <span class="text-transparent bg-clip-text bg-gradient-to-r from-rose-400 to-pink-500">Permak Pakaian</span>
        </h2>
        <p class="text-slate-300 text-sm sm:text-base font-light leading-relaxed max-w-2xl mx-auto">
          Menerima perbaikan berbagai jenis pakaian harian, celana jeans, hingga seragam agar kembali pas dan nyaman dipakai.
        </p>
      </div>

      <!-- Bento Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 lg:gap-6 w-full">
        
        <!-- KARTU BESAR KIRI (Highlight + Bahan yang Diterima) -->
        <div class="lg:col-span-5 bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 hover:border-rose-500/50 transition-colors p-6 sm:p-8 rounded-2xl shadow-xl flex flex-col justify-between gap-6 relative overflow-hidden">
          <!-- Aksen Garis Jahitan Putus-Putus di Pojok -->
          <div class="absolute inset-3 border border-dashed border-rose-500/20 rounded-xl pointer-events-none"></div>

          <div class="relative z-10">
            <span class="inline-block px-3 py-1 rounded-md bg-rose-500/15 border border-rose-500/30 text-rose-400 text-[11px] font-mono uppercase tracking-wider mb-4">
              Bisa Ditunggu / Titip
            </span>
            <h3 class="text-2xl sm:text-3xl font-black text-white leading-tight mb-3">
              Pakaian Lama Kembali <span class="text-rose-400">Pas & Rapi</span>
            </h3>
            <p class="text-slate-400 text-sm leading-relaxed">
              Dikerjakan dengan mesin jahit khusus bahan tipis maupun tebal (jeans/jaket) sehingga hasil jahitan rapi, kuat, dan tidak mudah lepas.
            </p>
          </div>

          <!-- Tag Bahan yang Diterima -->
          <div class="relative z-10 pt-4 border-t border-zinc-800">
            <div class="text-[11px] font-mono uppercase tracking-wider text-slate-400 mb-3">
              Menerima Bahan:
            </div>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1.5 rounded-lg bg-black/60 border border-zinc-800 text-slate-200 text-xs font-medium">Celana Jeans</span>
              <span class="px-3 py-1.5 rounded-lg bg-black/60 border border-zinc-800 text-slate-200 text-xs font-medium">Kemeja & Kaos</span>
              <span class="px-3 py-1.5 rounded-lg bg-black/60 border border-zinc-800 text-slate-200 text-xs font-medium">Jaket & Hoodie</span>
              <span class="px-3 py-1.5 rounded-lg bg-black/60 border border-zinc-800 text-slate-200 text-xs font-medium">Seragam Sekolah/Kerja</span>
            </div>
          </div>
        </div>

        <!-- KOLOM KANAN: 1 KARTU LEBAR + 2 KARTU BERDAMPINGAN -->
        <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-4 lg:gap-6">
          
          <!-- Kartu Lebar Atas -->
          <div class="sm:col-span-2 bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 hover:border-rose-500/50 transition-colors p-6 rounded-2xl shadow-xl flex flex-col sm:flex-row sm:items-center gap-5">
            <div class="w-14 h-14 rounded-2xl bg-rose-500/15 border border-rose-500/30 flex items-center justify-center text-rose-400 shrink-0">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.121 14.121L19 19m-7-7l7-7m-7 7l-2.879 2.879M12 12L9.121 9.121m0 5.758a3 3 0 10-4.243 4.243 3 3 0 004.243-4.243zm0-5.758a3 3 0 10-4.243-4.243 3 3 0 004.243 4.243z"/>
              </svg>
            </div>
            <div>
              <h3 class="text-lg sm:text-xl font-bold text-white mb-1">Potong & Kecilkan Ukuran</h3>
              <p class="text-slate-400 text-sm leading-relaxed">
                Potong panjang celana (termasuk sambung ujung asli jeans), kecilkan lingkar pinggang, paha, lengan, atau badan baju agar pas di badan.
              </p>
            </div>
          </div>

          <!-- Kartu Kiri Bawah -->
          <div class="bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 hover:border-rose-500/50 transition-colors p-6 rounded-2xl shadow-xl flex flex-col justify-between">
            <div class="w-11 h-11 rounded-xl bg-rose-500/15 border border-rose-500/30 flex items-center justify-center text-rose-400 mb-4">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
              </svg>
            </div>
            <div>
              <h3 class="text-base sm:text-lg font-bold text-white mb-1.5">Ganti Resleting & Kancing</h3>
              <p class="text-slate-400 text-xs sm:text-sm leading-relaxed">
                Ganti resleting celana jeans, jaket, rok, pasang kancing jeans/kemeja, hingga ganti karet pinggang.
              </p>
            </div>
          </div>

          <!-- Kartu Kanan Bawah -->
          <div class="bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 hover:border-rose-500/50 transition-colors p-6 rounded-2xl shadow-xl flex flex-col justify-between">
            <div class="w-11 h-11 rounded-xl bg-rose-500/15 border border-rose-500/30 flex items-center justify-center text-rose-400 mb-4">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
              </svg>
            </div>
            <div>
              <h3 class="text-base sm:text-lg font-bold text-white mb-1.5">Tambal & Obras Rapi</h3>
              <p class="text-slate-400 text-xs sm:text-sm leading-relaxed">
                Perbaikan jahitan lepas, tambal bagian kain yang sobek, pasang bet/atribut, dan obras pinggiran kain.
              </p>
            </div>
          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const sectionRef = ref(null)
const canvasRef = ref(null)

let animationFrameId = null
let resizeObserver = null
let intersectionObserver = null
let isVisible = false

onMounted(() => {
  const canvas = canvasRef.value
  const section = sectionRef.value
  if (!canvas || !section) return

  const ctx = canvas.getContext('2d')
  const staticPatternCanvas = document.createElement('canvas')
  const staticCtx = staticPatternCanvas.getContext('2d')

  const gridSize = 48
  let width = 0
  let height = 0
  let cols = 0
  let rows = 0
  let stitches = []
  let threads = []

  // Pre-render pola alas potong (cutting mat) & anyaman kain tipis 1 kali saja
  const renderStaticPattern = (dpr) => {
    staticPatternCanvas.width = width * dpr
    staticPatternCanvas.height = height * dpr
    staticCtx.setTransform(dpr, 0, 0, dpr, 0, 0)
    staticCtx.clearRect(0, 0, width, height)

    // Garis jahitan latar putus-putus sangat halus
    staticCtx.save()
    staticCtx.strokeStyle = 'rgba(244, 63, 94, 0.11)'
    staticCtx.lineWidth = 1
    staticCtx.setLineDash([4, 6])

    staticCtx.beginPath()
    for (let x = 0; x <= width; x += gridSize) {
      staticCtx.moveTo(x + 0.5, 0)
      staticCtx.lineTo(x + 0.5, height)
    }
    for (let y = 0; y <= height; y += gridSize) {
      staticCtx.moveTo(0, y + 0.5)
      staticCtx.lineTo(width, y + 0.5)
    }
    staticCtx.stroke()

    // Tanda silang kecil (+) di tiap perpotongan seperti pola jahit
    staticCtx.setLineDash([])
    staticCtx.strokeStyle = 'rgba(251, 113, 133, 0.22)'
    staticCtx.beginPath()
    for (let x = 0; x <= width; x += gridSize) {
      for (let y = 0; y <= height; y += gridSize) {
        staticCtx.moveTo(x - 3, y + 0.5)
        staticCtx.lineTo(x + 4, y + 0.5)
        staticCtx.moveTo(x + 0.5, y - 3)
        staticCtx.lineTo(x + 0.5, y + 4)
      }
    }
    staticCtx.stroke()
    staticCtx.restore()
  }

  // Membuat satu garis jahitan aktif yang bergerak meluncur
  const createStitch = (randomStart = false) => {
    const isHorizontal = Math.random() > 0.4
    const dir = Math.random() > 0.5 ? 1 : -1
    const length = 110 + Math.random() * 140
    const speed = 1.6 + Math.random() * 2.0

    if (isHorizontal) {
      const row = Math.floor(Math.random() * Math.max(1, rows))
      const startPos = randomStart
        ? Math.random() * width
        : (dir === 1 ? -length - Math.random() * 120 : width + length + Math.random() * 120)
      return {
        isHorizontal: true,
        linePos: row * gridSize,
        pos: startPos,
        dir,
        length,
        speed,
        isPink: Math.random() > 0.5
      }
    } else {
      const col = Math.floor(Math.random() * Math.max(1, cols))
      const startPos = randomStart
        ? Math.random() * height
        : (dir === 1 ? -length - Math.random() * 120 : height + length + Math.random() * 120)
      return {
        isHorizontal: false,
        linePos: col * gridSize,
        pos: startPos,
        dir,
        length,
        speed,
        isPink: Math.random() > 0.5
      }
    }
  }

  const initElements = () => {
    const isMobile = width < 768
    cols = Math.ceil(width / gridSize) + 1
    rows = Math.ceil(height / gridSize) + 1

    const stitchCount = isMobile ? 8 : Math.min(20, Math.max(10, Math.floor(width / 70)))
    stitches = Array.from({ length: stitchCount }, () => createStitch(true))

    const threadCount = isMobile ? 12 : Math.min(30, Math.max(14, Math.floor(width / 45)))
    threads = Array.from({ length: threadCount }, () => ({
      x: Math.random() * width,
      y: Math.random() * height,
      r: 0.9 + Math.random() * 1.3,
      alpha: 0.14 + Math.random() * 0.25,
      vy: -0.15 - Math.random() * 0.25,
      vx: (Math.random() - 0.5) * 0.2
    }))
  }

  const render = () => {
    if (!isVisible) {
      animationFrameId = null
      return
    }

    ctx.clearRect(0, 0, width, height)

    // 1. Tempel pola kain & tanda jahit statis
    ctx.drawImage(staticPatternCanvas, 0, 0, width, height)

    // 2. Partikel halus melayang
    for (let i = 0; i < threads.length; i++) {
      const p = threads[i]
      p.x += p.vx
      p.y += p.vy
      if (p.y < -5) p.y = height + 5
      if (p.x < -5) p.x = width + 5
      if (p.x > width + 5) p.x = -5

      ctx.fillStyle = `rgba(253, 164, 175, ${p.alpha})`
      ctx.fillRect(p.x, p.y, p.r * 1.6, p.r * 1.6)
    }

    // 3. Animasi benang jahit putus-putus (stitch) yang meluncur
    ctx.save()
    ctx.lineCap = 'round'
    ctx.setLineDash([9, 7]) // Pola jahitan putus-putus

    for (let i = 0; i < stitches.length; i++) {
      const s = stitches[i]
      s.pos += s.speed * s.dir

      const head = s.pos
      const tail = s.pos - s.length * s.dir
      const baseRGB = s.isPink ? '236, 72, 153' : '244, 63, 94'

      const x1 = s.isHorizontal ? tail : s.linePos + 0.5
      const y1 = s.isHorizontal ? s.linePos + 0.5 : tail
      const x2 = s.isHorizontal ? head : s.linePos + 0.5
      const y2 = s.isHorizontal ? s.linePos + 0.5 : head

      // Lapis luar (efek glow ringan tanpa shadowBlur)
      const glowGrad = ctx.createLinearGradient(x1, y1, x2, y2)
      glowGrad.addColorStop(0, `rgba(${baseRGB}, 0)`)
      glowGrad.addColorStop(1, `rgba(${baseRGB}, 0.28)`)
      ctx.strokeStyle = glowGrad
      ctx.lineWidth = 5
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()

      // Lapis inti benang jahit
      const coreGrad = ctx.createLinearGradient(x1, y1, x2, y2)
      coreGrad.addColorStop(0, `rgba(${baseRGB}, 0)`)
      coreGrad.addColorStop(0.75, `rgba(${baseRGB}, 0.85)`)
      coreGrad.addColorStop(1, 'rgba(255, 228, 230, 0.95)')
      ctx.strokeStyle = coreGrad
      ctx.lineWidth = 2
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()

      // Titik ujung jarum terang di kepala jahitan
      ctx.fillStyle = 'rgba(255, 241, 242, 0.95)'
      ctx.beginPath()
      ctx.arc(x2, y2, 2, 0, Math.PI * 2)
      ctx.fill()

      const limit = s.isHorizontal ? width : height
      if ((s.dir === 1 && tail > limit + 40) || (s.dir === -1 && tail < -40)) {
        stitches[i] = createStitch(false)
      }
    }
    ctx.restore()

    animationFrameId = requestAnimationFrame(render)
  }

  const startLoop = () => {
    if (!animationFrameId && isVisible) {
      animationFrameId = requestAnimationFrame(render)
    }
  }

  const resizeCanvas = () => {
    const rect = section.getBoundingClientRect()
    width = rect.width
    height = rect.height
    if (!width || !height) return

    const dpr = width < 768 ? 1 : Math.min(window.devicePixelRatio || 1, 2)
    canvas.width = width * dpr
    canvas.height = height * dpr
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0)

    renderStaticPattern(dpr)
    initElements()
  }

  resizeCanvas()

  intersectionObserver = new IntersectionObserver(
    (entries) => {
      isVisible = entries[0]?.isIntersecting ?? false
      if (isVisible) {
        startLoop()
      } else if (animationFrameId) {
        cancelAnimationFrame(animationFrameId)
        animationFrameId = null
      }
    },
    { threshold: 0.01 }
  )
  intersectionObserver.observe(section)

  resizeObserver = new ResizeObserver(() => resizeCanvas())
  resizeObserver.observe(section)
})

onUnmounted(() => {
  if (animationFrameId) cancelAnimationFrame(animationFrameId)
  if (resizeObserver) resizeObserver.disconnect()
  if (intersectionObserver) intersectionObserver.disconnect()
})
</script>