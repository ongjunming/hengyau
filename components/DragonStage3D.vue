<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { ArrowUpRight, BookOpen, ChevronLeft, ChevronRight } from '@lucide/vue'

export interface StageProductItem {
  originalIndex: number
  no: string
  name: string
  en: string
  type: string
  text: string
  image: string
  thumb: string
  alt: string
}

const props = defineProps<{
  items: StageProductItem[]
  locale: 'zh' | 'en'
  whatsappUrl: string
}>()

const emit = defineEmits<{
  (e: 'open-product', originalIndex: number): void
  (e: 'view-all'): void
}>()

const activeIndex = ref(0)
const dragOffsetX = ref(0)
let pointerStartX = 0
let pointerStartY = 0
let isDragging = false
let dragLockedAxis: 'x' | 'y' | null = null

watch(() => props.items.length, (len) => {
  if (activeIndex.value >= len) activeIndex.value = 0
})

const safeIndex = (index: number) => {
  const len = props.items.length
  if (!len) return 0
  return ((index % len) + len) % len
}

const step = (delta: number) => {
  if (!props.items.length) return
  activeIndex.value = safeIndex(activeIndex.value + delta)
}

const selectCard = (index: number, originalIndex: number) => {
  if (index === activeIndex.value) {
    emit('open-product', originalIndex)
    return
  }
  activeIndex.value = index
}

const getOffset = (index: number) => {
  const len = props.items.length
  if (!len) return 0
  let diff = index - activeIndex.value
  if (diff > len / 2) diff -= len
  if (diff < -len / 2) diff += len
  return diff
}

const getCardStyle = (index: number) => {
  const offset = getOffset(index)
  const abs = Math.abs(offset)

  if (abs > 2) {
    return {
      opacity: 0,
      pointerEvents: 'none' as const,
      zIndex: 0,
      transform: `translate3d(${offset > 0 ? 110 : -110}%, 0, -420px) rotateY(${offset > 0 ? -42 : 42}deg) scale(0.68)`,
    }
  }

  const dragShift = isDragging ? dragOffsetX.value * 0.25 : 0
  const tx = offset * 62 + dragShift
  const tz = abs === 0 ? 0 : abs === 1 ? -150 : -290
  const ry = offset * -24
  const scale = abs === 0 ? 1 : abs === 1 ? 0.84 : 0.72
  const opacity = abs === 0 ? 1 : abs === 1 ? 0.78 : 0.36

  return {
    opacity,
    zIndex: 10 - abs,
    transform: `translate3d(${tx}%, 0, ${tz}px) rotateY(${ry}deg) scale(${scale})`,
  }
}

const isNumericNo = (no: string) => /^\d+$/.test(no)

const activeItem = computed(() => props.items[activeIndex.value] ?? props.items[0])

const onTouchStart = (e: TouchEvent) => {
  const touch = e.touches[0]
  if (e.touches.length !== 1 || !touch) return
  pointerStartX = touch.clientX
  pointerStartY = touch.clientY
  isDragging = true
  dragLockedAxis = null
  dragOffsetX.value = 0
}

const onTouchMove = (e: TouchEvent) => {
  const touch = e.touches[0]
  if (!isDragging || e.touches.length !== 1 || !touch) return
  const dx = touch.clientX - pointerStartX
  const dy = touch.clientY - pointerStartY

  if (!dragLockedAxis) {
    if (Math.abs(dx) > 10 || Math.abs(dy) > 10) {
      dragLockedAxis = Math.abs(dx) > Math.abs(dy) ? 'x' : 'y'
    }
  }

  if (dragLockedAxis === 'x') {
    e.preventDefault()
    dragOffsetX.value = Math.max(-120, Math.min(120, dx))
  }
}

const onTouchEnd = () => {
  if (!isDragging) return
  if (dragLockedAxis === 'x' && Math.abs(dragOffsetX.value) > 36) {
    step(dragOffsetX.value < 0 ? 1 : -1)
  }
  isDragging = false
  dragLockedAxis = null
  dragOffsetX.value = 0
}
</script>

<template>
  <div
    class="stage3d-shell"
    tabindex="0"
    :aria-label="locale === 'zh' ? '3D 龙香立体展台，可左右切换' : '3D Dragon Incense Showcase, swipe or use arrows'"
    @keydown.left.prevent="step(-1)"
    @keydown.right.prevent="step(1)"
  >
    <div
      class="stage3d-viewport"
      @touchstart.passive="onTouchStart"
      @touchmove="onTouchMove"
      @touchend="onTouchEnd"
      @touchcancel="onTouchEnd"
    >
      <div class="stage3d-pedestal-glow" aria-hidden="true" />

      <div class="stage3d-track">
        <article
          v-for="(item, index) in items"
          :key="item.name"
          class="stage3d-card"
          :class="{ 'is-active': index === activeIndex }"
          :style="getCardStyle(index)"
        >
          <button
            type="button"
            class="stage3d-card-btn"
            :aria-label="index === activeIndex
              ? (locale === 'zh' ? `查看 ${item.name} 完整规格` : `View ${item.name} details`)
              : (locale === 'zh' ? `切换至 ${item.name}` : `Focus ${item.name}`)"
            @click="selectCard(index, item.originalIndex)"
          >
            <span class="stage3d-corner corner-tl" aria-hidden="true" />
            <span class="stage3d-corner corner-tr" aria-hidden="true" />
            <span class="stage3d-corner corner-bl" aria-hidden="true" />
            <span class="stage3d-corner corner-br" aria-hidden="true" />

            <div class="stage3d-media">
              <img
                :src="item.thumb"
                :alt="item.alt"
                width="640"
                height="800"
                loading="lazy"
                decoding="async"
              >
              <span class="stage3d-seal">
                <strong>{{ item.no }}</strong>
                <small v-if="isNumericNo(item.no)">{{ locale === 'zh' ? '尺' : 'FT' }}</small>
              </span>
              <span class="stage3d-sheen" aria-hidden="true" />
            </div>

            <div class="stage3d-card-foot">
              <small>{{ item.type }}</small>
              <h3>{{ item.name }}</h3>
            </div>
          </button>
        </article>
      </div>

      <button
        type="button"
        class="stage3d-nav stage3d-prev"
        :aria-label="locale === 'zh' ? '上一款龙香' : 'Previous incense'"
        @click="step(-1)"
      >
        <ChevronLeft :size="24" />
      </button>
      <button
        type="button"
        class="stage3d-nav stage3d-next"
        :aria-label="locale === 'zh' ? '下一款龙香' : 'Next incense'"
        @click="step(1)"
      >
        <ChevronRight :size="24" />
      </button>
    </div>

    <div v-if="activeItem" class="stage3d-caption">
      <p class="stage3d-desc">{{ activeItem.text }}</p>
      <div class="stage3d-actions">
        <button
          type="button"
          class="button button-gold"
          @click="emit('open-product', activeItem.originalIndex)"
        >
          <BookOpen :size="17" />
          {{ locale === 'zh' ? '细看规格与尺寸' : 'View Specifications' }}
        </button>
        <button
          type="button"
          class="button button-outline-gold"
          @click="emit('view-all')"
        >
          {{ locale === 'zh' ? '全部 12 款目录' : 'All 12 Offerings' }}
          <ArrowUpRight :size="17" />
        </button>
      </div>

      <div class="stage3d-dots" role="tablist" :aria-label="locale === 'zh' ? '选择香品' : 'Select offering'">
        <button
          v-for="(item, index) in items"
          :key="`dot-${item.name}`"
          type="button"
          role="tab"
          :aria-selected="index === activeIndex"
          :aria-label="item.name"
          class="stage3d-dot"
          :class="{ 'is-active': index === activeIndex }"
          @click="activeIndex = index"
        />
      </div>
    </div>
  </div>
</template>
