# 条件表达式

::: tip
- 在执行互斥网关时候，抉择是执行哪个分支，可以通过条件表达式来判断

:::


## 1、内置表达式类型
::: tip 适用范围
第 3–10 项（gt/ge/eq/ne/lt/le/like/notLike 共 8 个比较策略）由 core 直接注册，任何模式可用；第 1 项「默认」与第 2 项「SpEL」基于 SpEL，仅由 `warm-flow-plugin-modes-sb` 在 **Spring Boot 模式**下注册，非 Spring Boot 环境不可用。
:::
- 1、默认: `default@@${flag == 5 && flag > 4}`
- 2、SpEL: `spel@@#{@user.eval(#flag)}`
- 3、大于: `gt@@flag|4`
- 4、大于等于: `ge@@flag|4`
- 5、等于: `eq@@flag|4`
- 6、不等于： `ne@@flag|4`
- 7、小于: `lt@@flag|4`
- 8、小于等于: `le@@flag|4`
- 9、包含: `like@@flag|4`
- 10、不包含: `notLike@@flag|4`
- 11、自定义表达式

::: warning v2.1.2 起的 SpEL 授权
`spel@@#{@user.eval(#flag)}` 需要显式授权 `user` Bean 的 `eval` 方法：在业务方法上添加 `@FlowExpressionBean`，或配置 `warm-flow.spel-allowed-bean-methods`。纯数据比较不需要 Bean 授权，但仍受沙箱约束；完整说明见[SpEL 安全接入](../advanced/variableStategy.md#_8、spel-安全接入)。
:::

## 2、匹配规则
- 1、常规匹配规则：`xxx@@yyy|zzz`，`xxx`为表达式类型，其中`yyy`为变量名，最后的`zzz`为变量值。
<div><img src="/img/de4b4e75_2218307.png" alt="2、匹配规则"></div>

- 2、默认表达式：`default@@${flag == 5 && flag > 4}`，其中`flag`为变量名。
> 实际上是基于spring的spel表达式简化使用，会把flag替换成#flag，然后由spel执行#flag == 5 && #flag > 4

<div><img src="/img/a10fec4f_2218307.png" alt="2、匹配规则"></div>

- 3、Spring Expression Language（SpEL）表达式: 
`spel@@#{@user.eval(#flag)}`表达式，`#flag`为变量和以下方法入参命名一致，可不设置入参。

<div><img src="/img/c29d9af5_2218307.png" alt="2、匹配规则"></div>

- 4、代码实现:

```java
import org.dromara.warm.plugin.modes.sb.annotation.FlowExpressionBean;

@Component("user")
public class User {

    /**
     * spel条件表达：判断大于等4
     * @param flag 待判断的字符串
     * @return boolean
     */
    @FlowExpressionBean
    public boolean eval(String flag) {
        BigDecimal a = new BigDecimal(flag);
        BigDecimal b = new BigDecimal("4");
        return a.compareTo(b) > 0;
    }
}

/**
 * 新增OA 请假申请
 *
 * @param testLeave OA 请假申请
 * @return 结果
 */
@Override
public int insertTestLeave(TestLeave testLeave, String flowStatus)
{
    StartCommand command = new StartCommand();
    // 业务id
    command.setBusinessId(id);
    // 流程编码
    command.setFlowCode(getFlowType(testLeave));
    // 流程变量
    Map<String, Object> variable = new HashMap<>();
    variable.put("flag", String.valueOf(testLeave.getDay()));
    command.setVariables(variable);

    WorkflowResult result = FlowEngine.workflow().start(command);
    return result.isSuccess() ? 1 : 0;
}
```
## 3、特别注意
表达式中的变量是整型，流程变量也要给整型
`${createBy == 1357280988086013951L}`: 流程变量里面也要传long类型，不然会报错。
```java
@Test
    public void testCondition() {

        Map<String, Object> variable = new HashMap<>();
        variable.put("createBy", 1357280988086013951L);
        log.info("default条件表达式结果:{}", ExpressionUtil.evalCondition
                ("default@@${createBy == 1357280988086013951L}", variable));
    }
    
    o.d.w.f.ExpressionTest - [testCondition,65] - default条件表达式结果:true
```

`${createBy == '1357280988086013951'}`: 如果右边的值是字符串，那需要用单引号包起来，否则会报错。
```java
@Test
    public void testCondition() {

        Map<String, Object> variable = new HashMap<>();
        variable.put("createBy", "1357280988086013951");
        log.info("default条件表达式结果:{}", ExpressionUtil.evalCondition
                ("default@@${createBy == '1357280988086013951'}", variable));

    }
    
    o.d.w.f.ExpressionTest - [testCondition,65] - default条件表达式结果:true
```
