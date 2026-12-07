<template>
  <div 
    id="kopi" 
    ref="sectionRef"
    class="relative overflow-hidden w-full border-t border-zinc-800/80 bg-black pt-24 pb-20 lg:py-24"
  >
    <!-- LATAR BELAKANG: GLOW AMBER + CANVAS (GRID HANGAT, PARTIKEL AROMA & BIJI KOPI) -->
    <div class="absolute inset-0 pointer-events-none z-0 overflow-hidden select-none">
      <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,rgba(245,158,11,0.16),rgba(0,0,0,0)_70%)]"></div>

      <canvas ref="canvasRef" class="w-full h-full block"></canvas>

      <div class="absolute inset-x-0 top-0 h-24 bg-gradient-to-b from-black to-transparent"></div>
      <div class="absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-black to-transparent"></div>
    </div>

    <!-- KONTEN UTAMA -->
    <div class="relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Header -->
      <div class="text-center max-w-3xl mx-auto mb-10 lg:mb-14">
        <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full border border-amber-500/30 bg-amber-500/10 text-amber-400 font-mono text-[11px] sm:text-xs uppercase tracking-widest mb-4">
          Kopi Bubuk Pilihan
        </div>
        <h2 class="text-3xl sm:text-4xl font-black tracking-tight mb-3 text-white">
          Jual <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-400 to-orange-500">Kopi Bubuk</span>
        </h2>
        <p class="text-slate-300 text-sm sm:text-base font-light leading-relaxed max-w-2xl mx-auto">
          Sedia kopi bubuk murni dengan aroma khas dan cita rasa mantap, praktis untuk stok seduhan harian di rumah maupun dibawa pulang saat servis.
        </p>
      </div>

      <!-- Grid 3 Kartu Keunggulan Kopi -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 w-full">
        
        <!-- Card 1 -->
        <div class="bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 hover:border-amber-500/50 transition-colors p-6 sm:p-8 rounded-2xl shadow-xl">
          <div class="w-12 h-12 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400 mb-5">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18 8h1a4 4 0 010 8h-1M2 8h16v9a4 4 0 01-4 4H6a4 4 0 01-4-4V8zM6 1v3M10 1v3M14 1v3"/>
            </svg>
          </div>
          <h3 class="text-lg sm:text-xl font-bold text-white mb-2">Biji Kopi Murni</h3>
          <p class="text-slate-400 text-sm leading-relaxed">
            Diolah dari biji kopi pilihan tanpa campuran, menghasilkan rasa pekat dan aroma wangi saat diseduh.
          </p>
        </div>

        <!-- Card 2 -->
        <div class="bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 hover:border-amber-500/50 transition-colors p-6 sm:p-8 rounded-2xl shadow-xl">
          <div class="w-12 h-12 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400 mb-5">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
            </svg>
          </div>
          <h3 class="text-lg sm:text-xl font-bold text-white mb-2">Kemasan Higienis</h3>
          <p class="text-slate-400 text-sm leading-relaxed">
            Dikemas rapat dan rapi sehingga kesegaran serta aroma kopi bubuk tetap terjaga lebih lama.
          </p>
        </div>

        <!-- Card 3 -->
        <div class="bg-zinc-900/90 lg:bg-zinc-900/75 lg:backdrop-blur-sm border border-zinc-800 hover:border-amber-500/50 transition-colors p-6 sm:p-8 rounded-2xl shadow-xl">
          <div class="w-12 h-12 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400 mb-5">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"/>
            </svg>
          </div>
          <h3 class="text-lg sm:text-xl font-bold text-white mb-2">Tersedia di Tempat</h3>
          <p class="text-slate-400 text-sm leading-relaxed">
            Bisa langsung dibeli di workshop saat menunggu servis selesai atau dipesan terlebih dahulu.
          </p>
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

// Pre-render 1 gambar biji kopi ke offscreen canvas (termasuk efek glow-nya)
const createCoffeeBeanSprite = () => {
  const sprite = document.createElement('canvas')
  const size = 96
  sprite.width = size
  sprite.height = size
  const sctx = sprite.getContext('2d')

  const cx = size / 2
  const cy = size / 2

  sctx.save()
  sctx.translate(cx, cy)

  sctx.shadowColor = 'rgba(245, 158, 11, 0.45)'
  sctx.shadowBlur = 10

  // Badan biji kopi (oval)
  sctx.fillStyle = 'rgba(180, 83, 9, 0.28)'
  sctx.strokeStyle = 'rgba(245, 158, 11, 0.55)'
  sctx.lineWidth = 2.4
  sctx.beginPath()
  sctx.ellipse(0, 0, 17, 25, 0, 0, Math.PI * 2)
  sctx.fill()
  sctx.stroke()

  // Belahan tengah khas biji kopi (kurva S)
  sctx.shadowBlur = 0
  sctx.strokeStyle = 'rgba(251, 191, 36, 0.65)'
  sctx.lineWidth = 2.2
  sctx.lineCap = 'round'
  sctx.beginPath()
  sctx.moveTo(0, -22)
  sctx.bezierCurveTo(-7, -8, 7, 8, 0, 22)
  sctx.stroke()

  sctx.restore()
  return sprite
}

onMounted(() => {
  const canvas = canvasRef.value
  const section = sectionRef.value
  if (!canvas || !section) return

  const ctx = canvas.getContext('2d')
  const beanSprite = createCoffeeBeanSprite()
  const staticGridCanvas = document.createElement('canvas')
  const staticCtx = staticGridCanvas.getContext('2d')

  const gridSize = 54
  let width = 0
  let height = 0
  let cols = 0
  let rows = 0
  let beams = []
  let beans = []
  let particles = []

  const renderStaticGrid = (dpr) => {
    staticGridCanvas.width = width * dpr
    staticGridCanvas.height = height * dpr
    staticCtx.setTransform(dpr, 0, 0, dpr, 0, 0)
    staticCtx.clearRect(0, 0, width, height)

    staticCtx.strokeStyle = 'rgba(245, 158, 11, 0.09)'
    staticCtx.lineWidth = 1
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

    staticCtx.fillStyle = 'rgba(251, 191, 36, 0.18)'
    for (let x = 0; x <= width; x += gridSize) {
      for (let y = 0; y <= height; y += gridSize) {
        staticCtx.fillRect(x - 0.5, y - 0.5, 2, 2)
      }
    }
  }

  const createBeam = (randomStart = false) => {
    const isHorizontal = Math.random() > 0.5
    const dir = Math.random() > 0.5 ? 1 : -1
    const length = 85 + Math.random() * 110
    const speed = 1.4 + Math.random() * 1.8

    if (isHorizontal) {
      const row = Math.floor(Math.random() * Math.max(1, rows))
      const startPos = randomStart
        ? Math.random() * width
        : (dir === 1 ? -length - Math.random() * 120 : width + length + Math.random() * 120)
      return { isHorizontal: true, linePos: row * gridSize, pos: startPos, dir, length, speed }
    } else {
      const col = Math.floor(Math.random() * Math.max(1, cols))
      const startPos = randomStart
        ? Math.random() * height
        : (dir === 1 ? -length - Math.random() * 120 : height + length + Math.random() * 120)
      return { isHorizontal: false, linePos: col * gridSize, pos: startPos, dir, length, speed }
    }
  }

  const initElements = () => {
    const isMobile = width < 768
    cols = Math.ceil(width / gridSize) + 1
    rows = Math.ceil(height / gridSize) + 1

    const beamCount = isMobile ? 6 : Math.min(16, Math.max(8, Math.floor(width / 80)))
    beams = Array.from({ length: beamCount }, () => createBeam(true))

    // Jumlah biji kopi: 8 di mobile, 16 di desktop
    const beanCount = isMobile ? 8 : 16
    beans = Array.from({ length: beanCount }, () => {
      const size = (isMobile ? 28 : 34) + Math.random() * 20
      const radius = size / 2
      const angle = Math.random() * Math.PI * 2
      const speed = 0.5 + Math.random() * 0.65

      return {
        x: radius + Math.random() * Math.max(1, width - size),
        y: radius + Math.random() * Math.max(1, height - size),
        size,
        radius,
        mass: radius * radius,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed,
        rotation: Math.random() * Math.PI * 2,
        rotSpeed: (Math.random() > 0.5 ? 1 : -1) * (0.008 + Math.random() * 0.015),
        alpha: 0.45 + Math.random() * 0.4
      }
    })

    // Pisahkan posisi awal agar tidak ada biji kopi yang lahir bertumpuk
    for (let pass = 0; pass < 8; pass++) {
      for (let i = 0; i < beans.length; i++) {
        for (let j = i + 1; j < beans.length; j++) {
          const a = beans[i]
          const b = beans[j]
          let dx = b.x - a.x
          let dy = b.y - a.y
          let dist = Math.hypot(dx, dy)
          const minDist = a.radius + b.radius + 8

          if (dist < minDist) {
            if (dist === 0) { dx = 1; dy = 0; dist = 1 }
            const push = (minDist - dist) / 2
            a.x -= (dx / dist) * push
            a.y -= (dy / dist) * push
            b.x += (dx / dist) * push
            b.y += (dy / dist) * push
          }
        }
      }
    }

    const particleCount = isMobile ? 12 : Math.min(28, Math.max(14, Math.floor(width / 50)))
    particles = Array.from({ length: particleCount }, () => ({
      x: Math.random() * width,
      y: Math.random() * height,
      r: 0.8 + Math.random() * 1.4,
      alpha: 0.12 + Math.random() * 0.25,
      vy: -0.2 - Math.random() * 0.35,
      vx: (Math.random() - 0.5) * 0.15
    }))
  }

  const updateAndDrawBeans = () => {
    const minSpeed = 0.4
    const maxSpeed = 1.4
    const collisionGap = 6 // Jarak minimal antar pinggiran biji kopi

    // 1. Update posisi & pantulan dinding layar
    for (let i = 0; i < beans.length; i++) {
      const b = beans[i]

      const speed = Math.hypot(b.vx, b.vy)
      if (speed > maxSpeed) {
        b.vx *= 0.96
        b.vy *= 0.96
      } else if (speed < minSpeed && speed > 0.001) {
        b.vx *= 1.02
        b.vy *= 1.02
      }

      b.x += b.vx
      b.y += b.vy
      b.rotation += b.rotSpeed

      if (b.x < b.radius) { b.x = b.radius; b.vx = Math.abs(b.vx) }
      else if (b.x > width - b.radius) { b.x = width - b.radius; b.vx = -Math.abs(b.vx) }

      if (b.y < b.radius) { b.y = b.radius; b.vy = Math.abs(b.vy) }
      else if (b.y > height - b.radius) { b.y = height - b.radius; b.vy = -Math.abs(b.vy) }
    }

    // 2. Deteksi tumbukan antar biji kopi & pantulan elastis
    for (let i = 0; i < beans.length; i++) {
      for (let j = i + 1; j < beans.length; j++) {
        const a = beans[i]
        const b = beans[j]

        let dx = b.x - a.x
        let dy = b.y - a.y
        let dist = Math.hypot(dx, dy)
        const minDist = a.radius + b.radius + collisionGap

        if (dist < minDist) {
          if (dist === 0) { dx = 1; dy = 0; dist = 1 }
          const nx = dx / dist
          const ny = dy / dist
          const overlap = minDist - dist

          // Pisahkan posisi seketika agar tidak bertumpuk
          const totalMass = a.mass + b.mass
          a.x -= nx * overlap * (b.mass / totalMass)
          a.y -= ny * overlap * (b.mass / totalMass)
          b.x += nx * overlap * (a.mass / totalMass)
          b.y += ny * overlap * (a.mass / totalMass)

          // Pantulkan arah gerak
          const velAlongNormal = (b.vx - a.vx) * nx + (b.vy - a.vy) * ny
          if (velAlongNormal < 0) {
            const impulse = (-1.9 * velAlongNormal) / (1 / a.mass + 1 / b.mass)
            a.vx -= (impulse * nx) / a.mass
            a.vy -= (impulse * ny) / a.mass
            b.vx += (impulse * nx) / b.mass
            b.vy += (impulse * ny) / b.mass
          }
        }
      }
    }

    // 3. Gambar semua biji kopi
    for (let i = 0; i < beans.length; i++) {
      const bean = beans[i]
      bean.x = Math.max(bean.radius, Math.min(width - bean.radius, bean.x))
      bean.y = Math.max(bean.radius, Math.min(height - bean.radius, bean.y))

      ctx.save()
      ctx.globalAlpha = bean.alpha
      ctx.translate(bean.x, bean.y)
      ctx.rotate(bean.rotation)
      const drawSize = bean.size * 1.4
      ctx.drawImage(beanSprite, -drawSize / 2, -drawSize / 2, drawSize, drawSize)
      ctx.restore()
    }
  }

  const render = () => {
    if (!isVisible) {
      animationFrameId = null
      return
    }

    ctx.clearRect(0, 0, width, height)

    // 1. Tempel pola grid statis
    ctx.drawImage(staticGridCanvas, 0, 0, width, height)

    // 2. Partikel aroma hangat naik ke atas
    for (let i = 0; i < particles.length; i++) {
      const p = particles[i]
      p.x += p.vx
      p.y += p.vy
      if (p.y < -5) { p.y = height + 5; p.x = Math.random() * width }
      if (p.x < -5) p.x = width + 5
      if (p.x > width + 5) p.x = -5

      ctx.fillStyle = `rgba(253, 230, 138, ${p.alpha})`
      ctx.fillRect(p.x, p.y, p.r * 1.6, p.r * 1.6)
    }

    // 3. Sorotan cahaya amber di garis grid
    ctx.lineCap = 'round'
    for (let i = 0; i < beams.length; i++) {
      const b = beams[i]
      b.pos += b.speed * b.dir

      const head = b.pos
      const tail = b.pos - b.length * b.dir
      const x1 = b.isHorizontal ? tail : b.linePos + 0.5
      const y1 = b.isHorizontal ? b.linePos + 0.5 : tail
      const x2 = b.isHorizontal ? head : b.linePos + 0.5
      const y2 = b.isHorizontal ? b.linePos + 0.5 : head

      const glowGrad = ctx.createLinearGradient(x1, y1, x2, y2)
      glowGrad.addColorStop(0, 'rgba(245, 158, 11, 0)')
      glowGrad.addColorStop(1, 'rgba(245, 158, 11, 0.2)')
      ctx.strokeStyle = glowGrad
      ctx.lineWidth = 4.5
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()

      const coreGrad = ctx.createLinearGradient(x1, y1, x2, y2)
      coreGrad.addColorStop(0, 'rgba(245, 158, 11, 0)')
      coreGrad.addColorStop(0.75, 'rgba(251, 191, 36, 0.7)')
      coreGrad.addColorStop(1, 'rgba(254, 243, 199, 0.9)')
      ctx.strokeStyle = coreGrad
      ctx.lineWidth = 1.6
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()

      const limit = b.isHorizontal ? width : height
      if ((b.dir === 1 && tail > limit + 40) || (b.dir === -1 && tail < -40)) {
        beams[i] = createBeam(false)
      }
    }

    // 4. Biji kopi bergerak & memantul tanpa bertumpuk
    updateAndDrawBeans()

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

    renderStaticGrid(dpr)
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