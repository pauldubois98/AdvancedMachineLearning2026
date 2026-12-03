<!-- recall_kmeans: the reminder before the K knob. The two steps k-means
     alternates, run here from a fixed start, and where they settle. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { BLOB_SEED, gmmBlobs } from '../lib/c08'
import { clusterColor, INK } from '../lib/theme'
import type { Pt } from '../lib/gmm'

const K = 3
const X = gmmBlobs(BLOB_SEED, 320).X
const START: Pt[] = [[-1.9, -1.4], [-1.2, 1.9], [1.9, -0.4]]

const assign = (C: Pt[]) =>
  X.map((p) => {
    let best = 0
    let bd = Infinity
    C.forEach((c, k) => {
      const d = (p[0] - c[0]) ** 2 + (p[1] - c[1]) ** 2
      if (d < bd) { bd = d; best = k }
    })
    return best
  })
const means = (lab: number[]): Pt[] =>
  Array.from({ length: K }, (_, k) => {
    const own = X.filter((_, i) => lab[i] === k)
    if (!own.length) return START[k]
    return [own.reduce((a, p) => a + p[0], 0) / own.length,
            own.reduce((a, p) => a + p[1], 0) / own.length] as Pt
  })

/** every round, so the slider can walk through them */
const rounds = computed(() => {
  const out: { C: Pt[]; lab: number[] }[] = []
  let C = START
  for (let r = 0; r < 12; r++) {
    const lab = assign(C)
    out.push({ C, lab })
    C = means(lab)
  }
  return out
})
const step = ref(1)
const shown = computed(() => {
  const r = rounds.value[Math.min(step.value - 1, rounds.value.length - 1)]
  const moved = means(r.lab)
  const settled = rounds.value[rounds.value.length - 1]
  return [
    { C: r.C, lab: r.lab, cap: '1. assign each point to the nearest centre' },
    { C: moved, lab: r.lab, cap: '2. move each centre to the mean of its points' },
    { C: settled.C, lab: settled.lab, cap: 'repeat until nothing moves' },
  ]
})
const shift = computed(() => {
  const r = rounds.value[Math.min(step.value - 1, rounds.value.length - 1)]
  const moved = means(r.lab)
  return Math.max(...r.C.map((c, k) => Math.hypot(c[0] - moved[k][0], c[1] - moved[k][1])))
})
const colorsOf = (lab: number[]) => lab.map((k) => clusterColor(k))
</script>

<template>
  <div class="wrap">
    <div class="panels">
      <div v-for="(p, i) in shown" :key="i" class="cell">
        <Plane
          :X="(X as any)" :colors="colorsOf(p.lab)" :size="2.6" :alpha="0.55"
          :domain="[-3.8, 3.6, -3.1, 3.1]"
          :markers="p.C.map((c) => ({ at: c, color: INK, shape: 'x' as const, size: 9 }))"
          :levels="[]"
        />
        <p class="cap">{{ p.cap }}</p>
      </div>
    </div>
    <p class="note">
      Every round lowers the same number, the total squared distance from each
      point to its centre — at round {{ step }} the furthest centre still moves
      <b :style="{ color: INK }">{{ shift.toFixed(3) }}</b>. Nothing in here
      chooses <b :style="{ color: INK }">K</b>: that is the next slide.
    </p>
    <div class="controls">
      <Knob v-model="step" :min="1" :max="8" :step="1" :digits="0" label="round" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.panels { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.2rem; min-height: 0; }
.cell { display: grid; grid-template-rows: 1fr auto; min-height: 0; }
.cap { font-size: 0.76rem; text-align: center; margin: 0.2rem 0 0; line-height: 1.35; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; }
</style>
