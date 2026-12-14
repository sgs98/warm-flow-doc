# 快速开始

::: tip
**在开始之前，我们假定您已经:**  

- 熟悉 Java 环境配置及其开发  

- 熟悉 关系型 数据库，比如 MySQL  

- 熟悉 Spring Boot 及相关框架  

- 熟悉 Java 构建工具，比如 Maven  
:::

## **1、导入sql，按需求执行**

- 开始学习前，请先了解<span class="wf-lead">[表结构](./table.md)</span>，不迷路
- 首次导入，先创建数据库，找到对应数据库的全量脚本<span class="wf-lead">[warm-flow-all.sql](https://github.com/sgs98/warm-flow/tree/main/sql/mysql)</span>，执行  
- 如果版本更新，找到对应数据库的更新版本，比如xx-upgrade，<span class="wf-lead">[warm-flow_x.x.x.sql](https://github.com/sgs98/warm-flow/tree/main/sql/mysql/v1-upgrade)</span>，执行

<table>
    <tbody>
        <tr>
            <td><img src="/img/15af22df_2218307.png" alt="1、导入sql，按需求执行" height="180px"/></td>
            <td><img src="/img/f32625d9_2218307.png" alt="1、导入sql，按需求执行" height="180px"/></td>
        </tr>
    </tbody>
</table>

<style scoped>
td {
  width: 50%;
}
</style>

## **2、maven依赖**
- <span class="wf-lead">springboot 支持3、4版本（v2.0.0起已移除 springboot2 与 solon 适配）</span>

::: tip 发布版本与升级范围
`2.1.2` 已发布，包含组签、显式顺序会签、驳回直返、终态重启、设计器强制鉴权与 SpEL 安全授权；`2.1.3` 已发布，修复设计器办理人回显、节点切换异步覆盖、扩展页签校验和窄面板页签布局。从 `2.1.1` 升级到两者均须完成 [2.1.2 接入与字段迁移](../other/upgrade_guide.md#v2-1-2)；从 `2.1.2` 升级到 `2.1.3` 无新增 SQL，见 [2.1.3 升级说明](../other/upgrade_guide.md#v2-1-3)。同步 core、ORM、starter、模式插件和 UI 插件，不混用不同版本的实体、API 与资源。
:::


### **2.1、mybatis**

::: code-tabs#shell

@tab:active springboot3

```xml
<dependency>
    <groupId>io.github.sgs98</groupId>
    <artifactId>warm-flow-mybatis-sb3-starter</artifactId>
    <version>最新版本</version>
</dependency>
```

@tab springboot4

```xml
<dependency>
    <groupId>io.github.sgs98</groupId>
    <artifactId>warm-flow-mybatis-sb4-starter</artifactId>
    <version>最新版本</version>
</dependency>
```

:::


### **2.2、mybatis-plus**

::: code-tabs#shell

@tab:active springboot3

```xml
<dependency>
    <groupId>io.github.sgs98</groupId>
    <artifactId>warm-flow-mybatis-plus-sb3-starter</artifactId>
    <version>最新版本</version>
</dependency>
```

@tab springboot4

```xml
<dependency>
    <groupId>io.github.sgs98</groupId>
    <artifactId>warm-flow-mybatis-plus-sb4-starter</artifactId>
    <version>最新版本</version>
</dependency>
```

:::

### **2.3、jpa**

<span class="wf-lead">[https://gitee.com/vanlin/warm-flow-jpa.git](https://gitee.com/vanlin/warm-flow-jpa.git)</span>


### **2.4、BeetlSql**

<span class="wf-lead">[https://gitee.com/smartcity/warm-flow-beetlsql-solon.git](https://gitee.com/smartcity/warm-flow-beetlsql-solon.git)</span>


> **有想扩展其他orm框架和数据库的可加qq群联系群主**

## **3、代码示例**


<br>

**以下为简短案例：**

::: code-tabs#shell

@tab:active 部署流程

```java
public void deployFlow() throws Exception {
    String path = "/Users/minliuhua/Desktop/mdata/file/IdeaProjects/min/hh-vue/hh-admin/src/main/resources/leaveFlow-serial.xml";
    System.out.println("已部署流程的id：" + FlowEngine.defService().importIs(new FileInputStream(path)).getId());
}
```

@tab 发布流程

```java
public void publish() throws Exception {
    FlowEngine.defService().publish(1212437969554771968L);
}
```

@tab 开启流程

```java
public void startFlow() {
    StartCommand command = new StartCommand();
    // 操作者：办理人唯一标识（办理人权限标识 permissions 由 PermissionHandler 提供，实现后可不传）
    command.setOperator(new OperatorContext("1"));
    // 业务id
    command.setBusinessId("1");
    // 流程编码
    command.setFlowCode("leaveFlow-serial");
    // 流程变量，按需传输
    Map<String, Object> variable = new HashMap<>();
    variable.put("handler", "1001");
    command.setVariables(variable);
    WorkflowResult result = FlowEngine.workflow().start(command);
    System.out.println("已开启的流程实例id：" + result.getInstanceId());
}
```

@tab 流程流转

```java
public void completeFlow() throws Exception {
    // 审批通过：完成待办并推动流程继续执行
    CompleteCommand command = new CompleteCommand();
    command.setOperator(new OperatorContext("1"));
    command.setTaskId(1219286332141080576L);
    command.setMessage("同意");
    WorkflowResult result = FlowEngine.workflow().complete(command);
    System.out.println("流转后流程实例：" + result.getInstanceId());
}

public void rejectFlow() throws Exception {
    // 驳回：退回到指定的前置节点
    RejectCommand command = new RejectCommand();
    command.setOperator(new OperatorContext("1"));
    command.setTaskId(1219286332141080576L);
    command.setTargetNodeCode("2");
    command.setMessage("驳回");
    FlowEngine.workflow().reject(command);
}

public void jumpAnyNode() throws Exception {
    // 任意跳转：跳转到指定节点
    JumpCommand command = new JumpCommand();
    command.setOperator(new OperatorContext("1"));
    command.setTaskId(1219286332145274880L);
    command.setTargetNodeCode("4");
    command.setMessage("跳转");
    FlowEngine.workflow().jump(command);
}
```

:::

## **4、设计器引入**
> <span class="wf-lead">通过jar包引入：[文档地址](./designerIntroduced.md)</span>
