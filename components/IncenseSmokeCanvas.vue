<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const props = withDefaults(defineProps<{
  intensity?: 'hero' | 'subtle'
}>(), {
  intensity: 'hero',
})

const canvasRef = ref<HTMLCanvasElement | null>(null)

interface SmokePuff {
  x: number
  y: number
  vx: number
  vy: number
  radius: number
  maxRadius: number
  alpha: number
  life: number
  maxLife: number
  phase: number
  swayAmp: number
  swayFreq: number
  hue: 'warm' | 'cool' | 'gold'
}

interface Ember {
  x: number
  y: number
  vx: number
  vy: number
  size: number
  life: number
  maxLife: number
  phase: number
}

let rafId = 0
let observer: IntersectionObserver | null = null
let resizeObserver: ResizeObserver | null = null
let isVisible = true
let isReducedMotion = false
let isLightSubtle = false
let smokeSpriteWarm: HTMLCanvasElement | null = null
let smokeSpriteCool: HTMLCanvasElement | null = null
let smokeSpriteGold: HTMLCanvasElement | null = null
let smokeSpriteInk: HTMLCanvasElement | null = null

const createSoftSprite = (stops: Array<[number, string]>) => {
  const off = document.createElement('canvas')
  off.width = 128
  off.height = 128
  const octx = off.getContext('2d')
  if (!octx) return off
  const grad = octx.createRadialGradient(64, 64, 4, 64, 64, 64)
  for (const [offset, color] of stops) {
    grad.addColorStop(offset, color)
  }
  octx.fillStyle = grad
  octx.fillRect(0, 0, 128, 128)
  return off
}

onMounted(() => {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d', { alpha: true })
  if (!ctx) return

  const mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  isReducedMotion = mediaQuery.matches

  const schemeQuery = window.matchMedia('(prefers-color-scheme: light)')
  const syncColorScheme = () => {
    isLightSubtle = props.intensity === 'subtle' && schemeQuery.matches
  }
  syncColorScheme()
  schemeQuery.addEventListener?.('change', syncColorScheme)

  smokeSpriteWarm = createSoftSprite([
    [0, 'rgba(248, 232, 204, 0.34)'],
    [0.35, 'rgba(232, 206, 168, 0.16)'],
    [0.7, 'rgba(212, 168, 110, 0.05)'],
    [1, 'rgba(212, 168, 110, 0)'],
  ])
  smokeSpriteCool = createSoftSprite([
    [0, 'rgba(235, 228, 220, 0.28)'],
    [0.4, 'rgba(205, 194, 182, 0.12)'],
    [0.75, 'rgba(175, 160, 148, 0.03)'],
    [1, 'rgba(175, 160, 148, 0)'],
  ])
  smokeSpriteGold = createSoftSprite([
    [0, 'rgba(255, 214, 130, 0.26)'],
    [0.4, 'rgba(222, 152, 68, 0.10)'],
    [1, 'rgba(222, 152, 68, 0)'],
  ])
  smokeSpriteInk = createSoftSprite([
    [0, 'rgba(138, 102, 74, 0.18)'],
    [0.45, 'rgba(158, 120, 88, 0.08)'],
    [1, 'rgba(158, 120, 88, 0)'],
  ])

  let width = 0
  let height = 0
  let dpr = 1
  let isMobile = window.innerWidth < 768

  const puffs: SmokePuff[] = []
  const embers: Ember[] = []

  const spawnSources = () => {
    if (isMobile) {
      return [
        { x: width * 0.28, y: height * 0.92 },
        { x: width * 0.68, y: height * 0.88 },
      ]
    }
    return props.intensity === 'hero'
      ? [
          { x: width * 0.62, y: height * 0.96 },
          { x: width * 0.78, y: height * 0.92 },
          { x: width * 0.44, y: height * 1.02 },
        ]
      : [
          { x: width * 0.22, y: height * 0.98 },
          { x: width * 0.80, y: height * 0.98 },
        ]
  }

  const createPuff = (prewarm = false): SmokePuff => {
    const sources = spawnSources()
    const src = sources[Math.floor(Math.random() * sources.length)] ?? { x: width * 0.62, y: height * 0.96 }
    const maxLife = 280 + Math.random() * 240
    const life = prewarm ? Math.random() * maxLife : 0
    const baseRadius = isMobile ? 46 + Math.random() * 38 : 68 + Math.random() * 64
    const maxRadius = baseRadius * (2.6 + Math.random() * 1.3)
    const hueRoll = Math.random()
    const hue: SmokePuff['hue'] = hueRoll > 0.72 ? 'gold' : hueRoll > 0.32 ? 'warm' : 'cool'

    const vy = -(0.38 + Math.random() * 0.45) * (isMobile ? 0.85 : 1)
    const y = src.y + vy * life
    const x = src.x + (Math.random() - 0.5) * 44

    return {
      x,
      y,
      vx: (Math.random() - 0.5) * 0.18,
      vy,
      radius: baseRadius,
      maxRadius,
      alpha: props.intensity === 'hero' ? (0.48 + Math.random() * 0.34) : (0.28 + Math.random() * 0.2),
      life,
      maxLife,
      phase: Math.random() * Math.PI * 2,
      swayAmp: 0.22 + Math.random() * 0.42,
      swayFreq: 0.008 + Math.random() * 0.012,
      hue,
    }
  }

  const createEmber = (prewarm = false): Ember => {
    const maxLife = 150 + Math.random() * 190
    const life = prewarm ? Math.random() * maxLife : 0
    const startX = isMobile
      ? width * (0.15 + Math.random() * 0.75)
      : width * (0.38 + Math.random() * 0.56)
    const startY = height * (0.72 + Math.random() * 0.32)
    const vy = -(0.55 + Math.random() * 1.05)

    return {
      x: startX,
      y: startY + vy * life,
      vx: (Math.random() - 0.5) * 0.35,
      vy,
      size: 1.1 + Math.random() * 2.1,
      life,
      maxLife,
      phase: Math.random() * Math.PI * 2,
    }
  }

  const resize = () => {
    const rect = canvas.getBoundingClientRect()
    width = Math.max(rect.width, 320)
    height = Math.max(rect.height, 260)
    isMobile = window.innerWidth < 768
    dpr = Math.min(window.devicePixelRatio || 1, isMobile ? 1.25 : 1.5)
    canvas.width = Math.floor(width * dpr)
    canvas.height = Math.floor(height * dpr)
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0)

    const targetPuffs = props.intensity === 'hero'
      ? (isMobile ? 20 : 34)
      : (isMobile ? 10 : 18)
    const targetEmbers = props.intensity === 'hero'
      ? (isMobile ? 16 : 30)
      : (isMobile ? 8 : 14)

    puffs.length = 0
    embers.length = 0
    for (let i = 0; i < targetPuffs; i++) puffs.push(createPuff(true))
    for (let i = 0; i < targetEmbers; i++) embers.push(createEmber(true))
  }

  const drawRibbonPlumes = (time: number) => {
    // Draw delicate curling incense ribbons (篆烟)
    const plumeCount = isMobile ? 2 : 3
    ctx.save()
    ctx.globalCompositeOperation = isLightSubtle ? 'multiply' : 'screen'
    for (let p = 0; p < plumeCount; p++) {
      const baseX = isMobile
        ? width * (0.32 + p * 0.38)
        : width * (0.56 + p * 0.14)
      const baseY = height * 0.96
      const segments = 22
      const plumeHeight = height * (0.72 + p * 0.08)

      ctx.beginPath()
      for (let i = 0; i <= segments; i++) {
        const t = i / segments
        const wave = Math.sin(t * 5.2 - time * 0.0011 + p * 2.1) * (18 + t * 52)
          + Math.cos(t * 2.8 - time * 0.0007 + p) * (10 + t * 24)
        const px = baseX + wave
        const py = baseY - t * plumeHeight
        if (i === 0) ctx.moveTo(px, py)
        else ctx.lineTo(px, py)
      }

      const grad = ctx.createLinearGradient(baseX, baseY, baseX, baseY - plumeHeight)
      if (isLightSubtle) {
        grad.addColorStop(0, 'rgba(138, 102, 74, 0)')
        grad.addColorStop(0.22, 'rgba(138, 102, 74, 0.10)')
        grad.addColorStop(0.6, 'rgba(158, 120, 88, 0.06)')
        grad.addColorStop(1, 'rgba(158, 120, 88, 0)')
      } else {
        const baseAlpha = props.intensity === 'hero' ? 0.16 : 0.09
        grad.addColorStop(0, 'rgba(244, 214, 140, 0)')
        grad.addColorStop(0.18, `rgba(244, 214, 140, ${baseAlpha})`)
        grad.addColorStop(0.55, `rgba(238, 224, 206, ${baseAlpha * 0.72})`)
        grad.addColorStop(1, 'rgba(238, 224, 206, 0)')
      }

      ctx.strokeStyle = grad
      ctx.lineWidth = isMobile ? 22 + p * 8 : 34 + p * 12
      ctx.lineCap = 'round'
      ctx.filter = isMobile ? 'blur(12px)' : 'blur(18px)'
      ctx.stroke()
    }
    ctx.filter = 'none'
    ctx.restore()
  }

  const renderFrame = (time: number) => {
    if (!isVisible) {
      rafId = 0
      return
    }

    ctx.clearRect(0, 0, width, height)

    // 1. Curling incense ribbons
    drawRibbonPlumes(time)

    // 2. Volumetric smoke puffs
    ctx.save()
    ctx.globalCompositeOperation = isLightSubtle ? 'source-over' : 'screen'
    for (let i = 0; i < puffs.length; i++) {
      const p = puffs[i]
      if (!p) continue
      p.life += 1
      if (p.life >= p.maxLife || p.y < -p.maxRadius) {
        puffs[i] = createPuff(false)
        continue
      }

      const progress = p.life / p.maxLife
      const sway = Math.sin(p.life * p.swayFreq + p.phase) * p.swayAmp
      p.x += p.vx + sway
      p.y += p.vy * (1 - progress * 0.25)

      const curRadius = p.radius + (p.maxRadius - p.radius) * Math.pow(progress, 0.72)
      const fadeIn = Math.min(progress / 0.16, 1)
      const fadeOut = Math.pow(1 - progress, 1.35)
      const alpha = p.alpha * fadeIn * fadeOut

      const sprite = isLightSubtle
        ? smokeSpriteInk
        : p.hue === 'gold'
          ? smokeSpriteGold
          : p.hue === 'warm'
            ? smokeSpriteWarm
            : smokeSpriteCool

      if (sprite && alpha > 0.005) {
        ctx.globalAlpha = alpha
        ctx.drawImage(sprite, p.x - curRadius, p.y - curRadius, curRadius * 2, curRadius * 2)
      }
    }
    ctx.restore()

    // 3. Rising golden embers (香火金星)
    if (!isLightSubtle) {
      ctx.save()
      ctx.globalCompositeOperation = 'lighter'
      for (let i = 0; i < embers.length; i++) {
        const e = embers[i]
        if (!e) continue
        e.life += 1
        if (e.life >= e.maxLife || e.y < -12) {
          embers[i] = createEmber(false)
          continue
        }

        const progress = e.life / e.maxLife
        e.x += e.vx + Math.sin(e.life * 0.045 + e.phase) * 0.32
        e.y += e.vy

        const twinkle = 0.55 + 0.45 * Math.sin(e.life * 0.14 + e.phase)
        const alpha = Math.sin(progress * Math.PI) * twinkle * 0.85

        ctx.globalAlpha = alpha
        ctx.fillStyle = '#f8d98c'
        ctx.beginPath()
        ctx.arc(e.x, e.y, e.size, 0, Math.PI * 2)
        ctx.fill()

        ctx.globalAlpha = alpha * 0.35
        ctx.fillStyle = '#e67e22'
        ctx.beginPath()
        ctx.arc(e.x, e.y, e.size * 2.8, 0, Math.PI * 2)
        ctx.fill()
      }
      ctx.restore()
    }

    if (!isReducedMotion) {
      rafId = requestAnimationFrame(renderFrame)
    }
  }

  resize()

  if (isReducedMotion) {
    renderFrame(1200)
  } else {
    rafId = requestAnimationFrame(renderFrame)
  }

  observer = new IntersectionObserver((entries) => {
    const visibleNow = entries[0]?.isIntersecting ?? true
    isVisible = visibleNow
    if (visibleNow && !isReducedMotion && !rafId) {
      rafId = requestAnimationFrame(renderFrame)
    }
  }, { threshold: 0.02 })
  observer.observe(canvas)

  resizeObserver = new ResizeObserver(() => {
    resize()
    if (isReducedMotion) renderFrame(1200)
  })
  resizeObserver.observe(canvas)

  onBeforeUnmount(() => {
    if (rafId) cancelAnimationFrame(rafId)
    observer?.disconnect()
    resizeObserver?.disconnect()
    schemeQuery.removeEventListener?.('change', syncColorScheme)
  })
})
</script>

<template>
  <canvas
    ref="canvasRef"
    class="incense-smoke-canvas"
    :class="`is-${intensity}`"
    aria-hidden="true"
  />
</template>

<style scoped>
.incense-smoke-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 2;
  will-change: transform;
}
</style>
