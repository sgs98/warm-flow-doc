<template>
  <section class="wf-sec soft">
    <div class="wf-inner">
      <div class="wf-sh"><span class="no">02 / DOCUMENTATION</span><h2>下一步，从这里开始</h2><p>按你当前的集成阶段，找到需要的文档。</p></div>
      <div class="wf-qn-grid">
        <a v-for="q in quickNavs" :key="q.title" class="wf-qn" :href="`${base}${q.link}`">
          <span class="t">{{ q.tag }}</span>
          <h3>{{ q.title }}</h3>
          <p>{{ q.details }}</p>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const base = import.meta.env.BASE_URL;
const quickNavs = [
  { tag: "START", title: "快速集成", details: "从 Maven 依赖、建表到发起第一个流程实例。", link: "master/primary/started.html" },
  { tag: "DESIGN", title: "流程设计器", details: "经典 / 仿钉钉双模式，节点属性扩展与流程图查看。", link: "master/primary/designerIntroduced.html" },
  { tag: "REFERENCE", title: "API 速查", details: "定义、执行、查询三类服务接口与常用参数。", link: "master/primary/api.html" },
  { tag: "MIGRATE", title: "版本升级指南", details: "字段迁移、设计器鉴权与版本兼容要求。", link: "master/other/upgrade_guide.html" },
];
</script>
