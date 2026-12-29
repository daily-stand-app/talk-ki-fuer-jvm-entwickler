<script setup lang="ts">
// level: bis zu welcher Stufe die Leiter sichtbar ist (7 = vollständig)
// active: aktuell besprochene Stufen (hervorgehoben)
const props = withDefaults(defineProps<{ level?: number; active?: number[] }>(), {
  level: 7,
  active: () => [],
})

const steps = [
  { n: 1, title: 'Java-Code', hint: 'wenn es ein Format gibt' },
  { n: 2, title: 'Regeln', hint: 'wenn Fachleute die Regel aufschreiben können' },
  { n: 3, title: 'Embeddings', hint: 'wenn „ähnlich“ gemeint ist, nicht „gleich“' },
  { n: 4, title: 'Klassisches ML', hint: 'wenn es Beispiele mit Labels gibt' },
  { n: 5, title: 'Kleines Modell', hint: 'wenn Sprache verstanden, aber nicht erzeugt wird' },
  { n: 6, title: 'LLM', hint: 'wenn neuer Text entstehen muss' },
  { n: 7, title: 'Agent', hint: 'wenn die Schritte vorher unbekannt sind' },
]
const rows = [...steps].reverse()
</script>

<template>
  <div class="ladder">
    <div
      v-for="s in rows"
      :key="s.n"
      class="step"
      :class="{ hidden: s.n > props.level, active: props.active.includes(s.n) }"
      :style="{ marginLeft: (s.n - 1) * 0.9 + 'rem' }"
    >
      <span class="num">{{ s.n }}</span>
      <span class="title">{{ s.title }}</span>
      <span class="hint">{{ s.hint }}</span>
    </div>
  </div>
</template>

<style scoped>
.ladder { display: flex; flex-direction: column; gap: 0.45rem; width: 100%; }
.step {
  display: grid;
  grid-template-columns: 2rem 1fr;
  grid-template-rows: auto auto;
  column-gap: 0.6rem;
  align-items: center;
  padding: 0.35rem 0.8rem;
  border-radius: 0.5rem;
  border: 2px solid #cbd5e1;
  background: #f8fafc;
}
.step.hidden { visibility: hidden; }
.step.active { border-color: #2563eb; background: #dbeafe; }
.num {
  grid-row: 1 / span 2;
  width: 2rem; height: 2rem; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  background: #334155; color: #fff; font-weight: 700;
}
.active .num { background: #2563eb; }
.title { font-weight: 700; font-size: 1.05rem; line-height: 1.2; }
.hint { font-size: 0.7rem; color: #64748b; line-height: 1.2; }
</style>
