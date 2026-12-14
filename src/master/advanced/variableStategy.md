# 办理人表达式

::: tip
- 业务中，经常会出现设计流程时，还不确定具体办理人是谁，就需要后续能够动态设置办理人功能，此时办理人表达式就派上用场了  

:::

## 1、特点
- 1、内置常见表达式，同时支持功能强大的spel表达式，支持扩展
- 2、支持一对一替换，同时支持多对一的替换，替换集合


## 2、内置表达式
- 1、默认办理人变量策略: `${handler1}`， `$`前缀表示默认办理人变量策略
- 2、spel（Spring Expression Language）办理人变量策略: `#{@user.evalVar(#handler2)}`，`#`前缀表示spel办理人变量策略

```java

 @SpringBootTest
public class VariableTest {

    @Test
    public void testVariable() {
        Map<String, Object> variable1 = new HashMap<>();
        variable1.put("handler", "101");
        log.info("spel办理人表达式结果:{}", ExpressionUtil.evalVariable("#{@user.evalVar(#handler)}", variable1));

        variable1.put("handler", Map.of("id", 1L));
        log.info("spel办理人表达式结果:{}", ExpressionUtil.evalVariable("#{@user.evalVar(#handler['id'])}", variable1));

        List<Task> addTasks = new ArrayList<>();
        addTasks.add(FlowEngine.newTask().setPermissionList(Arrays.asList("${handler1}"
                , "#{@user.evalVar(#handler2)}", "${handler3}", "#{@user.evalVar(#handler4)}"
                , "#{@user.evalVar(#handler5['id'])}", "role:1", "1")));
        Map<String, Object> variable = new HashMap<>();
        variable.put("handler1", Arrays.asList(4, "5", 100L));
        variable.put("handler2", 12L);
        variable.put("handler3", new Object[]{9, "10", 102L});
        variable.put("handler4", "15");
        variable.put("handler5", Map.of("id", 55L));

        // 第二个参数为流程变量，第三、四个参数为调用方指定的后续办理人及是否追加，不需要时传 null、false
        ExpressionUtil.evalVariable(addTasks, variable, null, false);
        addTasks.forEach(p -> p.getPermissionList().forEach(System.out::println));
    }
}
```

自 v2.1.2 起，执行上述 `@user.evalVar(...)` 前，需要给 `user` Bean 的 `evalVar` 方法显式授权，见[SpEL 安全接入](#_8、spel-安全接入)。流程变量优先传标量、Map / List / 数组等纯数据，不把实体或其它复杂对象作为可随意调用的表达式对象。


## 3、匹配规则
- 1、默认按照注入策略顺序，倒序匹配。比如最后注入spel策略，就先遍历spel策略，匹配上就执行。

## 4、变量替换时机
- 1、流程设计时，本节点配置办理人表达式
- 2、本节点前任意节点办理时设置，传入变量
- 3、办理完成会生成本节点任务，并且替换`flow_user`表中的表达式

> 比如B-->C, C任务设置办理人变量为`${handler1}`，B任务或者之前任务办理时传入变量`handler1=100`，则C节点办理人变量为100

## 5、可实现的效果
如下图中示例可以很容易实现 

<div><img src="/assignmentlistener.jpg" width="550px" height="450px" /></div>

## 6、条件表达式和办理人表达式区别

- 使用地方：条件表达式网关中用到，办理人表达式在办理人列表中用到。
- 替换时机：条件表达式是当前节点传入变量替换，办理人表达式在本节点前任意节点办理时替换。
- 作用：前者为了决定执行哪条节点任务，后者决定谁可以办理。

## 7、办理人选择项接口
- 通过此接口可以给办理人选择，增加默认选项比如发起人、部门领导审批之类的（待开发）

## 8、SpEL 安全接入

::: warning v2.1.2 起的兼容变化
Spring 模式 SpEL 默认不允许引用未授权 Bean。此规则同时适用于办理人、条件、票签、监听器与服务任务表达式；旧 `@bean.method(...)` 和 `#{@delegate}` 必须先授权。接口认证与表达式沙箱是两层独立防护，不能互相替代。
:::

### 8.1 授权业务方法

推荐在可审计的业务方法上声明授权：

```java
import java.util.List;
import org.dromara.warm.plugin.modes.sb.annotation.FlowExpressionBean;
import org.springframework.stereotype.Service;

@Service("user")
public class UserExpressionService {

    @FlowExpressionBean
    public List<String> evalVar(Object value) {
        return value == null ? List.of() : List.of(String.valueOf(value));
    }
}
```

- 方法级 `@FlowExpressionBean` 仅授权该方法；类级注解授权该 Bean 的全部 public 实例方法，应谨慎使用。
- 方法名授权会覆盖全部可匹配重载，必须审查所有重载、参数、返回值及业务副作用。
- 方法参数须为纯数据，或直接传入原始 `#execution` / `#listenerVariable` 上下文；不能嵌套其它 Bean 调用。方法返回值须为纯数据，不能返回可继续访问的基础设施对象。

### 8.2 服务任务委托与第三方 Bean

实现 `ServiceTaskHandler` 的服务任务 Bean，可在类上加 `@FlowExpressionBean(delegate = true)`，仅授权 `#{@beanName}` 获取委托，不开放 Bean 方法。

```java
import org.dromara.warm.flow.core.service.task.ServiceTaskContext;
import org.dromara.warm.flow.core.service.task.ServiceTaskHandler;
import org.dromara.warm.plugin.modes.sb.annotation.FlowExpressionBean;
import org.springframework.stereotype.Service;

@FlowExpressionBean(delegate = true)
@Service("orderTask")
public class OrderTask implements ServiceTaskHandler {

    @Override
    public void execute(ServiceTaskContext context) {
        context.setVariable("orderChecked", true);
    }
}
```

在 `nodeType=6` 的服务任务节点的 `nodeConfig` 中配置：

```json
{"serviceTask":{"type":"delegateExpression","expression":"#{@orderTask}"}}
```

`class` 模式使用 `handler` 填类全名，表达式模式使用 `expression`；只有 `type=expression` 支持可选 `resultVariable`。服务任务的业务结果通过上下文变量返回，不直接修改待办或流程路由；此示例中的 `setVariable` 由 Java 处理器调用，不是在 SpEL 中调用上下文方法。

第三方 Bean 无法添加注解时，可用精确 Spring Bean 名配置补充：

```yaml
warm-flow:
  spel-allowed-bean-methods:
    user:
      - evalVar
    orderTask: []
```

- `orderTask: []` 仅允许服务任务委托取得实现 `ServiceTaskHandler` 的 Bean，不允许普通表达式 / 字符串模板引用或调用它的方法。
- 注解与配置合并，同一 Bean 的方法取并集；未登记的 Bean / 方法仍会在表达式执行前失败。
- 不授权 Redis、数据库、ApplicationContext、容器、通用代理等基础设施 Bean。

### 8.3 沙箱仍然生效

允许纯数据变量、比较 / 算术、受限只读 Map / List / 数组访问、选择 / 投影、字符串模板和纯数据查询方法。构造器、类型引用、反射、任意变量对象方法、对象属性链、写入及集合变更仍拒绝。

`Collections.unmodifiable*` / `Collections.synchronized*` 只是包装底层集合的视图，可能调用自定义 / 懒加载实现，不能仅凭外层属于 JDK 就视为纯数据。沙箱在遍历和求值前拒绝这些视图，授权方法也不能把它们作为纯数据结果返回。宿主须在已审查的业务代码中从可信来源创建 `Map.copyOf` / `List.copyOf` / `Set.copyOf` 或普通 JDK 容器快照，再传入流程表达式；内容仍递归校验。复制本身会遍历来源，不能作为对不可信自定义集合的安全探测。

`#execution` / `#listenerVariable` 等复杂上下文只能作为显式授权业务方法的参数，表达式本身不能调用上下文上的方法。单一服务任务表达式可以直接返回 `ServiceTaskHandler`，但不能将该处理器继续用于运算或模板。

更完整的边界与升级说明见[SpEL 表达式安全配置](https://github.com/sgs98/warm-flow/blob/main/warm-flow-plugin/warm-flow-plugin-modes/warm-flow-plugin-modes-sb/README.md)。
