<!-- recall_svm_margin: the reminder before the C knob. Left, the widest
     street and the support vectors holding it; right, what it costs when the
     classes overlap and some points will not stay off the street. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { Rng } from '../lib/rng'
import { fitSvc, kernel } from '../lib/svm'
import { BLUE, GOLD, INK, MUTED, PURPLE, RED } from '../lib/theme'
import type { Pt } from '../lib/gmm'

function blobs(mu: Pt[], sd: number, nPer: number, seed: number) {
  const rng = new Rng(seed)
  const X: Pt[] = []
  const y: number[] = []
  mu.forEach((m, c) => {
    for (let i = 0; i < nPer; i++) {
      X.push([rng.normal(m[0], sd), rng.normal(m[1], sd)])
      y.push(c ? 1 : -1)
    }
  })
  return { X, y }
}
const clean = blobs([[-1.75, -0.95], [1.75, 1.05]], 0.46, 24, 7)
const mixed = blobs([[-1.0, -0.55], [1.0, 0.6]], 1.0, 40, 11)

const C = ref(1)
const hard = fitSvc(clean.X, clean.y, 50, kernel({ type: 'linear' }), { maxPasses: 300 })
const soft = computed(() => fitSvc(mixed.X, mixed.y, C.value, kernel({ type: 'linear' }), { maxPasses: 300 }))

const width = computed(() => hard.marginWidth ?? 0)
const softWidth = computed(() => soft.value.marginWidth ?? 0)
/** xi_i = max(0, 1 - y_i f(x_i)): the stub from a point to its own kerb */
const slack = computed(() => {
  const m = soft.value
  const w = m.w
  if (!w) return { stubs: [] as { x0: number; y0: number; x1: number; y1: number }[], total: 0 }
  const nw2 = w[0] * w[0] + w[1] * w[1]
  const stubs: { x0: number; y0: number; x1: number; y1: number }[] = []
  let total = 0
  mixed.X.forEach((p, i) => {
    const s = mixed.y[i]
    const f = w[0] * p[0] + w[1] * p[1] - m.b
    const xi = 1 - s * f
    if (xi <= 0) return
    total += xi
    const t = (xi / nw2) * s
    stubs.push({ x0: p[0], y0: p[1], x1: p[0] + t * w[0], y1: p[1] + t * w[1] })
  })
  return { stubs, total }
})

const colorsOf = (y: number[]) => y.map((v) => (v > 0 ? BLUE : RED))
const score = (m: { w: number[] | null; b: number }) =>
  (x: number, y: number) => (m.w ? m.w[0] * x + m.w[1] * y - m.b : 0)
const street = (m: { w: number[] | null; b: number }) => {
  const f = score(m)
  return [
    { f, level: 0, color: INK, width: 2.2 },
    { f, level: 1, color: MUTED, width: 1.3, dash: [6, 4] },
    { f, level: -1, color: MUTED, width: 1.3, dash: [6, 4] },
  ]
}
/** the street itself, shaded: everything within one margin of the boundary */
const tarmac = (m: { w: number[] | null; b: number }) =>
  (x: number, y: number) => (Math.abs(score(m)(x, y)) < 1 ? 1 : 0)
const grey = (v: number): [number, number, number] =>
  (v > 0.5 ? [240, 241, 243] : [255, 255, 255])
</script>

<template>
  <div class="wrap">
    <div class="panels">
      <div class="cell">
        <Plane
          :X="(clean.X as any)" :colors="colorsOf(clean.y)" :size="4" :domain="[-4.6, 4.6, -3.1, 3.1]"
          :field="tarmac(hard)" :field-color="grey" :field-res="150" :levels="street(hard)"
          :markers="hard.sv.map((i) => ({ at: clean.X[i], color: GOLD, shape: 'ring' as const, size: 9 }))"
          title="separable: take the widest street"
        />
        <p class="msg" :style="{ color: GOLD }">
          the street is 2/‖w‖ = {{ width.toFixed(2) }} wide, and only the
          ringed points hold it
        </p>
      </div>
      <div class="cell">
        <Plane
          :X="(mixed.X as any)" :colors="colorsOf(mixed.y)" :size="4" :domain="[-4.6, 4.6, -3.1, 3.1]"
          :field="tarmac(soft)" :field-color="grey" :field-res="150"
          :levels="street(soft)" :segments="slack.stubs" :segment-color="PURPLE"
          title="overlapping: someone has to pay"
        />
        <p class="msg" :style="{ color: PURPLE }">
          {{ slack.stubs.length }} points are on the wrong side of their own
          kerb; their slack adds up to {{ slack.total.toFixed(1) }}
        </p>
      </div>
    </div>
    <p class="note">
      minimise <b :style="{ color: INK }">½‖w‖² + C Σ ξᵢ</b> — at C =
      {{ C < 1 ? C.toPrecision(2) : C.toFixed(C < 10 ? 1 : 0) }} the street is
      {{ softWidth.toFixed(2) }} wide. C is what one unit of slack costs, and
      that is the next knob.
    </p>
    <div class="controls">
      <Knob v-model="C" :min="0.01" :max="100" log label="C" :color="PURPLE" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.panels { display: grid; grid-template-columns: 1fr 1fr; gap: 1.8rem; min-height: 0; }
.cell { display: grid; grid-template-rows: 1fr auto; min-height: 0; }
.msg { font-size: 0.78rem; text-align: center; margin: 0.25rem 0 0; line-height: 1.4; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; }
</style>
