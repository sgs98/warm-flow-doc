<template>
  <div class="wf-home">
    <header class="wf-header">
      <div class="wf-nav-inner">
        <a class="wf-brand" :href="base" aria-label="Warm-Flow 首页">
          <img :src="`${base}${isDarkMode ? 'logo-dark.svg' : 'logo.svg'}`" alt="" width="36" height="36" />
          <span>Warm-Flow</span>
        </a>
        <nav class="wf-nav" aria-label="主导航">
          <a :href="`${base}master/primary/started.html`">文档</a>
          <a class="wf-nav-secondary" :href="`${base}master/other/troubleshooting.html`">常见问题</a>
          <a class="wf-nav-secondary" :href="`${base}master/other/update.html`">更新日志</a>
          <a href="https://gitee.com/sgs98/warm-flow" target="_blank" rel="noreferrer">Gitee <span aria-hidden="true">↗</span></a>
          <button class="wf-theme-toggle" type="button" :aria-label="isDarkMode ? '切换浅色主题' : '切换深色主题'" @click="status = isDarkMode ? 'light' : 'dark'">
            <svg v-if="isDarkMode" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="4" /><path d="M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5" /></svg>
            <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round" aria-hidden="true"><path d="M20.8 13A9 9 0 0 1 11 3.2 9 9 0 1 0 20.8 13Z" /></svg>
          </button>
        </nav>
      </div>
    </header>
    <main>
      <section class="wf-hero-shell">
        <div class="wf-hero-copy"><Hero /></div>
        <div class="wf-hero-demo"><CodePanel /></div>
      </section>
      <StatsBar />
      <FeaturesGrid />
      <QuickNav />
      <CaseShowcase />
    </main>
    <SiteFooter />
  </div>
</template>

<script setup lang="ts">
import { useDarkMode } from "vuepress-theme-hope/client";
import Hero from "./Hero.vue";
import CodePanel from "./CodePanel.vue";
import StatsBar from "./StatsBar.vue";
import FeaturesGrid from "./FeaturesGrid.vue";
import QuickNav from "./QuickNav.vue";
import CaseShowcase from "./CaseShowcase.vue";
import SiteFooter from "./SiteFooter.vue";

const base = import.meta.env.BASE_URL;
const { isDarkMode, status } = useDarkMode();
</script>
