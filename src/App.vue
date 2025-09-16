<script setup lang="ts">
import HelloWorld from './components/HelloWorld.vue';
</script>

<template>
  <div>
    <a href="https://vite.dev" target="_blank">
      <img id="top" src="/vite.svg" class="logo classfor" alt="Vite logo" />
    </a>
    <a href="https://vuejs.org/" target="_blank">
      <img src="./assets/vue.svg" class="logo vue" alt="Vue logo" />
    </a>
  </div>
  <HelloWorld msg="Vite + Vue" />
</template>

<style scoped lang="scss">
@use '@/assets/styles/settings';

#top .classfor {
  color: color.adjust(#000, $lightness, 10%);
}

.logo {
  .classfor {
    @unknown-scss-rule;
    color: #000;
  }
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
  margin-right: map.get(settings.$spacers, 6);
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
