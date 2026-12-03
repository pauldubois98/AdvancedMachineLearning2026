<!-- recall_ridge: the reminder before the lambda knob. Left, least squares as
     the length of the residuals; right, what the penalty does to the
     coefficients as lambda grows. Both are refitted here. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { polyEval, polyFit, polyPoints, sinData, truthPoints } from '../lib/c08'
import { BLUE, GRID, INK, MUTED, PURPLE, RED } from '../lib/theme'

const M = 5
const data = sinData(12, 6, 0.25)
const fit = computed(() => polyFit(data.x, data.t, M))
/** one two-point series per residual: the red sticks */
const sticks = computed(() =>
  data.x.map((xi, i) => ({
    points: [[xi, data.t[i]], [xi, polyEval(fit.value, xi)]] as [number, number][],
    color: RED,
    width: 1.5,
  })),
)
const left = computed(() => [
  { points: truthPoints, color: MUTED, width: 1.3, dash: '6,4' },
  { points: polyPoints(fit.value), color: BLUE, width: 2.4 },
  ...sticks.value,
])
const dots = computed(() => data.x.map((xi, i) => ({ x: xi, y: data.t[i], color: INK, r: 3.6, hollow: true })))

const LAMS = Array.from({ length: 61 }, (_, i) => 10 ** (-9 + i / 6))
const paths = computed(() => {
  const ws = LAMS.map((lam) => polyFit(data.x, data.t, M, lam))
  return Array.from({ length: M }, (_, j) => ({
    points: LAMS.map((lam, i) => [lam, ws[i][j + 1]] as [number, number]),
    color: PURPLE,
    width: 1.6,
  }))
})
const lam = ref(1e-6)
const at = computed(() => polyFit(data.x, data.t, M, lam.value))
const biggest = computed(() => Math.max(...at.value.slice(1).map(Math.abs)))
</script>

<template>
  <div class="wrap">
    <div class="panels">
      <LineChart
        :series="left" :dots="dots" :x-domain="[-0.03, 1.03]" :y-domain="[-1.7, 1.7]"
        :x-ticks="[0, 0.5, 1]" :y-ticks="[-1, 0, 1]" x-label="x" y-label="t"
        title="least squares: shorten the red sticks" :title-color="INK"
      />
      <LineChart
        :series="paths" :hlines="[{ y: 0, color: GRID, dash: '' }]"
        :vlines="[{ x: lam, color: INK, dash: '' }]"
        log-x :x-domain="[1e-9, 10]" :y-domain="[-200, 200]"
        :x-ticks="[1e-8, 1e-6, 1e-4, 1e-2, 1]" :y-ticks="[-200, -100, 0, 100, 200]"
        x-label="λ (log scale)" y-label="coefficients"
        title="ridge: pay for large coefficients" :title-color="PURPLE"
      />
    </div>
    <p class="note">
      minimise <b :style="{ color: INK }">‖t − Xw‖² + λ‖w‖²</b> — at λ =
      {{ lam.toExponential(0) }} the largest coefficient is
      <b :style="{ color: PURPLE }">{{ biggest.toFixed(1) }}</b>. λ buys
      smoothness with bias, and nothing is ever driven exactly to zero.
    </p>
    <div class="controls">
      <Knob v-model="lam" :min="1e-9" :max="10" log label="penalty λ" :color="PURPLE" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.panels { display: grid; grid-template-columns: 1fr 1fr; gap: 1.8rem; min-height: 0; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; }
</style>
