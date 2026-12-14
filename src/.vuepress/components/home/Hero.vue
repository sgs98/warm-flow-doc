<template>
  <header class="wf-hero">
    <p class="wf-eyebrow"><span class="wf-status-dot"></span>轻量级 Java 工作流引擎 <span class="wf-version">v2.1.3</span></p>

    <h1 class="wf-h1">
      让流程审批<br />
      <em>简单，也完整。</em>
    </h1>

    <p class="wf-sub">
      一个依赖快速集成。双模式设计器、丰富的审批动作与可扩展的流程事件，陪你从第一个节点走到业务落地。
    </p>

    <p class="wf-cta">
      <a class="wf-btn primary" :href="`${base}master/primary/started.html`">开始集成 <span>→</span></a>
      <a class="wf-btn ghost" :href="`${base}master/primary/designerIntroduced.html`">
        了解流程设计器
      </a>
    </p>

    <p class="wf-hero-note"><span>Apache 2.0</span><i></i><span>Spring Boot 3 / 4</span><i></i><span>JDK 17+</span></p>
    <p class="wf-badges">
      <a href="https://gitee.com/sgs98/warm-flow" target="_blank" rel="noreferrer"><img src="https://gitee.com/sgs98/warm-flow/badge/star.svg?theme=dark" alt="Gitee stars" /></a>
      <a href="https://gitee.com/sgs98/warm-flow" target="_blank" rel="noreferrer"><img src="https://gitee.com/sgs98/warm-flow/badge/fork.svg?theme=dark" alt="Gitee forks" /></a>
      <a :href="`${base}master/introduction/license.html`"><img src="https://img.shields.io/github/license/sgs98/warm-flow" alt="License" /></a>
    </p>
  </header>
</template>

<script setup lang="ts">
const base = import.meta.env.BASE_URL;
</script>
