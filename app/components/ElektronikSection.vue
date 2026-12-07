<template>
  <div 
    id="elektronik" 
    ref="sectionRef"
    class="relative overflow-hidden w-full border-t border-zinc-800/80 bg-black py-20"
  >
    <!-- LATAR BELAKANG: GLOW BIRU HALUS + ANIMASI CIRCUIT BOARD -->
    <div class="absolute inset-0 pointer-events-none z-0 overflow-hidden select-none">
      <!-- Nuansa cahaya biru redup di bagian atas seperti pada referensi -->
      <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,rgba(29,78,216,0.22),rgba(0,0,0,0)_70%)]"></div>
      
      <!-- Canvas Animasi Jalur Sirkuit & Aliran Cahaya -->
      <canvas ref="canvasRef" class="w-full h-full block"></canvas>

      <!-- Gradasi halus atas & bawah agar menyatu dengan section lain yang berlatar hitam -->
      <div class="absolute inset-x-0 top-0 h-24 bg-gradient-to-b from-black to-transparent"></div>
      <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-black to-transparent"></div>
    </div>

    <!-- KONTEN UTAMA (Berada di lapisan depan z-10) -->
    <div class="relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-12 pb-6">
      
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-14 items-center">
        
        <!-- KOLOM KIRI: KOLASE 2 FOTO + BADGE PENGALAMAN -->
        <div class="lg:col-span-6 relative pb-12 sm:pb-16 pt-4">
          
          <!-- Dekorasi Titik-Titik (Dot Pattern) di Pojok Kiri Bawah -->
          <div 
            class="absolute bottom-2 left-0 w-28 h-28 opacity-40 pointer-events-none"
            style="background-image: radial-gradient(#22d3ee 1.5px, transparent 1.5px); background-size: 12px 12px;"
          ></div>

          <!-- Lencana Melayang (Floating Badge) di Atas -->
          <div class="absolute top-0 left-[38%] sm:left-[44%] z-20 bg-gradient-to-r from-cyan-500 to-blue-600 text-white px-5 py-2.5 rounded-full border-4 border-black shadow-[0_0_25px_rgba(6,182,212,0.4)] flex items-center gap-2.5">
            <span class="text-2xl sm:text-3xl font-black leading-none">10+</span>
            <span class="text-[10px] sm:text-xs font-medium leading-tight text-cyan-50">
              Tahun <br /> Pengalaman
            </span>
          </div>

          <!-- Foto Utama (Kiri Atas) -->
          <div class="relative z-10 w-[82%] sm:w-[78%] aspect-[4/3] sm:aspect-square rounded-[2rem] overflow-hidden border border-zinc-800 shadow-2xl bg-zinc-900">
            <!-- Ganti src dengan foto teknisi/servis motherboard Anda -->
            <img 
              src="/images/elektronik-1.jpg" 
              alt="Servis Motherboard Elektronik" 
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
            />
          </div>

          <!-- Foto Kedua Bertumpuk Bentuk Kapsul/Oval (Kanan Bawah) -->
          <div class="absolute bottom-0 right-0 z-20 w-[46%] sm:w-[44%] aspect-[3/4] rounded-[2.5rem] sm:rounded-[3.5rem] overflow-hidden border-[6px] sm:border-[8px] border-black shadow-2xl bg-zinc-900">
            <!-- Ganti src dengan foto detail solder/komponen Anda -->
            <img 
              src="/images/elektronik-2.jpg" 
              alt="Detail Penyolderan IC" 
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
            />
          </div>

        </div>

        <!-- KOLOM KANAN: JUDUL, DESKRIPSI, KARTU FITUR & TOMBOL -->
        <div class="lg:col-span-6 flex flex-col items-start text-left">

          <!-- Judul Utama -->
          <h2 class="text-3xl sm:text-4xl lg:text-5xl font-black tracking-tight mb-4 text-white leading-[1.15]">
            Layanan Perbaikan <br />
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">Alat Elektronik</span>
          </h2>

          <!-- Deskripsi Singkat -->
          <p class="text-slate-300 text-sm sm:text-base font-light leading-relaxed mb-7">
            Diagnosis presisi tinggi untuk perbaikan motherboard, sirkuit daya, panel LED/LCD, dan peralatan elektronik rumah tangga maupun profesional.
          </p>

          <!-- Kotak Daftar Layanan (Tersusun Vertikal dengan Pembatas Halus) -->
          <div class="w-full bg-zinc-900/75 backdrop-blur-md border border-zinc-800 rounded-2xl divide-y divide-zinc-800/80 shadow-xl mb-8">
            
            <!-- Item 1 -->
            <div class="p-4 sm:p-5 flex items-start gap-4 hover:bg-zinc-800/40 transition-colors rounded-t-2xl">
              <div class="w-12 h-12 rounded-full bg-cyan-500/15 border border-cyan-500/40 flex items-center justify-center text-cyan-400 shrink-0 shadow-[0_0_15px_rgba(6,182,212,0.2)]">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                </svg>
              </div>
              <div>
                <h3 class="text-base sm:text-lg font-bold text-white mb-1">Perbaikan TV & Panel Layar</h3>
                <p class="text-slate-400 text-xs sm:text-sm leading-relaxed">
                  Solusi tuntas masalah TV LED/Smart TV tidak ada gambar, mati total, garis layar, atau kerusakan backlight.
                </p>
              </div>
            </div>

            <!-- Item 2 -->
            <div class="p-4 sm:p-5 flex items-start gap-4 hover:bg-zinc-800/40 transition-colors">
              <div class="w-12 h-12 rounded-full bg-cyan-500/15 border border-cyan-500/40 flex items-center justify-center text-cyan-400 shrink-0 shadow-[0_0_15px_rgba(6,182,212,0.2)]">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"/>
                </svg>
              </div>
              <div>
                <h3 class="text-base sm:text-lg font-bold text-white mb-1">Servis Motherboard & IC</h3>
                <p class="text-slate-400 text-xs sm:text-sm leading-relaxed">
                  Penyolderan komponen mikrokontroler, penggantian chipset, dan perbaikan jalur sirkuit cetak (PCB) presisi.
                </p>
              </div>
            </div>

            <!-- Item 3 -->
            <div class="p-4 sm:p-5 flex items-start gap-4 hover:bg-zinc-800/40 transition-colors rounded-b-2xl">
              <div class="w-12 h-12 rounded-full bg-cyan-500/15 border border-cyan-500/40 flex items-center justify-center text-cyan-400 shrink-0 shadow-[0_0_15px_rgba(6,182,212,0.2)]">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                </svg>
              </div>
              <div>
                <h3 class="text-base sm:text-lg font-bold text-white mb-1">Power Supply & Inverter</h3>
                <p class="text-slate-400 text-xs sm:text-sm leading-relaxed">
                  Penanganan masalah kelistrikan internal, korsleting adaptor, lonjakan tegangan, dan catu daya rusak.
                </p>
              </div>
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
  const staticCircuitCanvas = document.createElement('canvas')
  const staticCircuitCtx = staticCircuitCanvas.getContext('2d')

  let width = 0
  let height = 0
  let paths = []
  let pulses = []
  let particles = []

  const generateCircuitData = (dpr) => {
    const isMobile = width < 768
    const grid = 48
    const cols = Math.ceil(width / grid) + 1
    const rows = Math.ceil(height / grid) + 1
    const pathCount = isMobile ? 16 : Math.min(44, Math.max(22, Math.floor(width / 34)))

    paths = []
    const dirs = [
      { x: 1, y: 0 },
      { x: 0, y: 1 },
      { x: -1, y: 0 },
      { x: 0, y: -1 }
    ]

    for (let i = 0; i < pathCount; i++) {
      let cx = Math.floor(Math.random() * cols) * grid
      let cy = Math.floor(Math.random() * rows) * grid
      const points = [{ x: cx, y: cy }]
      const segments = 4 + Math.floor(Math.random() * 4)
      let lastDirIndex = Math.floor(Math.random() * 4)

      for (let s = 0; s < segments; s++) {
        const dirIndex = (lastDirIndex + (Math.random() > 0.5 ? 1 : 3)) % 4
        const dir = dirs[dirIndex]
        const stepUnits = 1 + Math.floor(Math.random() * 4)

        if (Math.random() < 0.28) {
          cx += (Math.random() > 0.5 ? 1 : -1) * grid
          cy += (Math.random() > 0.5 ? 1 : -1) * grid
          points.push({ x: cx, y: cy })
        }

        cx = Math.max(-grid, Math.min(width + grid, cx + dir.x * stepUnits * grid))
        cy = Math.max(-grid, Math.min(height + grid, cy + dir.y * stepUnits * grid))
        points.push({ x: cx, y: cy })
        lastDirIndex = dirIndex
      }

      const cumLengths = [0]
      let totalLength = 0
      for (let p = 1; p < points.length; p++) {
        totalLength += Math.hypot(points[p].x - points[p - 1].x, points[p].y - points[p - 1].y)
        cumLengths.push(totalLength)
      }

      if (totalLength > 80) {
        paths.push({ points, cumLengths, totalLength })
      }
    }

    // Pre-render jalur sirkuit statis 1 kali saja
    staticCircuitCanvas.width = width * dpr
    staticCircuitCanvas.height = height * dpr
    staticCircuitCtx.setTransform(dpr, 0, 0, dpr, 0, 0)
    staticCircuitCtx.clearRect(0, 0, width, height)

    staticCircuitCtx.strokeStyle = 'rgba(59, 130, 246, 0.14)'
    staticCircuitCtx.lineWidth = 1
    staticCircuitCtx.lineJoin = 'round'
    for (const path of paths) {
      staticCircuitCtx.beginPath()
      staticCircuitCtx.moveTo(path.points[0].x, path.points[0].y)
      for (let i = 1; i < path.points.length; i++) {
        staticCircuitCtx.lineTo(path.points[i].x, path.points[i].y)
      }
      staticCircuitCtx.stroke()

      staticCircuitCtx.fillStyle = 'rgba(56, 189, 248, 0.22)'
      staticCircuitCtx.beginPath()
      staticCircuitCtx.arc(path.points[0].x, path.points[0].y, 2, 0, Math.PI * 2)
      staticCircuitCtx.fill()
    }

    const pulseCount = isMobile ? 9 : Math.min(26, Math.max(14, Math.floor(paths.length * 0.65)))
    pulses = Array.from({ length: pulseCount }, () => createPulse(true))

    const particleCount = isMobile ? 12 : Math.min(35, Math.max(18, Math.floor(width / 40)))
    particles = Array.from({ length: particleCount }, () => ({
      x: Math.random() * width,
      y: Math.random() * height,
      r: 0.8 + Math.random() * 1.3,
      alpha: 0.1 + Math.random() * 0.22,
      vy: -0.15 - Math.random() * 0.25,
      vx: (Math.random() - 0.5) * 0.15
    }))
  }

  const createPulse = (randomStart = false) => {
    const pathIndex = Math.floor(Math.random() * paths.length)
    const path = paths[pathIndex]
    const tailLength = 90 + Math.random() * 130
    return {
      pathIndex,
      progress: randomStart ? Math.random() * (path.totalLength + tailLength) : -Math.random() * 120,
      tailLength,
      speed: 2.0 + Math.random() * 2.5,
      reverse: Math.random() > 0.5,
      isBrightCyan: Math.random() > 0.45
    }
  }

  const getPointAtDistance = (path, d) => {
    const { points, cumLengths, totalLength } = path
    const clamped = Math.max(0, Math.min(totalLength, d))
    for (let i = 0; i < cumLengths.length - 1; i++) {
      const startL = cumLengths[i]
      const endL = cumLengths[i + 1]
      if (clamped >= startL && clamped <= endL) {
        const t = (clamped - startL) / (endL - startL || 1)
        return {
          x: points[i].x + (points[i + 1].x - points[i].x) * t,
          y: points[i].y + (points[i + 1].y - points[i].y) * t
        }
      }
    }
    return points[points.length - 1]
  }

  // Gambar aliran cahaya dengan 2 lapis garis (tanpa shadowBlur)
  const drawPulse = (pulse) => {
    const path = paths[pulse.pathIndex]
    if (!path) return

    const total = path.totalLength
    const rawHead = pulse.progress
    const rawTail = pulse.progress - pulse.tailLength

    const segStart = pulse.reverse ? total - rawHead : rawTail
    const segEnd = pulse.reverse ? total - rawTail : rawHead
    const clampedStart = Math.max(0, Math.min(total, segStart))
    const clampedEnd = Math.max(0, Math.min(total, segEnd))
    if (clampedEnd <= clampedStart) return

    const subPoints = [getPointAtDistance(path, clampedStart)]
    for (let i = 1; i < path.cumLengths.length - 1; i++) {
      const len = path.cumLengths[i]
      if (len > clampedStart && len < clampedEnd) subPoints.push(path.points[i])
    }
    subPoints.push(getPointAtDistance(path, clampedEnd))

    const startPt = pulse.reverse ? subPoints[subPoints.length - 1] : subPoints[0]
    const endPt = pulse.reverse ? subPoints[0] : subPoints[subPoints.length - 1]
    const baseRGB = pulse.isBrightCyan ? '56, 189, 248' : '96, 165, 250'

    ctx.lineCap = 'round'
    ctx.lineJoin = 'round'

    // Lapis glow luar (ringan)
    const glowGrad = ctx.createLinearGradient(startPt.x, startPt.y, endPt.x, endPt.y)
    glowGrad.addColorStop(0, `rgba(${baseRGB}, 0)`)
    glowGrad.addColorStop(1, `rgba(${baseRGB}, 0.25)`)
    ctx.strokeStyle = glowGrad
    ctx.lineWidth = 5
    ctx.beginPath()
    ctx.moveTo(subPoints[0].x, subPoints[0].y)
    for (let i = 1; i < subPoints.length; i++) ctx.lineTo(subPoints[i].x, subPoints[i].y)
    ctx.stroke()

    // Lapis inti terang
    const coreGrad = ctx.createLinearGradient(startPt.x, startPt.y, endPt.x, endPt.y)
    coreGrad.addColorStop(0, `rgba(${baseRGB}, 0)`)
    coreGrad.addColorStop(0.75, `rgba(${baseRGB}, 0.75)`)
    coreGrad.addColorStop(1, 'rgba(224, 242, 254, 0.95)')
    ctx.strokeStyle = coreGrad
    ctx.lineWidth = 1.8
    ctx.beginPath()
    ctx.moveTo(subPoints[0].x, subPoints[0].y)
    for (let i = 1; i < subPoints.length; i++) ctx.lineTo(subPoints[i].x, subPoints[i].y)
    ctx.stroke()
  }

  const render = () => {
    if (!isVisible) {
      animationFrameId = null
      return
    }

    ctx.clearRect(0, 0, width, height)

    for (let i = 0; i < particles.length; i++) {
      const p = particles[i]
      p.x += p.vx
      p.y += p.vy
      if (p.y < -5) p.y = height + 5
      if (p.x < -5) p.x = width + 5
      if (p.x > width + 5) p.x = -5
      ctx.fillStyle = `rgba(147, 197, 253, ${p.alpha})`
      ctx.fillRect(p.x, p.y, p.r * 1.6, p.r * 1.6)
    }

    ctx.drawImage(staticCircuitCanvas, 0, 0, width, height)

    for (let i = 0; i < pulses.length; i++) {
      const pulse = pulses[i]
      pulse.progress += pulse.speed
      drawPulse(pulse)
      const path = paths[pulse.pathIndex]
      if (path && pulse.progress - pulse.tailLength > path.totalLength) {
        pulses[i] = createPulse(false)
      }
    }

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

    generateCircuitData(dpr)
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