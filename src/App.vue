<script setup lang="ts">
import Header from "./components/Header.vue";
import HeroBanner from "./components/HeroBanner.vue";
import NewsSection from "./components/NewsSection.vue";
import Overview from "./components/Overview.vue";
</script>

<template>
  <Header />
  <main>
    <HeroBanner>
      <template #news>
        <NewsSection />
      </template>
      <template #overview>
        <Overview />
      </template>
    </HeroBanner>
  </main>
</template>

<style>
main {
  padding-top: 64px;
}
</style>
