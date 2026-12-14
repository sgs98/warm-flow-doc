<template>
  <div class="wf-panel">
    <div class="wf-code-head">
      <span class="wf-window-dots"><i></i><i></i><i></i></span>
      <span class="wf-code-label">QUICK START</span>
      <span class="wf-code-version">2.1.3</span>
    </div>
    <div class="wf-tabs" role="tablist" aria-label="快速开始代码示例">
      <button v-for="tab in tabs" :key="tab.id" type="button" role="tab" :aria-selected="activeTab === tab.id" :class="{ on: activeTab === tab.id }" @click="activeTab = tab.id">{{ tab.label }}</button>
    </div>
    <div class="wf-code-body">
      <div v-if="activeTab === 'maven'" class="wf-code-content" role="tabpanel" aria-label="Maven 依赖">
        <div class="wf-code-caption">添加到 <span>pom.xml</span></div>
        <pre class="wf-code"><code><span class="k">&lt;dependency&gt;</span>
  <span class="k">&lt;groupId&gt;</span><span class="s">io.github.sgs98</span><span class="k">&lt;/groupId&gt;</span>
  <span class="k">&lt;artifactId&gt;</span><span class="s">warm-flow-mybatis-plus-sb3-starter</span><span class="k">&lt;/artifactId&gt;</span>
  <span class="k">&lt;version&gt;</span><span class="s">2.1.3</span><span class="k">&lt;/version&gt;</span>
<span class="k">&lt;/dependency&gt;</span></code></pre>
        <p class="wf-code-hint"><span>01</span> 引入 starter <i>·</i> 支持 Spring Boot 3</p>
      </div>
      <div v-else-if="activeTab === 'config'" class="wf-code-content" role="tabpanel" aria-label="YAML 配置">
        <div class="wf-code-caption">配置 <span>application.yml</span></div>
        <pre class="wf-code"><code><span class="a">warm-flow:</span>
  <span class="t">enabled:</span> <span class="v">true</span>
  <span class="t">timer-enabled:</span> <span class="v">false</span>

<span class="c"># 执行对应数据库的建表脚本</span></code></pre>
        <p class="wf-code-hint"><span>02</span> 初始化配置 <i>·</i> 按需启用定时器</p>
      </div>
      <div v-else class="wf-code-content" role="tabpanel" aria-label="Java 启动流程">
        <div class="wf-code-caption">发起一个流程实例 <span>Java</span></div>
        <pre class="wf-code"><code><span class="a">import</span> org.dromara.warm.flow.core.FlowEngine;
<span class="a">import</span> org.dromara.warm.flow.core.workflow.command.StartCommand;
<span class="a">import</span> org.dromara.warm.flow.core.workflow.result.WorkflowResult;

<span class="t">StartCommand</span> command = <span class="k">new</span> <span class="t">StartCommand</span>();
command.<span class="f">setFlowCode</span>(<span class="s">"leave"</span>);
command.<span class="f">setBusinessId</span>(<span class="s">"1001"</span>);

<span class="t">WorkflowResult</span> result =
    <span class="t">FlowEngine</span>.<span class="f">workflow</span>().<span class="f">start</span>(command);</code></pre>
        <p class="wf-code-hint"><span>03</span> 调用 API <i>·</i> 启动流程实例</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

const tabs = [
  { id: "maven", label: "Maven" },
  { id: "config", label: "配置" },
  { id: "java", label: "Java API" },
];
const activeTab = ref("maven");
</script>
