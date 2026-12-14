<template>
  <section class="wf-sec">
    <div class="wf-inner">
      <div class="wf-sh"><span class="no">01 / CAPABILITIES</span><h2>轻量接入，完整的流程能力</h2><p>从基础审批到复杂协作，沿用你熟悉的技术栈。</p></div>
      <div class="wf-feat-grid">
        <a v-for="f in features" :key="f.title" class="wf-feat" :href="`${base}${f.link}`">
          <span class="ic">{{ f.icon }}</span>
          <h3>{{ f.title }}</h3>
          <p>{{ f.details }}</p>
          <span class="more">{{ f.linkText }} →</span>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const base = import.meta.env.BASE_URL;
const features = [
  { icon: "[]", title: "8 张表起步", details: "表结构一目了然，事件能力默认关闭；核心审批只需 7 张表即可运行。", link: "master/primary/table.html", linkText: "表结构" },
  { icon: "↦", title: "15+ 审批动作", details: "通过、退回、撤回、终止、重启、任意跳转、转办、委派、加减签、抄送及多人协作审批。", link: "master/primary/started.html", linkText: "快速入门" },
  { icon: "◇", title: "双模式设计器", details: "jar 包形式快速集成，原生支持经典与仿钉钉两种模式，节点属性可扩展。", link: "master/primary/designerIntroduced.html", linkText: "设计器介绍" },
  { icon: "${}", title: "表达式体系", details: "内置 ${handler} 办理人表达式与常见 SpEL 条件表达式，可自定义扩展。", link: "master/advanced/variableStategy.html", linkText: "办理人表达式" },
  { icon: "◉", title: "监听器体系", details: "支持创建、开始、分派、完成与表单加载，按节点、流程或全局扩展业务逻辑。", link: "master/advanced/listener.html", linkText: "监听器" },
  { icon: "▤", title: "多租户与软删除", details: "引擎自身维护多租户与软删除，也可直接沿用对应 ORM 框架的实现方式。", link: "master/advanced/tenant.html", linkText: "进阶篇" },
];
</script>
