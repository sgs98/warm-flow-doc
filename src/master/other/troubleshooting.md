# 常见问题

<div class="wf-faq">



## 1、id精度丢失
**方案1：处理长度过长的Long类型**

- 只处理长度过长的Long类型，前端页面就不会丢失精度了 (感谢【Colin】提供解决方案)

- 创建一个BigNumberSerializer（用来处理超过JS数据范围的Long类型）

<details>
  <summary><span style="color: orangered;"><span style="color: orangered;">👇 代码详情 👇</span></span></summary>

```java
/**
 * 超出 JS 最大最小值 处理
 */
@JacksonStdImpl
public class BigNumberSerializer extends NumberSerializer {

    /**
     * 根据 JS Number.MAX_SAFE_INTEGER 与 Number.MIN_SAFE_INTEGER 得来
     */
    private static final long MAX_SAFE_INTEGER = 9007199254740991L;
    private static final long MIN_SAFE_INTEGER = -9007199254740991L;

    /**
     * 提供实例
     */
    public static final BigNumberSerializer INSTANCE = new BigNumberSerializer(Number.class);

    public BigNumberSerializer(Class<? extends Number> rawType) {
        super(rawType);
    }

    @Override
    public void serialize(Number value, JsonGenerator gen, SerializerProvider provider) throws IOException {
        // 超出范围 序列化位字符串
        if (value.longValue() > MIN_SAFE_INTEGER && value.longValue() < MAX_SAFE_INTEGER) {
            super.serialize(value, gen, provider);
        } else {
            gen.writeString(value.toString());
        }
    }
}
```

</details>

- 添加JacksonConfig配置全局序列化（针对所有属性），一下两种方式任选其一

<details>
  <summary><span style="color: orangered;">👇 代码详情 👇</span></summary>

```java
@Configuration
public class JacksonConfig {
    
    // 方式一  
    @Bean
    public Jackson2ObjectMapperBuilderCustomizer customizer() {
        return builder -> {
            
            ... 其他配置....
     
            JavaTimeModule javaTimeModule = new JavaTimeModule();
          
            //Long,BigInteger  转为 String 防止 js 丢失精度
            javaTimeModule.addSerializer(Long.class, BigNumberSerializer.INSTANCE);
            javaTimeModule.addSerializer(Long.TYPE, BigNumberSerializer.INSTANCE);
            javaTimeModule.addSerializer(BigInteger.class, BigNumberSerializer.INSTANCE);
            
            builder.modules(javaTimeModule);
        };
    }
    
    // 方式二
    @Bean
    public MappingJackson2HttpMessageConverter jackson2HttpMessageConverter() {
        final Jackson2ObjectMapperBuilder builder = new Jackson2ObjectMapperBuilder();
        final ObjectMapper objectMapper = builder.build();
    
         ... 其他配置....

        SimpleModule simpleModule = new SimpleModule();
        // Long,BigInteger 转为 String 防止 js 丢失精度
        simpleModule.addSerializer(Long.class, BigNumberSerializer.INSTANCE);
        simpleModule.addSerializer(Long.TYPE, BigNumberSerializer.INSTANCE);
        simpleModule.addSerializer(BigInteger.class, BigNumberSerializer.INSTANCE);
        objectMapper.registerModule(simpleModule);

        return new MappingJackson2HttpMessageConverter(objectMapper);
    }
}
```

</details>

<br>

**方案2：序列化所有long类型**

[如何处理Long类型精度丢失问题 👇点击👇](http://doc.ruoyi.vip/ruoyi/other/faq.html#%E5%A6%82%E4%BD%95%E5%A4%84%E7%90%86long%E7%B1%BB%E5%9E%8B%E7%B2%BE%E5%BA%A6%E4%B8%A2%E5%A4%B1%E9%97%AE%E9%A2%98)
<br>

**方案3：自定义id生成器**
v2.0.0 起移除了 `key_type`/`keyType` 配置，如需更换主键生成方式，可通过 `IdUtils.setInstanceNative` 注入自定义实现，详见[id生成器](../primary/idGen.md)

<br>

**方案4：自定义id生成策略**
- 参照如下文章，继承填充器接口，修改id生成方式  

[Dromara Warm-Flow工作流引擎数据库主键自增策略实现👇](https://juejin.cn/post/7402110528298074152)



## 2、流程图片中文乱码
**linux环境：安装中文字体**
- 生成的流程图中文乱码或者报错InternalError; java.lang.reflect,InvocationTargetException  

- 由于服务器上缺少中文字体，通过检查fc-list :lang=zh是否包含中文字符集（以下是存在的示例）

```shell
[root@iZbp18ilgi6s1lkbmmfo2jZ zhFonts]# fc-list :lang=zh
/usr/share/fonts/zhFonts/SIMSUN.TTC: 新宋体,NSimSun:style=常规,Regular
/usr/share/fonts/zhFonts/SIMSUN.TTC: 宋体,SimSun:style=常规,Regular
```

- [zhFonts.zip](https://gitee.com/min290/file/blob/main/warm-flow-doc/zhFonts.zip)将文件解压至/usr/share/fonts目录下，如果还不行，添加到jre的lib/fonts目录（感谢【我们好像在哪儿见过
】提供的方案）

```shell
[root@iZbp18ilgi6s1lkbmmfo2jZ fonts]# ll
总用量 8
drwxr-xr-x 2 root root 4096 5月  17 00:20 dejavu
drwxr-xr-x 2 root root 4096 5月  17 11:40 zhFonts
```
- 重启服务
<br>

**docker环境：安装中文字体**
- 以ruoyi-vue-plus-4.x中dockerfile为例，添加中文字体即可  （感谢【格调@main】提供的方案）

<div><img src="/img/0ff99854_2218307.png" alt="2、流程图片中文乱码" width="700" /></div>




## 3、initFlow()未加载

- spring开启懒加载后，导致FlowAutoConfig.initFlow()未加载。（由社区【^星^ Q】提供）  

- 删除"lazy-initialization: true",可解决问题，以下是错误示例

```yml
spring:
  main:
    allow-bean-definition-overriding: true
    lazy-initialization: true
    web-application-type: servlet
```


## 4、监听器等对象获取不到

问题出现的原理：

- 业务系统和热加载器不是同一个(热部署插件导致)
- 设置的监听器类的全限定名错误(检查监听器类全限定名)


热部署插件jrebel或者devtools导致的问题，检查是否使用热部署插件，比如spring.devtools，可以把插件关了，或者加上配置spring-devtools.properties

```properties
restart.include.flow=/org[.]dromara[.]warm
```

## 5、类型转换异常或bean注入失败
同上


## 6、导入依赖包失败

- 可尝试切换maven版本，如maven3.9.6切换为低版本3.8.2（感谢【一拳打爆常大宝】）
- 删除本地依赖，重新加载依赖
- 清除idea缓存，重启
- 使用Maven Helper插件刷新依赖

## 7、 StackOverflowError 错误
- 查看跳转线退回的，是否设置为退回类型，后续有时间再做校验

<div><img src="/img/baf394aa_2218307.png" alt="7、 StackOverflowError 错误" width="700"/></div>

## 8、 后端接收流程xml部分丢失
- 一般是xxs过滤导致，排查下接口就行或者对象就行（新版本已经不用xml）

<div><img src="/img/b693f617_2218307.png" alt="8、 后端接收流程xml部分丢失" width="700"/></div>
<div><img src="/img/de836c18_2218307.png" alt="8、 后端接收流程xml部分丢失" width="700"/></div>

## 9、 演示项目请假类型为啥使用字典
因为要在一个模块中展示不同的流程案例，所以使用字典，字典映射流程定义
<div><img src="/img/a55fbbda_2218307.png" alt="9、 演示项目请假类型为啥使用字典" width="700"/></div>

## 10、 按任务id办理和按实例id终止的区别

区别一：业务模块（请假申请）中能直接拿到流程实例id，因为业务表通常冗余了流程实例id，但是一般不会冗余任务id，而待办任务中最方便拿到任务id。
区别二：按任务id办理时必须明确办理哪一个待办，同一个流程实例存在多个待办时，需要分别办理。

WorkflowService统一门面
`complete(CompleteCommand)`：完成任务id对应的待办，推动流程继续执行
`terminate(TerminateCommand)`：按照instanceId或者taskId终止流程，二选一

TaskService待办任务
`execute(taskId, context, skipType)`：传入流程任务id，流程流转
`terminateByTaskId(taskId, context)`：传入流程任务id，终止流程
`terminateByInstanceId(instanceId, context)`：传入流程实例id，终止流程

## 11、 抄送功能怎么实现
- **2.1.0 起已内置抄送**：节点配置 `node_config.copy.handlers` 会在到达节点时自动抄送，也可通过 `FlowEngine.workflow().copy(new CopyCommand())` 或 `FlowEngine.taskService().copy(taskId, handlers, context)` 手动追加。抄送只写 `flow_his_task`（`flow_status=copy`）与 `flow_user`（`type=4`），不产生待办、不改变流程状态。
- 抄送标识通过 `PermissionHandler#resolveCopyHandlers` 展开成具体用户；展开不到任何用户时，手动抄送会抛异常。抄送人记录挂在抄送历史主键（`flow_his_task.id`）上，而不是待办主键。
- 如果业务要求抄送绑定实例、业务单据或自建表，仍可按下面两种方式自行扩展。

- 抄送存在情况可能不同，内部做不好统一，抄送人有的是绑定任务表，有的是绑定实例表，有的绑定业务id，
- 但是组件内部做，只能绑定任务表，没办法满足所有的情况。

**建议仔细实现两种做法**
- 复用内置抄送历史与 `flow_user.type=4`，按业务需要自行关联实例或业务单据，可参考 [hh-vue](https://gitee.com/min290/hh-vue.git) 和 [ruoyi-vue-plus](https://gitee.com/dromara/RuoYi-Vue-Plus.git) 的实现
- 结合节点扩展属性，设置抄送人，但是这个抄送人是保存在节点表中的ext字段里面，如果只是发送推送，那没啥影响，如果需要列表展示，需要自己获取插入到对应的表中，比如flow_user，或者自建表

## 12、 死循环
- 调用`previousNodeList`、`suffixNodeList`、 `getNextNodeList`等方法时出现死循环，检查流程跳转线，本该是退回类型的，选择了通过

## 13、 各种数据库支持
假设现在需要支持国产数据库或者其他数据，步骤如下：
- orm框架本身支持兼容这种数据库，那就支持。比如目前不修改内核情况下，`warm-flow-mybatis-plus-sb3-starter`这个肯定支持的。
- 从仓库提供的四种表结构脚本[warm-flow-all.sql](https://github.com/sgs98/warm-flow/tree/main/sql)中选出和目标数据最相似，转化成这种数据库就行了。
- 又比如mybatis需要写sql，内核需要调整，那这个肯定不支持。目前`warm-flow-mybatis-sb3-starter`对mysql和oracle支持的比较友好。

## 14、 定时任务显示已死（DEAD）怎么办

- **先看 `last_error`**：定时任务页或 `flow_event_wait.last_error` 记着最后一次失败原因，常见是启动监听器抛错、表达式解析失败、写库异常。
- **判定口径**：同一条等待记录的失败次数超过 `max_retry_count`（`timer-max-retry-count`，默认 3）即转 `DEAD`，也就是第 4 次失败；`RUNNING` 的租约过期（进程宕机 / 线程卡死）同样计一次失败。退避 10s / 30s / 60s，通常 100 秒左右走完。
- **实例级等待**（`TIMER_CATCH` / 边界 / 消息 / 错误）：调 `WorkflowService#reviveEvent(new ReviveEventCommand().setEventWaitId(id))` 或 `EventWaitService#revive(id)`。复活前会校验实例仍存在且激活、未越过该事件节点，边界事件还要求附着待办仍在。
- **定时启动 `TIMER_START`**：不支持复活——定义可能已被取代或失效，请重新发布，或「挂起 → 激活」定义，引擎会按当前定义重建记录。
- **成功会清零重试计数**：重复型事件成功重排期会清零 `retry_count`，不会把历史零散失败累计成 `DEAD`；失败 / 租约过期递增，复活同样归零。
- **`DEAD` / `CANCELLED` 不会自动清理**：只有一次性事件成功后才会删除记录，这两类终态需要宿主按保留期清理。

## 15、 设计器接口 401 / token 不生效

- **v2.1.2 起设计器数据接口默认拒绝**：必须实现 `org.dromara.warm.flow.ui.service.DesignerAuthHandler.isAuthorized()` 并注册为 Spring Bean；未实现、未登录或检查异常时设计器读取、保存、办理都返回 401。`/warm-flow-ui/**` 静态资源不受影响。
- **token 透传已移除**：`warm-flow.token-name`、URL `Authorization` 参数、localStorage token 和 `/warm-flow-ui/config` 都已删除；继续传 URL token 不会恢复旧机制。
- **身份来源**：同源 HttpOnly Cookie，或网关认证后注入的内部请求头；由 `DesignerAuthHandler` 读取。不要信任可伪造的 `X-User-Name`。
- **权限检查**：SPI 只做登录级裁决，旧 `canWrite()` / `canHandleTask()` 已移除；仍不能保存 / 办理时检查宿主网关 / 拦截器 / 方法级权限与任务权限，不要改成统一匿名放行。
- **iframe 跨域**：前后端分域时 Cookie 的 Domain / Path 要覆盖流程服务，或改由网关注入身份头。
- **请求头认证**：无可用 Cookie 时可按[内存凭证桥接](../primary/designerIntroduced.md#_4-1-iframe-内存凭证桥接)响应 `auth-request`，发送 `auth` 请求头；凭证只存内存，刷新 iframe 后需重发，401 不会自动刷新 / 重试。

## 16、 驳回后直返未生效或报错

- **配置位置**：规则写在**驳回发起节点**的 `nodeConfig.reject.afterApproval`，不是退回目标节点。`REPLAY` 或缺失为重走，`RETURN_TO_REJECTOR` 开启直返，其它非空值会报错。
- **旧业务字段**：含 `reject.afterApproval` 的历史业务对象会被识别为规则；升级前先迁移同名业务键。`schemaVersion` 不参与识别，不能用它隔离。
- **实际驳回目标**：直返按实际退回目标计算返回区间；`anyNodeSkip` / REJECT 线配置不对时会走不到预期区间。
- **分支位置**：D 仍在未完整汇聚的并行 / 包容分支内，或仍有其它节点并行待办时重走、不记录关联；D 已在完整汇聚后则允许跨已完成网关直返。不要仅凭「A 到 D 经过网关」判断必须重走。
- **不支持区间**：服务任务、事件、附着边界事件、活动事件等待和嵌套直返会明确拒绝；排他网关允许唯一一条分支到达 D，并行 / 包容返回分支必须完整汇聚。
- **事务**：实际直返需要匹配数据源的 `PlatformTransactionManager`、同实例行锁和锁内当前读取；保留宿主隔离级别，不要求 `READ_COMMITTED`，也不因 `REPEATABLE_READ` 改为重走。缺少实际事务时明确失败，不静默改路由。
- **关联变量**：运行关联在 `flow_instance.variable._wf_reject_return`，不是 `def_json`；业务方不要修改，流程结束 / 终止 / 重启后会清理。
- **旧实例 / 旧资源**：旧退回未建立合法关联时，升级不会自动补造。若仍看到旧隔离报错或分支内仍可选直返，核对宿主 jar，重建 / 同步设计器、重启宿主并重新打开页面。

## 17、 组签节点没人可办或越序不可办

- **节点配置**：`cooperate_type='group'`、`permission_flag` 为空、`node_ratio='0'`，审批组写在 `nodeConfig.groupSign`。
- **成员展开为空**：宿主 `PermissionHandler#resolveGroupHandlers` 必须把 `user:` / `dept:` / 角色展开成具体用户；展开不到人的标识会被丢弃，全部为空时该次到达失败。
- **顺序组签**：只有当前最小 `seq_no` 的组可见、可办；后续组查询待办为空、越序调用被拒绝，这是预期行为。
- **转办**：按组槽位整体替换，目标保留原 `seq_no`；目标已在审批 / 转办 / 委托队列时会被拒绝。
- **禁用动作**：组签不支持加签、减签、委托、任意跳转和自动审批；按钮隐藏不代表服务端放行，直调仍会拒绝。
- **旧引擎**：旧版本不识别 `group`，会把组签当成无办理人的或签节点；组签定义只能发布到当前版本。

## 18、 SpEL 调用业务 Bean 被拒绝

- **版本与授权**：v2.1.2 起默认拒绝未登记的 Bean / 方法；给业务方法添加 `@FlowExpressionBean`，或使用精确 Bean 名的 `warm-flow.spel-allowed-bean-methods` 配置。
- **服务任务委托**：`#{@beanName}` 需要实现 `ServiceTaskHandler`，并以类级 `@FlowExpressionBean(delegate = true)` 或空方法列表授权；委托授权不开放普通 Bean 方法。
- **数据与沙箱**：纯数据变量可以参与只读表达式，实体 / 上下文不能被直接调用；构造器、类型引用、反射和写表达式仍拒绝，不因添加注解而放开。
- **不要绕过边界**：不授权 Redis、Mapper、容器等基础设施 Bean，不关闭沙箱来兼容旧表达式。完整用法见[SpEL 安全接入](../advanced/variableStategy.md#_8、spel-安全接入)。

</div>
