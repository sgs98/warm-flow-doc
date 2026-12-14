<template>
  <section class="wf-sec">
    <div class="wf-inner">
      <div class="wf-sh"><span class="no">03 / COMMUNITY</span><h2>在实际项目中使用 Warm-Flow</h2><p>参考社区集成案例，把流程能力接入自己的业务。</p></div>
      <div class="wf-case-grid">
        <a v-for="c in shown" :key="c.title" class="wf-case" :href="c.href" target="_blank" rel="noreferrer">
          <span class="thumb"><img :src="c.src" :alt="c.title" loading="lazy" /></span>
          <span class="bd">
            <strong>{{ c.title }}</strong>
            <span class="by">{{ c.author }}</span>
            <span class="intro">{{ c.intro }}</span>
          </span>
        </a>
      </div>
      <p class="wf-oneline">
        基于上游 dromara/warm-flow 二次开发，由 Warm-Flow 社区共同维护。
        <a :href="`${base}master/introduction/projectexample.html`">查看集成案例 →</a>
      </p>
    </div>
  </section>
</template>

<script setup lang="ts">
import { cases } from "../../data/home.js";

const base = import.meta.env.BASE_URL;
// 精选 3 条：跳过无外链的条目（hh-vue 是官方案例，Ruoyi-Cloud 那条 href 为空）
const shown = cases.filter((c) => c.href).slice(0, 3);
</script>
