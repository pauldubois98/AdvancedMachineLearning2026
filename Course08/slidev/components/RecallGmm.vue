<!-- recall_gmm: the reminder before the K knob of the mixture. Left, every
     point shared out between the components; right, the density as the
     weighted sum of its parts. EM is run here, one pass per click. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { BLOB_SEED, gmmBlobs } from '../lib/c08'
import { em2, kmeansStart, mixPdf1, normPdf, resp2, type Mix2 } from '../lib/gmm'
import { clusterColor, INK, MUTED, rgb } from '../lib/theme'

const K = 3
const X = gmmBlobs(BLOB_SEED, 420).X
const pass = ref(20)
const run = computed(() => em2(X, kmeansStart(X, K, 0), 40))
const mix = computed<Mix2>(() => run.value[Math.min(pass.value, run.value.length - 1)])

/** each point painted by how much of it each component owns */
const hex2rgb = (h: string): [number, number, number] => {
  const n = parseInt(h.slice(1), 16)
  return [(n >> 16) & 255, (n >> 8) & 255, n & 255]
}
const BASE = Array.from({ length: K }, (_, k) => hex2rgb(clusterColor(k)))
const colors = computed(() =>
  X.map((p) => {
    const g = resp2(p, mix.value)
    const c: [number, number, number] = [0, 0, 0]
    g.forEach((w, k) => { for (let i = 0; i < 3; i++) c[i] += w * BASE[k][i] })
    return rgb(c.map((v) => Math.round(v)) as [number, number, number])
  }),
)
const ellipses = computed(() =>
  mix.value.mu.map((mu, k) => ({ mu, S: mix.value.S[k], color: clusterColor(k), nsig: [1, 2], width: 1.8 })),
)

/** the same mixture read along x only, so the sum is visible as a curve */
const marg = computed(() => ({
  p: mix.value.p,
  mu: mix.value.mu.map((m) => m[0]),
  sd: mix.value.S.map((S) => Math.sqrt(S[0])),
}))
const GRIDX = Array.from({ length: 300 }, (_, i) => -4.2 + (8.2 * i) / 299)
const parts = computed(() =>
  Array.from({ length: K }, (_, k) => ({
    points: GRIDX.map((x) => [x, marg.value.p[k] * normPdf(x, marg.value.mu[k], marg.value.sd[k])] as [number, number]),
    color: clusterColor(k),
    width: 1.6,
  })),
)
const total = computed(() => ({
  points: GRIDX.map((x) => [x, mixPdf1(x, marg.value)] as [number, number]),
  color: INK,
  width: 2.6,
}))
const ll = computed(() => mix.value.ll)
</script>

<template>
  <div class="wrap">
    <div class="panels">
      <Plane
        :X="(X as any)" :colors="colors" :size="3" :alpha="0.9"
        :domain="[-3.8, 3.6, -3.1, 3.1]" :ellipses="ellipses"
        title="every point belongs a little to each"
      />
      <LineChart
        :series="[...parts, total]" :x-domain="[-4.2, 4.0]" :y-domain="[0, 0.33]"
        :x-ticks="[-4, -2, 0, 2, 4]" :y-ticks="[0, 0.1, 0.2, 0.3]"
        x-label="x" y-label="density"
        title="the black curve is the sum of the three" :title-color="INK"
      />
    </div>
    <p class="note">
      EM alternates the two: share every point out between the components,
      then refit each component to its share. After
      <b :style="{ color: INK }">{{ pass }}</b> passes the log-likelihood is
      <b :style="{ color: INK }">{{ ll.toFixed(1) }}</b> — and nothing in here
      chooses <b :style="{ color: INK }">K</b>.
    </p>
    <div class="controls">
      <Knob v-model="pass" :min="0" :max="40" :step="1" :digits="0" label="passes of EM" :color="MUTED" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.panels { display: grid; grid-template-columns: 1fr 1.1fr; gap: 1.8rem; min-height: 0; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; }
</style>
