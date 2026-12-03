<!-- recall_generative: the reminder before the naive Bayes / LDA / QDA knob.
     All three fit one Gaussian per class and then apply Bayes' rule; the
     ellipse shows the only thing that differs, the covariance each may use. -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import { gaussFit, gaussShapes, twoGauss, type GaussKind } from '../lib/c08'
import { BLUE, INK, MUTED, RED } from '../lib/theme'

const MODELS: { k: GaussKind; name: string; sub: string }[] = [
  { k: 'nb', name: 'naive Bayes', sub: 'axis-aligned, per class' },
  { k: 'lda', name: 'LDA', sub: 'one shape, shared' },
  { k: 'qda', name: 'QDA', sub: 'one shape per class' },
]
const seed = ref(1)
const sample = computed(() => twoGauss(70, 1000 + seed.value))
const colors = computed(() => sample.value.y.map((c) => (c ? RED : BLUE)))
const panels = computed(() =>
  MODELS.map((m) => ({
    ...m,
    f: gaussFit(sample.value, m.k),
    ells: gaussShapes(sample.value, m.k).map((g, c) => ({
      mu: g.m as [number, number],
      S: g.S,
      color: c ? RED : BLUE,
      nsig: [1.6],
      width: 2,
    })),
  })),
)
</script>

<template>
  <div class="wrap">
    <div class="panels">
      <div v-for="p in panels" :key="p.k" class="cell">
        <Plane
          :X="(sample.X as any)" :colors="colors" :size="3" :alpha="0.6"
          :domain="[-4.2, 4.2, -3.4, 3.4]" :ellipses="p.ells"
          :levels="[{ f: p.f, level: 0, color: INK, width: 1.8 }]"
          :title="p.name"
        />
        <p class="sub" :style="{ color: MUTED }">{{ p.sub }}</p>
      </div>
    </div>
    <p class="note">
      Each one fits a density per class and then applies Bayes' rule. The only
      difference is which covariance it may use — and that is the capacity knob
      the next slide turns.
    </p>
    <div class="controls">
      <Knob v-model="seed" :min="1" :max="40" :step="1" :digits="0" label="sample" />
    </div>
  </div>
</template>

<style scoped>
.wrap { display: grid; grid-template-rows: 1fr auto auto; gap: 0.4rem; height: 100%; min-height: 0; }
.panels { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.2rem; min-height: 0; }
.cell { display: grid; grid-template-rows: 1fr auto; min-height: 0; }
.sub { font-size: 0.76rem; text-align: center; margin: 0.2rem 0 0; }
.note { font-size: 0.8rem; color: var(--muted); text-align: center; margin: 0; line-height: 1.45; }
.controls { display: flex; justify-content: center; }
</style>
