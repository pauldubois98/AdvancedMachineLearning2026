<!-- recall_dbscan: the reminder before the epsilon knob. A core point with
     its disc, the chain of core points that makes a cluster, and the points
     nothing ever reaches. Everything is recomputed as the knobs move. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { Rng } from '../lib/rng'
import { BLUE, GOLD, INK, MUTED } from '../lib/theme'
import type { Pt } from '../lib/gmm'

/** one dense blob, one thin band, and a handful of strays */
const X: Pt[] = (() => {
  const rng = new Rng(1)
  const out: Pt[] = []
  for (let i = 0; i < 48; i++) out.push([rng.normal(-2.35, 0.52), rng.normal(0.1, 0.52)])
  for (let i = 0; i < 34; i++) {
    const t = (2.7 * i) / 33
    out.push([0.35 + t * 1.05 + rng.normal(0, 0.07), 0.45 * Math.sin(t) - 0.15 + rng.normal(0, 0.07)])
  }
  for (const p of [[-0.75, 1.15], [-1.05, -1.25], [1.45, 1.2], [3.3, 0.95], [0.05, -1.3]] as Pt[])
    out.push(p)
  return out
})()

const eps = ref(0.45)
const minPts = ref(5)
const far = (a: Pt, b: Pt) => Math.hypot(a[0] - b[0], a[1] - b[1])

const kinds = computed(() => {
  const n = X.length
  const nn = X.map((p) => X.filter((q) => q !== p && far(p, q) <= eps.value).length)
  const core = nn.map((c) => c >= minPts.value)
  const border = X.map((p, i) => !core[i] && X.some((q, j) => core[j] && far(p, q) <= eps.value))
  return { nn, core, border, noise: X.map((_, i) => !core[i] && !border[i]), n }
})
const colors = computed(() =>
  X.map((_, i) => (kinds.value.core[i] ? BLUE : kinds.value.border[i] ? BLUE : MUTED)),
)
/** a core point out on the thin band, where the disc is readable */
const pick = computed(() => {
  const band = Array.from({ length: 34 }, (_, i) => 48 + i).filter((i) => kinds.value.core[i])
  return band.length ? band[Math.floor(band.length / 2)] : 0
})
const lone = X.length - 2
const counts = computed(() => ({
  core: kinds.value.core.filter(Boolean).length,
  noise: kinds.value.noise.filter(Boolean).length,
  disc: kinds.value.nn[pick.value],
}))
const discs = computed(() => [
  { f: (x: number, y: number) => far([x, y], X[pick.value]), level: eps.value, color: GOLD, width: 2 },
  { f: (x: number, y: number) => far([x, y], X[lone]), level: eps.value, color: MUTED, width: 1.4, dash: [2, 3] },
])
</script>

<template>
  <div class="wrap">
    <div class="body">
      <Plane
        :X="(X as any)" :colors="colors" :size="3.6" :alpha="0.95"
        :domain="[-3.95, 3.8, -1.7, 1.7]" :levels="discs"
        :markers="[{ at: X[pick], color: GOLD, shape: 'dot' as const, size: 5 }]"
      />
      <div class="side">
        <h4 :style="{ color: GOLD }">two numbers, no K</h4>
        <ul>
          <li><b>ε</b>: how far counts as near</li>
          <li><b>minPts</b>: how many neighbours make a point a core point</li>
        </ul>
        <h4 :style="{ color: BLUE }">then follow the links</h4>
        <ul>
          <li>core points within ε join up</li>
          <li>their neighbours come along</li>
          <li>whatever is never reached is noise, not a cluster</li>
        </ul>
      </div>
    </div>
    <p class="note">
      The gold disc holds <b :style="{ color: GOLD }">{{ counts.disc }}</b>
      neighbours, so its centre is one of the
      <b :style="{ color: BLUE }">{{ counts.core }}</b> core points; the dotted
      one holds none, and
      <b :style="{ color: MUTED }">{{ counts.noise }}</b> points end up as
      noise.
    </p>
    <div class="controls">
      <Knob v-model="eps" :min="0.15" :max="1.1" label="ε" :color="GOLD" />
      <Knob v-model="minPts" :min="2" :max="12" :step="1" :digits="0" label="minPts" :color="INK" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.body { display: grid; grid-template-columns: 1.75fr 1fr; gap: 1.4rem; min-height: 0; }
.side { display: flex; flex-direction: column; justify-content: center; gap: 0.15rem; }
h4 { margin: 0.35rem 0 0; font-size: 0.88rem; }
ul { margin: 0; padding-left: 1rem; font-size: 0.78rem; line-height: 1.45; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; gap: 2rem; }
</style>
