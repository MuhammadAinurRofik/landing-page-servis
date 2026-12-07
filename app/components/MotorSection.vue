<template>
  <div 
    id="motor" 
    ref="sectionRef"
    @mousemove="handleMouseMove" 
    @mouseleave="handleMouseLeave"
    class="relative overflow-hidden w-full border-t border-zinc-800/80 bg-black h-screen flex flex-col justify-center"
  >
    
    <!-- LATAR BELAKANG: GLOW ORANYE + CANVAS (GRID + SOROTAN CAHAYA + GIR MEMANTUL) -->
    <div class="absolute inset-0 pointer-events-none z-0 overflow-hidden select-none">
      <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,rgba(249,115,22,0.18),rgba(0,0,0,0)_70%)]"></div>

      <!-- Satu canvas untuk grid & gir sekaligus (jauh lebih ringan daripada 20 elemen DOM SVG) -->
      <canvas ref="canvasRef" class="w-full h-full block"></canvas>

      <div class="absolute inset-x-0 top-0 h-24 bg-gradient-to-b from-black to-transparent"></div>
      <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-black to-transparent"></div>
    </div>

    <!-- PEMBUNGKUS KONTEN UTAMA -->
    <div class="relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 lg:py-8 h-full flex flex-col justify-center">

      <!-- HEADER UTAMA + DESKRIPSI -->
      <div class="text-center max-w-3xl mx-auto mb-6 lg:mb-6 mt-14 lg:mt-24 shrink-0">
        <h2 class="text-3xl sm:text-4xl font-black tracking-tight mb-2 text-white">
          Layanan <span class="text-transparent bg-clip-text bg-gradient-to-r from-orange-500 to-amber-400"> Perbaikan Motor</span>
        </h2>
        <p class="text-slate-300 text-xs sm:text-sm lg:text-base font-light leading-relaxed max-w-2xl mx-auto">
          Perawatan menyeluruh mulai dari servis rutin, turun mesin, kelistrikan injeksi, hingga kaki-kaki yang ditangani mekanik berpengalaman dengan alat presisi.
        </p>
      </div>

      <!-- KONTEN UTAMA -->
      <div class="w-full lg:flex-1 min-h-0 flex flex-col justify-center items-center">
        
        <div class="w-full grid grid-cols-2 lg:grid-cols-12 gap-x-3 gap-y-2 lg:gap-8 items-center h-auto lg:h-full lg:max-h-[68vh]">
          
          <!-- MOBILE SAJA: GAMBAR MOTOR DI ATAS -->
          <div class="col-span-2 flex lg:hidden justify-center items-center h-[19vh] my-8 w-full shrink-0 relative">
            <div class="absolute inset-0 bg-orange-500/10 rounded-full blur-2xl"></div>
            <img 
                :src="services[0].image" 
                alt="Motorcycle" 
                class="h-full w-auto object-contain relative z-10"
            />
          </div>

          <!-- KOLOM KIRI: KARTU LAYANAN 1 & 2 (backdrop-blur hanya aktif di desktop lg:) -->
          <div class="col-span-1 lg:col-span-3 flex flex-col gap-2.5 lg:gap-16 justify-center lg:items-end w-full h-auto lg:h-full">
              
              <!-- Kartu 1 -->
              <div class="relative w-full bg-zinc-900/90 lg:bg-zinc-900/65 lg:backdrop-blur-sm border border-zinc-700/50 p-3 lg:p-5 rounded-xl border-l-2 lg:border-l-0 lg:border-r-2 lg:border-r-orange-500 border-l-orange-500 hover:bg-zinc-800/80 transition-colors text-left lg:text-right group shadow-lg">
                  <div class="hidden lg:flex absolute top-1/2 -right-24 w-24 items-center opacity-40 group-hover:opacity-100 transition-opacity">
                      <div class="h-[2px] bg-orange-500 flex-grow shadow-[0_0_8px_#f97316]"></div>
                      <div class="w-2.5 h-2.5 rounded-full bg-orange-400 border-[3px] border-black shadow-[0_0_10px_#f97316]"></div>
                  </div>
                  
                  <div class="text-slate-400 text-[9px] lg:text-xs font-mono uppercase tracking-widest mb-1">{{ services[0].badge }}</div>
                  <div class="text-orange-400 font-bold text-sm lg:text-lg leading-tight mb-1 lg:mb-2 line-clamp-1">{{ services[0].title }}</div>
                  <div class="text-slate-300 text-[10px] lg:text-xs leading-snug font-light line-clamp-3 lg:line-clamp-4">{{ services[0].desc }}</div>
              </div>

              <!-- Kartu 2 -->
              <div class="relative w-full bg-zinc-900/90 lg:bg-zinc-900/65 lg:backdrop-blur-sm border border-zinc-700/50 p-3 lg:p-5 rounded-xl border-l-2 lg:border-l-0 lg:border-r-2 lg:border-r-orange-500 border-l-orange-500 hover:bg-zinc-800/80 transition-colors text-left lg:text-right group shadow-lg">
                  <div class="hidden lg:flex absolute top-1/2 -right-24 w-24 items-center opacity-40 group-hover:opacity-100 transition-opacity">
                      <div class="h-[2px] bg-orange-500 flex-grow shadow-[0_0_8px_#f97316]"></div>
                      <div class="w-2.5 h-2.5 rounded-full bg-orange-400 border-[3px] border-black shadow-[0_0_10px_#f97316]"></div>
                  </div>

                  <div class="text-slate-400 text-[9px] lg:text-xs font-mono uppercase tracking-widest mb-1">{{ services[1].badge }}</div>
                  <div class="text-orange-400 font-bold text-sm lg:text-lg leading-tight mb-1 lg:mb-2 line-clamp-1">{{ services[1].title }}</div>
                  <div class="text-slate-300 text-[10px] lg:text-xs leading-snug font-light line-clamp-3 lg:line-clamp-4">{{ services[1].desc }}</div>
              </div>

          </div>

          <!-- KOLOM TENGAH: GAMBAR MOTOR (Hanya Desktop) -->
          <div class="hidden lg:flex lg:col-span-6 justify-center items-center h-full relative shrink-0">
             <div class="absolute inset-0 bg-orange-500/10 rounded-full blur-[80px]"></div>
             <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-64 h-64 border border-zinc-700/30 rounded-full animate-[spin_20s_linear_infinite]"></div>
             <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-80 h-80 border border-zinc-700/20 rounded-full border-dashed animate-[spin_30s_linear_infinite_reverse]"></div>
             
             <img 
                :src="services[0].image" 
                alt="Motorcycle" 
                class="w-full max-h-[56vh] object-contain filter contrast-110 drop-shadow-[0_25px_35px_rgba(0,0,0,0.9)] relative z-10 hover:scale-105 transition-transform duration-700"
            />
          </div>

          <!-- KOLOM KANAN: KARTU LAYANAN 3 & 4 -->
          <div class="col-span-1 lg:col-span-3 flex flex-col gap-2.5 lg:gap-16 justify-center lg:items-start w-full h-auto lg:h-full">
              
              <!-- Kartu 3 -->
              <div class="relative w-full bg-zinc-900/90 lg:bg-zinc-900/65 lg:backdrop-blur-sm border border-zinc-700/50 p-3 lg:p-5 rounded-xl border-l-2 border-l-orange-500 hover:bg-zinc-800/80 transition-colors text-left group shadow-lg">
                  <div class="hidden lg:flex absolute top-1/2 -left-24 w-24 items-center opacity-40 group-hover:opacity-100 transition-opacity">
                      <div class="w-2.5 h-2.5 rounded-full bg-orange-400 border-[3px] border-black shadow-[0_0_10px_#f97316]"></div>
                      <div class="h-[2px] bg-orange-500 flex-grow shadow-[0_0_8px_#f97316]"></div>
                  </div>
                  
                  <div class="text-slate-400 text-[9px] lg:text-xs font-mono uppercase tracking-widest mb-1">{{ services[2].badge }}</div>
                  <div class="text-orange-400 font-bold text-sm lg:text-lg leading-tight mb-1 lg:mb-2 line-clamp-1">{{ services[2].title }}</div>
                  <div class="text-slate-300 text-[10px] lg:text-xs leading-snug font-light line-clamp-3 lg:line-clamp-4">{{ services[2].desc }}</div>
              </div>

              <!-- Kartu 4 -->
              <div class="relative w-full bg-zinc-900/90 lg:bg-zinc-900/65 lg:backdrop-blur-sm border border-zinc-700/50 p-3 lg:p-5 rounded-xl border-l-2 border-l-orange-500 hover:bg-zinc-800/80 transition-colors text-left group shadow-lg">
                  <div class="hidden lg:flex absolute top-1/2 -left-24 w-24 items-center opacity-40 group-hover:opacity-100 transition-opacity">
                      <div class="w-2.5 h-2.5 rounded-full bg-orange-400 border-[3px] border-black shadow-[0_0_10px_#f97316]"></div>
                      <div class="h-[2px] bg-orange-500 flex-grow shadow-[0_0_8px_#f97316]"></div>
                  </div>

                  <div class="text-slate-400 text-[9px] lg:text-xs font-mono uppercase tracking-widest mb-1">{{ services[3].badge }}</div>
                  <div class="text-orange-400 font-bold text-sm lg:text-lg leading-tight mb-1 lg:mb-2 line-clamp-1">{{ services[3].title }}</div>
                  <div class="text-slate-300 text-[10px] lg:text-xs leading-snug font-light line-clamp-3 lg:line-clamp-4">{{ services[3].desc }}</div>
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

const services = [
  {
    title: "Tune-Up & Servis Berkala",
    badge: "Populer",
    desc: "Pembersihan karburator/injector, pengecekan busi, filter udara, serta setelan CVT dan rantai untuk performa tarikan mesin yang responsif.",
    image: "/images/motor.png",
  },
  {
    title: "Turun Mesin (Overhaul)",
    badge: "Spesialis",
    desc: "Solusi tuntas untuk masalah mesin ngebul, kompresor bocor, penggantian seher/piston, korter blok, hingga restorasi jeroan mesin total.",
  },
  {
    title: "Kelistrikan & Injeksi (ECU)",
    badge: "Komputerisasi",
    desc: "Diagnosis menggunakan scanner injeksi komputer, perbaikan jalur kabel bodi, pengisian aki, kiprok, dinamo starter, hingga setel ECU.",
  },
  {
    title: "Tambal Ban & Kaki-Kaki",
    badge: "Cepat & Rapi",
    desc: "Layanan tambal ban tubeless/biasa, pres velg, ganti lahar/bearing roda, setel rem cakram, dan pengecekan suspensi/shockbreaker.",
  }
]

const baseGears = [
  { x: 5,  y: 10, sizePx: 48, vx:  0.9, vy:  0.7, rotSpeed:  0.022 },
  { x: 22, y: 8,  sizePx: 64, vx: -0.8, vy:  0.9, rotSpeed: -0.026 },
  { x: 42, y: 12, sizePx: 40, vx:  1.1, vy: -0.8, rotSpeed:  0.032 },
  { x: 65, y: 10, sizePx: 56, vx: -0.7, vy: -0.9, rotSpeed: -0.020 },
  { x: 88, y: 14, sizePx: 48, vx:  0.8, vy:  1.0, rotSpeed:  0.035 },

  { x: 12, y: 40, sizePx: 68, vx: -0.6, vy: -0.7, rotSpeed: -0.028 },
  { x: 30, y: 45, sizePx: 40, vx:  1.0, vy: -1.1, rotSpeed:  0.025 },
  { x: 55, y: 38, sizePx: 56, vx: -1.0, vy:  0.8, rotSpeed: -0.030 },
  { x: 78, y: 42, sizePx: 64, vx:  0.7, vy:  0.9, rotSpeed:  0.027 },
  { x: 92, y: 50, sizePx: 48, vx: -0.8, vy:  0.7, rotSpeed: -0.034 },

  { x: 8,  y: 75, sizePx: 56, vx:  0.8, vy: -0.9, rotSpeed:  0.024 },
  { x: 25, y: 82, sizePx: 48, vx: -0.9, vy:  0.7, rotSpeed: -0.027 },
  { x: 45, y: 78, sizePx: 72, vx:  0.7, vy:  0.8, rotSpeed:  0.018 },
  { x: 62, y: 85, sizePx: 40, vx: -0.9, vy: -0.8, rotSpeed: -0.036 },
  { x: 85, y: 80, sizePx: 64, vx:  1.0, vy: -0.6, rotSpeed:  0.030 },

  { x: 18, y: 25, sizePx: 40, vx:  0.7, vy:  0.9, rotSpeed:  0.033 },
  { x: 38, y: 60, sizePx: 48, vx: -0.8, vy: -1.0, rotSpeed: -0.028 },
  { x: 58, y: 62, sizePx: 64, vx:  0.9, vy:  0.6, rotSpeed:  0.025 },
  { x: 72, y: 28, sizePx: 48, vx: -0.9, vy:  1.0, rotSpeed: -0.032 },
  { x: 95, y: 22, sizePx: 56, vx:  0.8, vy: -0.7, rotSpeed:  0.029 },
]

let animationFrameId = null
let resizeObserver = null
let intersectionObserver = null
let isVisible = true
let mouseX = -1000
let mouseY = -1000

const handleMouseMove = (e) => {
  const rect = e.currentTarget.getBoundingClientRect()
  mouseX = e.clientX - rect.left
  mouseY = e.clientY - rect.top
}

const handleMouseLeave = () => {
  mouseX = -1000
  mouseY = -1000
}

// Render ikon gir 1 kali saja ke offscreen canvas (termasuk glow-nya)
const createGearSprite = () => {
  const sprite = document.createElement('canvas')
  const size = 112
  const pad = 16
  sprite.width = size
  sprite.height = size
  const sctx = sprite.getContext('2d')

  const scale = (size - pad * 2) / 24
  sctx.translate(pad, pad)
  sctx.scale(scale, scale)

  sctx.strokeStyle = 'rgba(249, 115, 22, 0.45)'
  sctx.lineWidth = 2.5
  sctx.lineCap = 'round'
  sctx.lineJoin = 'round'
  sctx.shadowColor = 'rgba(249, 115, 22, 0.4)'
  sctx.shadowBlur = 8

  const outerPath = new Path2D('M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z')
  const innerPath = new Path2D('M15 12a3 3 0 11-6 0 3 3 0 016 0z')

  sctx.stroke(outerPath)
  sctx.stroke(innerPath)
  return sprite
}

onMounted(() => {
  const canvas = canvasRef.value
  const section = sectionRef.value
  if (!canvas || !section) return

  const ctx = canvas.getContext('2d')
  const gearSprite = createGearSprite()
  const staticGridCanvas = document.createElement('canvas')
  const staticGridCtx = staticGridCanvas.getContext('2d')

  const gridSize = 52
  let width = 0
  let height = 0
  let cols = 0
  let rows = 0
  let beams = []
  let glowCells = []
  let particles = []
  let gears = []
  let isMobile = false

  const createBeam = (randomStart = false) => {
    const isHorizontal = Math.random() > 0.45
    const dir = Math.random() > 0.5 ? 1 : -1
    const length = 85 + Math.random() * 120
    const speed = 1.8 + Math.random() * 2.2

    if (isHorizontal) {
      const row = Math.floor(Math.random() * Math.max(1, rows))
      const startPos = randomStart
        ? Math.random() * width
        : (dir === 1 ? -length - Math.random() * 150 : width + length + Math.random() * 150)
      return { isHorizontal: true, linePos: row * gridSize, pos: startPos, dir, length, speed, isAmber: Math.random() > 0.5 }
    } else {
      const col = Math.floor(Math.random() * Math.max(1, cols))
      const startPos = randomStart
        ? Math.random() * height
        : (dir === 1 ? -length - Math.random() * 150 : height + length + Math.random() * 150)
      return { isHorizontal: false, linePos: col * gridSize, pos: startPos, dir, length, speed, isAmber: Math.random() > 0.5 }
    }
  }

  const createGlowCell = () => ({
    col: Math.floor(Math.random() * Math.max(1, cols)),
    row: Math.floor(Math.random() * Math.max(1, rows)),
    phase: Math.random() * Math.PI * 2,
    speed: 0.015 + Math.random() * 0.02,
    maxAlpha: 0.04 + Math.random() * 0.05
  })

  // Gambar garis kotak-kotak statis 1 kali saja saat resize (bukan tiap frame)
  const renderStaticGrid = (dpr) => {
    staticGridCanvas.width = width * dpr
    staticGridCanvas.height = height * dpr
    staticGridCtx.setTransform(dpr, 0, 0, dpr, 0, 0)
    staticGridCtx.clearRect(0, 0, width, height)

    staticGridCtx.strokeStyle = 'rgba(249, 115, 22, 0.13)'
    staticGridCtx.lineWidth = 1
    staticGridCtx.beginPath()
    for (let x = 0; x <= width; x += gridSize) {
      staticGridCtx.moveTo(x + 0.5, 0)
      staticGridCtx.lineTo(x + 0.5, height)
    }
    for (let y = 0; y <= height; y += gridSize) {
      staticGridCtx.moveTo(0, y + 0.5)
      staticGridCtx.lineTo(width, y + 0.5)
    }
    staticGridCtx.stroke()

    staticGridCtx.fillStyle = 'rgba(251, 146, 60, 0.22)'
    for (let x = 0; x <= width; x += gridSize) {
      for (let y = 0; y <= height; y += gridSize) {
        staticGridCtx.fillRect(x - 0.5, y - 0.5, 2, 2)
      }
    }
  }

  const initElements = () => {
    isMobile = width < 768
    cols = Math.ceil(width / gridSize) + 1
    rows = Math.ceil(height / gridSize) + 1

    const beamCount = isMobile ? 8 : Math.min(22, Math.max(12, Math.floor(width / 65)))
    beams = Array.from({ length: beamCount }, () => createBeam(true))

    const cellCount = isMobile ? 4 : Math.min(10, Math.max(5, Math.floor(width / 140)))
    glowCells = Array.from({ length: cellCount }, () => createGlowCell())

    const particleCount = isMobile ? 12 : Math.min(32, Math.max(16, Math.floor(width / 45)))
    particles = Array.from({ length: particleCount }, () => ({
      x: Math.random() * width,
      y: Math.random() * height,
      r: 0.8 + Math.random() * 1.3,
      alpha: 0.12 + Math.random() * 0.22,
      vy: -0.15 - Math.random() * 0.25,
      vx: (Math.random() - 0.5) * 0.15
    }))

    // Mobile: 10 gir ukuran 0.8x agar lega & ringan; Desktop: 20 gir penuh
    const sourceGears = isMobile ? baseGears.slice(0, 10) : baseGears
    const sizeScale = isMobile ? 0.8 : 1

    gears = sourceGears.map((g) => {
      const sizePx = Math.round(g.sizePx * sizeScale)
      const radius = sizePx / 2
      return {
        sizePx,
        radius,
        mass: radius * radius,
        px: Math.max(radius, Math.min(width - radius, (g.x / 100) * width)),
        py: Math.max(radius, Math.min(height - radius, (g.y / 100) * height)),
        vx: g.vx,
        vy: g.vy,
        rotSpeed: g.rotSpeed,
        rotation: Math.random() * Math.PI * 2
      }
    })

    // Pisahkan posisi awal jika ada yang terlalu berdekatan
    for (let pass = 0; pass < 6; pass++) {
      for (let i = 0; i < gears.length; i++) {
        for (let j = i + 1; j < gears.length; j++) {
          const a = gears[i]
          const b = gears[j]
          let dx = b.px - a.px
          let dy = b.py - a.py
          let dist = Math.hypot(dx, dy)
          const minDist = a.radius + b.radius + 6
          if (dist < minDist) {
            if (dist === 0) { dx = 1; dy = 0; dist = 1 }
            const push = (minDist - dist) / 2
            a.px -= (dx / dist) * push
            a.py -= (dy / dist) * push
            b.px += (dx / dist) * push
            b.py += (dy / dist) * push
          }
        }
      }
    }
  }

  const updateAndDrawGears = () => {
    const repelRadius = 140
    const minSpeed = 0.55
    const maxSpeed = 2.4
    const collisionGap = 4

    // 1. Update posisi & pantulan dinding
    for (let i = 0; i < gears.length; i++) {
      const g = gears[i]

      if (!isMobile && mouseX > -500) {
        const mdx = g.px - mouseX
        const mdy = g.py - mouseY
        const mDist = Math.hypot(mdx, mdy)
        if (mDist < repelRadius && mDist > 0) {
          const force = (1 - mDist / repelRadius) * 0.85
          g.vx += (mdx / mDist) * force
          g.vy += (mdy / mDist) * force
        }
      }

      const speed = Math.hypot(g.vx, g.vy)
      if (speed > maxSpeed) {
        g.vx *= 0.95
        g.vy *= 0.95
      } else if (speed < minSpeed && speed > 0.001) {
        g.vx *= 1.02
        g.vy *= 1.02
      }

      g.px += g.vx
      g.py += g.vy
      g.rotation += g.rotSpeed

      if (g.px < g.radius) { g.px = g.radius; g.vx = Math.abs(g.vx) }
      else if (g.px > width - g.radius) { g.px = width - g.radius; g.vx = -Math.abs(g.vx) }

      if (g.py < g.radius) { g.py = g.radius; g.vy = Math.abs(g.vy) }
      else if (g.py > height - g.radius) { g.py = height - g.radius; g.vy = -Math.abs(g.vy) }
    }

    // 2. Deteksi tumbukan & pantulan antar gir
    for (let i = 0; i < gears.length; i++) {
      for (let j = i + 1; j < gears.length; j++) {
        const a = gears[i]
        const b = gears[j]
        let dx = b.px - a.px
        let dy = b.py - a.py
        let dist = Math.hypot(dx, dy)
        const minDist = a.radius + b.radius + collisionGap

        if (dist < minDist) {
          if (dist === 0) { dx = 1; dy = 0; dist = 1 }
          const nx = dx / dist
          const ny = dy / dist
          const overlap = minDist - dist

          const totalMass = a.mass + b.mass
          a.px -= nx * overlap * (b.mass / totalMass)
          a.py -= ny * overlap * (b.mass / totalMass)
          b.px += nx * overlap * (a.mass / totalMass)
          b.py += ny * overlap * (a.mass / totalMass)

          const velAlongNormal = (b.vx - a.vx) * nx + (b.vy - a.vy) * ny
          if (velAlongNormal < 0) {
            const impulse = (-1.95 * velAlongNormal) / (1 / a.mass + 1 / b.mass)
            a.vx -= (impulse * nx) / a.mass
            a.vy -= (impulse * ny) / a.mass
            b.vx += (impulse * nx) / b.mass
            b.vy += (impulse * ny) / b.mass
          }
        }
      }
    }

    // 3. Gambar semua gir memakai sprite (sangat ringan di GPU)
    for (let i = 0; i < gears.length; i++) {
      const g = gears[i]
      g.px = Math.max(g.radius, Math.min(width - g.radius, g.px))
      g.py = Math.max(g.radius, Math.min(height - g.radius, g.py))

      const drawSize = g.sizePx * 1.35 // kompensasi padding glow sprite
      ctx.save()
      ctx.translate(g.px, g.py)
      ctx.rotate(g.rotation)
      ctx.drawImage(gearSprite, -drawSize / 2, -drawSize / 2, drawSize, drawSize)
      ctx.restore()
    }
  }

  const animate = () => {
    if (!isVisible) {
      animationFrameId = null
      return
    }

    ctx.clearRect(0, 0, width, height)

    // 1. Kotak menyala lembut
    for (let i = 0; i < glowCells.length; i++) {
      const cell = glowCells[i]
      cell.phase += cell.speed
      const alpha = (Math.sin(cell.phase) * 0.5 + 0.5) * cell.maxAlpha
      ctx.fillStyle = `rgba(249, 115, 22, ${alpha.toFixed(3)})`
      ctx.fillRect(cell.col * gridSize + 1, cell.row * gridSize + 1, gridSize - 2, gridSize - 2)
      if (cell.phase > Math.PI * 3.5) {
        glowCells[i] = createGlowCell()
        glowCells[i].phase = -Math.PI / 2
      }
    }

    // 2. Tempel hasil pre-render grid statis (1 operasi gambar saja)
    ctx.drawImage(staticGridCanvas, 0, 0, width, height)

    // 3. Partikel halus
    for (let i = 0; i < particles.length; i++) {
      const p = particles[i]
      p.x += p.vx
      p.y += p.vy
      if (p.y < -5) p.y = height + 5
      if (p.x < -5) p.x = width + 5
      if (p.x > width + 5) p.x = -5
      ctx.fillStyle = `rgba(253, 186, 116, ${p.alpha})`
      ctx.fillRect(p.x, p.y, p.r * 1.6, p.r * 1.6)
    }

    // 4. Sorotan cahaya oranye (tanpa shadowBlur, diganti 2 lapis garis agar 60fps di HP)
    ctx.lineCap = 'round'
    for (let i = 0; i < beams.length; i++) {
      const b = beams[i]
      b.pos += b.speed * b.dir

      const head = b.pos
      const tail = b.pos - b.length * b.dir
      const baseRGB = b.isAmber ? '251, 191, 36' : '249, 115, 22'

      const x1 = b.isHorizontal ? tail : b.linePos + 0.5
      const y1 = b.isHorizontal ? b.linePos + 0.5 : tail
      const x2 = b.isHorizontal ? head : b.linePos + 0.5
      const y2 = b.isHorizontal ? b.linePos + 0.5 : head

      // Lapis luar (efek glow ringan)
      const glowGrad = ctx.createLinearGradient(x1, y1, x2, y2)
      glowGrad.addColorStop(0, `rgba(${baseRGB}, 0)`)
      glowGrad.addColorStop(1, `rgba(${baseRGB}, 0.25)`)
      ctx.strokeStyle = glowGrad
      ctx.lineWidth = 5
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()

      // Lapis inti terang
      const coreGrad = ctx.createLinearGradient(x1, y1, x2, y2)
      coreGrad.addColorStop(0, `rgba(${baseRGB}, 0)`)
      coreGrad.addColorStop(0.75, `rgba(${baseRGB}, 0.7)`)
      coreGrad.addColorStop(1, 'rgba(255, 247, 237, 0.95)')
      ctx.strokeStyle = coreGrad
      ctx.lineWidth = 1.8
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()

      const limit = b.isHorizontal ? width : height
      if ((b.dir === 1 && tail > limit + 40) || (b.dir === -1 && tail < -40)) {
        beams[i] = createBeam(false)
      }
    }

    // 5. Gir memantul
    updateAndDrawGears()

    animationFrameId = requestAnimationFrame(animate)
  }

  const startLoop = () => {
    if (!animationFrameId && isVisible) {
      animationFrameId = requestAnimationFrame(animate)
    }
  }

  const resizeCanvas = () => {
    const rect = section.getBoundingClientRect()
    width = rect.width
    height = rect.height
    if (!width || !height) return

    // Mobile pakai DPR 1 agar jumlah piksel yang dirender tidak membengkak 4x-9x
    const dpr = width < 768 ? 1 : Math.min(window.devicePixelRatio || 1, 2)
    canvas.width = width * dpr
    canvas.height = height * dpr
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0)

    renderStaticGrid(dpr)
    initElements()
  }

  resizeCanvas()

  // Otomatis pause saat section sedang tidak terlihat di layar
  intersectionObserver = new IntersectionObserver(
    (entries) => {
      isVisible = entries[0]?.isIntersecting ?? true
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

  startLoop()
})

onUnmounted(() => {
  if (animationFrameId) cancelAnimationFrame(animationFrameId)
  if (resizeObserver) resizeObserver.disconnect()
  if (intersectionObserver) intersectionObserver.disconnect()
})
</script>