# 流程变量

::: tip
- 流程变量，map类型，用于流程执行中的数据转递  
- 条件表达式中，使用流程变量进行判断执行哪个任务
- 办理人表达式，通过流程变量动态指定办理人
- 在监听器中，可以获取流程变量 
- 在执行流程时，可以设置流程变量，自定义使用

:::

## 设置流程变量
```java
    public void insertTestLeave(TestLeave testLeave, Integer flowStatus)
    {
        String id = IdUtils.nextIdStr();
        testLeave.setId(id);
        LoginUser user = SecurityUtils.getLoginUser();

        StartCommand command = new StartCommand();
        // 操作者：办理人唯一标识 + 权限标识，实现办理人权限处理器后可不传
        command.setOperator(new OperatorContext(user.getUser().getUserId().toString()));
        // 业务id
        command.setBusinessId(id);
        // 流程编码
        command.setFlowCode(getFlowType(testLeave));
        // 流程变量
        Map<String, Object> variable = new HashMap<>();
        variable.put("testLeave", testLeave);
        variable.put("flag", String.valueOf(testLeave.getDay()));
        command.setVariables(variable);

        WorkflowResult result = FlowEngine.workflow().start(command);
    }
```

```java
@Component
public class FinishListener implements Listener {
    private static final Logger log = LoggerFactory.getLogger(FinishListener.class);

    @Override
    public void notify(ListenerVariable variable) {
        log.info("完成监听器:{}", variable);
        Instance instance = variable.getInstance();
        Map<String, Object> variableMap = variable.getVariable();
        log.info("完成监听器结束......");
    }
}
```

## 存储流程变量
存储在flow_instance表中的variable

<div><img src="/img/a2b7eef4_2218307.png" alt="存储流程变量" width="700px"></div>

## 获取流程变量
```java
Map<String, Object> variableMap = instance.getVariableMap();
```

## 节点默认变量

每个节点都可以在 `nodeConfig.variables` 配置默认值，到达时只补充**不存在的键**，不覆盖已有值；已有键即使为 `null` 也不会被默认值替换。详细配置见[节点默认流程变量](../advanced/event.md#节点默认流程变量-variables)。

## 引擎保留变量（v2.1.2 起）

- `_wf_` 前缀属于引擎保留命名空间，例如直返关联 `_wf_reject_return`，业务变量不要使用此前缀。
- 常规发起 / 办理 / 变量合并入参会过滤保留键；`InsService.removeVariables` 不会删除它们，服务任务的 `ServiceTaskContext.setVariable` 对保留键明确报错。
- 直返关联由引擎建立与消费，不要直接改实例字段、通过 Mapper / SQL 覆盖它，也不要把实例运行快照作为设计定义导入。
- 用于 SpEL 的变量优先使用标量、Map / List / 数组等纯数据。可以通过 Java 监听器处理业务对象，但不能在表达式中直接调用任意实体或上下文对象的方法，见[SpEL 安全接入](../advanced/variableStategy.md#_8、spel-安全接入)。
