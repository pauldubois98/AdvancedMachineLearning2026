<!-- recall_svm_kernel: the reminder before the gamma knob. The kernel is a
     similarity between two points, and it is the only thing the machine ever
     reads off the data — so the right one straightens a curved boundary. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { Rng } from '../lib/rng'
import { fitSvc, kernel } from '../lib/svm'
import { BLUE, INK, MUTED, RED } from '../lib/theme'
import type { Pt } from '../lib/gmm'

const gamma = ref(1)
const anchor: Pt = [0, 0]
const probes: { at: Pt; name: string }[] = [
  { at: [0.75, 0.45], name: 'z₁' },
  { at: [1.95, -1.15], name: 'z₂' },
]
const k = (a: Pt, b: Pt) => Math.exp(-gamma.value * ((a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2))
const sim = computed(() => probes.map((p) => ({ ...p, v: k(anchor, p.at) })))
/** white where nothing is alike, blue where everything is */
const simColor = (v: number): [number, number, number] => [
  Math.round(255 + (43 - 255) * v), Math.round(255 + (108 - 255) * v), Math.round(255 + (176 - 255) * v),
]

/** two rings: no line separates them, one cut on ‖x‖² does */
const rings = (() => {
  const rng = new Rng(5)
  const X: Pt[] = []
  const y: number[] = []
  for (const [r0, lab] of [[0.9, -1], [2.1, 1]] as const)
    for (let i = 0; i < 110; i++) {
      const r = rng.normal(r0, r0 < 1 ? 0.18 : 0.2)
      const a = rng.uniform(0, 2 * Math.PI)
      X.push([r * Math.cos(a), r * Math.sin(a)])
      y.push(lab)
    }
  return { X, y, jit: X.map(() => rng.uniform(-0.85, 0.85)) }
})()
const svc = computed(() => fitSvc(rings.X, rings.y, 10, kernel({ type: 'rbf', gamma: gamma.value }), { maxPasses: 300 }))
const ringColors = rings.y.map((v) => (v > 0 ? RED : BLUE))
const band = (v: number): [number, number, number] => (v > 0 ? [251, 236, 236] : [234, 241, 248])

/** the same points placed by ‖x‖² alone, where one horizontal cut works */
const lifted = computed(() => rings.X.map((p, i) => ({
  x: rings.jit[i], y: p[0] ** 2 + p[1] ** 2, color: ringColors[i], r: 2.4,
})))
const cut = computed(() => {
  const inner = rings.X.filter((_, i) => rings.y[i] < 0).map((p) => p[0] ** 2 + p[1] ** 2)
  const outer = rings.X.filter((_, i) => rings.y[i] > 0).map((p) => p[0] ** 2 + p[1] ** 2)
  return (Math.max(...inner) + Math.min(...outer)) / 2
})
</script>

<template>
  <div class="wrap">
    <div class="panels">
      <Plane
        :X="[anchor, ...probes.map((p) => p.at)] as any"
        :colors="[INK, RED, RED]" :size="5" :domain="[-2.6, 2.6, -2.1, 2.1]"
        :field="(x: number, y: number) => k(anchor, [x, y])" :field-color="simColor" :field-res="140"
        :levels="[0.25, 0.5, 0.75].map((L) => ({ f: (x: number, y: number) => k(anchor, [x, y]), level: L, color: BLUE, width: 1, dash: [2, 3] }))"
        title="how alike two points are"
        :caption="sim.map((p) => `k(x, ${p.name}) = ${p.v.toFixed(2)}`).join('   ·   ')"
      />
      <Plane
        :X="(rings.X as any)" :colors="ringColors" :size="2.6" :domain="[-3, 3, -3, 3]"
        :field="(x: number, y: number) => svc.decisionAt(x, y)" :field-color="band" :field-res="120"
        :levels="[{ f: (x: number, y: number) => svc.decisionAt(x, y), level: 0, color: INK, width: 2.2 }]"
        title="no straight line can do this"
      />
      <LineChart
        :series="[]" :dots="lifted" :hlines="[{ y: cut, color: INK, dash: '' }]"
        :x-domain="[-1.3, 1.3]" :y-domain="[0, 7.5]" :x-ticks="[]" :y-ticks="[0, 2, 4, 6]"
        y-label="‖x‖²" title="but one cut does" :title-color="INK" :unit-height="320"
      />
    </div>
    <p class="note">
      An SVM reads nothing but these similarities, so the right kernel makes a
      curved boundary straight. <b :style="{ color: INK }">γ</b> sets how fast
      the similarity falls away — at γ = {{ gamma.toFixed(2) }} a point
      {{ probes[1].name }} at distance
      {{ Math.hypot(probes[1].at[0], probes[1].at[1]).toFixed(2) }} already
      counts for only {{ sim[1].v.toFixed(2) }}. That is the next knob.
    </p>
    <div class="controls">
      <Knob v-model="gamma" :min="0.05" :max="8" log label="γ" :color="MUTED" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.panels { display: grid; grid-template-columns: 1.25fr 1fr 0.75fr; gap: 1.2rem; min-height: 0; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; }
</style>
