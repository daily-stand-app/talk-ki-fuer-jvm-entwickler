<script setup lang="ts">
import { useNav } from '@slidev/client'

const { currentPage } = useNav()
</script>

<template>
  <footer class="talk-footer">
    <div class="left">Datenwissenschaft und KI für JVM-Entwickler</div>
    <div class="center">Michal Harakal(SKaiNET-developers), Falk Sippach (embarc)</div>
    <div class="right">{{ currentPage }}</div>
  </footer>
</template>

<style scoped>
.talk-footer {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 2.2rem;
  padding: 0 2rem;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  font-size: 0.7rem;
  color: #666;
  border-top: 1px solid #e5e5e5;
  background: #fff;
}
.left { text-align: left; }
.center { text-align: center; }
.right { text-align: right; }
</style>
