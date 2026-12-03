<!-- recall_nmf: the reminder before the rank knob. X is rebuilt as a product
     of two non-negative matrices, and r is the width of the join. The three
     matrices are the real ones: the factorisation is run here, and all four
     share one coordinate system, so a cell is the same size in each. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { nmfFactors, nmfToy, type Mat } from '../lib/c08'
import { BLUE, GREEN, GOLD, INK, MUTED, PURPLE, rgb } from '../lib/theme'

const P = 18
const N = 26
const GAP = 7
const r = ref(4)
const X: Mat = nmfToy(1, P, N, 4, 0.05)
const ones = new Float64Array(P * N).fill(1)

/** the same multiplicative updates the knob slide uses, so the two pictures
 *  tell the same story */
const fit = computed(() => nmfFactors(X, r.value, 250, 0, ones))
const err = computed(() => {
  const R = fit.value.R
  let s = 0
  for (let i = 0; i < X.v.length; i++) s += (X.v[i] - R[i]) ** 2
  return Math.sqrt(s / X.v.length)
})

function quantile(v: ArrayLike<number>, q: number) {
  const s = Array.from(v).sort((a, b) => a - b)
  return s[Math.min(s.length - 1, Math.floor(q * s.length))]
}
function tint(hex: string, t: number) {
  const n = parseInt(hex.slice(1), 16)
  const c: [number, number, number] = [(n >> 16) & 255, (n >> 8) & 255, n & 255]
  return rgb(c.map((v) => Math.round(255 + (v - 255) * t)) as [number, number, number])
}
/** one block of cells, placed in the shared grid */
function block(v: ArrayLike<number>, rows: number, cols: number, x0: number, y0: number, color: string) {
  const hi = quantile(v, 0.88) || 1
  const out: { x: number; y: number; fill: string }[] = []
  for (let i = 0; i < rows; i++)
    for (let j = 0; j < cols; j++)
      out.push({ x: x0 + j, y: y0 + i, fill: tint(color, Math.min(1, Math.max(0, v[i * cols + j] / hi))) })
  return out
}

const wx = computed(() => N + GAP)
const hx = computed(() => N + 2 * GAP + r.value)
const rx = computed(() => 2 * N + 3 * GAP + r.value)
const total = computed(() => 3 * N + 3 * GAP + r.value)
const hy = computed(() => (P - r.value) / 2)
const blocks = computed(() => [
  block(X.v, P, N, 0, 0, BLUE),
  block(fit.value.W, P, r.value, wx.value, 0, PURPLE),
  block(fit.value.H, r.value, N, hx.value, hy.value, GOLD),
  block(fit.value.R, P, N, rx.value, 0, GREEN),
])
</script>

<template>
  <div class="wrap">
    <div class="art">
      <svg :viewBox="`-1 -5 ${total + 2} ${P + 11}`" preserveAspectRatio="xMidYMid meet">
        <g v-for="(cells, k) in blocks" :key="k">
          <rect v-for="(c, i) in cells" :key="i" :x="c.x" :y="c.y" width="1" height="1" :fill="c.fill" />
        </g>
        <rect x="0" y="0" :width="N" :height="P" fill="none" :stroke="BLUE" stroke-width="0.3" />
        <rect :x="wx" y="0" :width="r" :height="P" fill="none" :stroke="PURPLE" stroke-width="0.3" />
        <rect :x="hx" :y="hy" :width="N" :height="r" fill="none" :stroke="GOLD" stroke-width="0.3" />
        <rect :x="rx" y="0" :width="N" :height="P" fill="none" :stroke="GREEN" stroke-width="0.3" />

        <text :x="N / 2" y="-1.6" text-anchor="middle" :fill="BLUE" :style="{ fontSize: '3.4px' }" font-style="italic">X</text>
        <text :x="wx + r / 2" y="-1.6" text-anchor="middle" :fill="PURPLE" :style="{ fontSize: '3.4px' }" font-style="italic">W</text>
        <text :x="hx + N / 2" :y="hy - 1.6" text-anchor="middle" :fill="GOLD" :style="{ fontSize: '3.4px' }" font-style="italic">H</text>
        <text :x="rx + N / 2" y="-1.6" text-anchor="middle" :fill="GREEN" :style="{ fontSize: '3.4px' }" font-style="italic">W H</text>

        <text :x="N + GAP / 2" :y="P / 2 + 1.4" text-anchor="middle" :fill="INK" :style="{ fontSize: '4px' }">≈</text>
        <text :x="wx + r + GAP / 2" :y="P / 2 + 1.2" text-anchor="middle" :fill="INK" :style="{ fontSize: '3.4px' }">×</text>
        <text :x="hx + N + GAP / 2" :y="P / 2 + 1.2" text-anchor="middle" :fill="INK" :style="{ fontSize: '3.4px' }">=</text>

        <text :x="N / 2" :y="P + 3.2" text-anchor="middle" :fill="MUTED" :style="{ fontSize: '2.3px' }">p × n — what we observed</text>
        <text :x="wx + r / 2" :y="P + 3.2" text-anchor="middle" :fill="MUTED" :style="{ fontSize: '2.3px' }">p × r</text>
        <text :x="wx + r / 2" :y="P + 6" text-anchor="middle" :fill="MUTED" :style="{ fontSize: '2.3px' }">the parts</text>
        <text :x="hx + N / 2" :y="hy + r + 3.2" text-anchor="middle" :fill="MUTED" :style="{ fontSize: '2.3px' }">r × n — the amounts</text>
        <text :x="rx + N / 2" :y="P + 3.2" text-anchor="middle" :fill="MUTED" :style="{ fontSize: '2.3px' }">what r parts can rebuild</text>
      </svg>
    </div>
    <p class="note">
      Every entry stays <b :style="{ color: GOLD }">≥ 0</b>, so a part can only
      be added, never subtracted — which is why the parts look like pieces of
      the thing itself. With <b :style="{ color: PURPLE }">r = {{ r }}</b> the
      rebuild is off by <b :style="{ color: GREEN }">{{ err.toFixed(3) }}</b>
      per entry, and r is the knob the next slide turns.
    </p>
    <div class="controls">
      <Knob v-model="r" :min="1" :max="10" :step="1" :digits="0" label="rank r" :color="PURPLE" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.art { min-height: 0; display: flex; align-items: center; justify-content: center; }
.art svg { width: 100%; height: 100%; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; }
</style>
