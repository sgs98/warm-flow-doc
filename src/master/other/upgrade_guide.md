# 升级指南

<div class="wf-timeline">


### 注意事项
::: warning
- 更新脚本在项目里面的 [Sql](https://github.com/sgs98/warm-flow/tree/main/sql/mysql/v1-upgrade)文件下，对应数据库类型，对应版本号
- 当前仓库提供 MySQL、Oracle、PostgreSQL、SQL Server 四种数据库的全量脚本；升级脚本以 MySQL 为主，其他数据库请根据对应方言转换
- 如果二开设计器，请自行手动同步
- 未提到的版本号升级，就只需要改动jar包版本号，如v1.7.6 --> v1.7.7

:::
### v2.1.3
本版已于 2026-12-14 发布。本节说明相对 `2.1.2` 的增量及跨版本升级要求。

- **从 2.1.2 升级**：同步更新 core、ORM、starter、模式插件与 UI 插件到 `2.1.3`，无需新增数据库迁移。主要修复设计器办理人回显、节点切换的异步覆盖、扩展页签校验及窄面板页签箭头布局。
- **从 2.1.1 直接升级**：必须先完成下方 [v2.1.2](#v2-1-2) 的全部迁移，包括 `flow_user.seq_no`、`flow_node.cooperate_type`、设计器鉴权与 SpEL 授权；不能只替换 jar。更早版本还须按原版本章节完成之前的迁移。
- **数据库脚本**：本版没有 `warm-flow_2.1.3.sql`。缺少上述两列的旧库仍使用 [`warm-flow_2.1.2.sql`](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.1.2.sql)，已完成迁移的库不要重复执行。
- **二开设计器**：同步前端修复，执行 `yarn build:prod` → `yarn sync:plugin`，再安装 UI 插件；只更新 Vue 源码或 Maven 版本号不会自动重建内置资源。
- **验证重点**：经典 / 仿钉钉两种模式分别检查节点切换后的办理人回显、窄面板页签切换及滚动箭头、扩展属性校验失败定位；保留原有鉴权、组签 / 顺签、直返及事务回滚回归。

### v2.1.2

本版已于 2026-12-14 发布。以下是从 `2.1.1` 升级的完整要求；直接升级到 `2.1.3` 时同样适用，不因跳过版本而省略。

::: warning 本次存在破坏性变更，升级前请先阅读本节
- **设计器认证**：宿主必须注册 `DesignerAuthHandler` Bean，当前接口只有 `boolean isAuthorized()`。未配置、返回 `false` 或认证异常时，`/warm-flow/**` 数据接口拒绝；`/warm-flow-ui/**` 静态资源可匿名访问。保存 / 表单写入 / 发布与直接办理的细粒度权限由宿主网关、拦截器或业务接口继续把关，不能仅依赖登录检查。
- **旧预览实现迁移**：`canWrite()` / `canHandleTask()` 已从 SPI 移除，旧实现的这两个 `@Override` 需删除；相应授权迁移到宿主权限层，不能直接丢掉原来的流程管理员 / 任务办理权限校验。
- **历史透传移除**：删除 `warm-flow.ui.token-name` / `warm-flow.token-name`、URL / localStorage token 透传、`WarmFlow.tokenName` / `WarmFlowVo.tokenNameList`、`WarmFlow.framework` / `FrameworkType` 与 `/warm-flow-ui/config`。同源 Cookie 仍自动携带；无可用 Cookie 的请求头认证改接[内存凭证桥接](../primary/designerIntroduced.md#_4-1-iframe-内存凭证桥接)，不把凭证写回 URL。
- **SpEL 授权**：原有任意 `@bean.method(...)`、服务任务委托 `#{@beanName}` 需用 `@FlowExpressionBean` 或 `warm-flow.spel-allowed-bean-methods` 显式授权；构造器、类型引用、反射、任意对象方法与写表达式仍拒绝。上线前审查业务入口及全部同名重载，见[表达式安全接入](../advanced/variableStategy.md#_8、spel-安全接入)。
- **SpEL 集合快照**：`Collections.unmodifiable*` / `Collections.synchronized*` 包装视图不再作为纯数据放行，避免预检 / 求值调用底层自定义实现。宿主应在可信业务代码中准备纯数据快照；不要仅为恢复旧视图而放宽沙箱。
- **数据库**：旧库必须补齐 `flow_user.seq_no` 与 `flow_node.cooperate_type` 两列。MySQL 使用 [`warm-flow_2.1.2.sql`](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.1.2.sql)，Oracle / PostgreSQL / SQL Server 使用该脚本内的对应方言。实体与常规查询已读取新字段，**即使暂不使用组签 / 顺序会签也不能省略**；已有两列的库不要重复执行，首次建库使用对应全量脚本即可。存量数据保持 `NULL`，不回填；旧任务按并行处理，旧定义仍兼容 `@@sequence` 后缀。
- **新增能力（组签）**：节点 `cooperate_type='group'` + `node_config.groupSign`，组内任一成员通过即该组完成，全部组通过才流转；组签节点不支持加签、减签、委托、任意跳转和自动审批，旧引擎不识别 `group`，只能发布到当前版本。
- **新增能力（顺序会签）**：节点 `cooperate_type='sequence'`，`flow_user.seq_no` 记录顺序位；只有当前位可见、可办，越序调用拒绝。
- **驳回后直返**：配置在驳回发起节点 `nodeConfig.reject.afterApproval=RETURN_TO_REJECTOR`，不是退回目标节点。同名业务 `reject.afterApproval` 会被解释为规则，升级前先检查 / 迁移；`schemaVersion` 不隔离识别。D 在未完整汇聚的并行 / 包容分支内时重走；D 在完整汇聚后时允许跨已完成网关直返，排他网关要求唯一一条分支通往 D。
- **事务兼容**：实际直返需要匹配数据源的事务管理器、同实例行锁与锁内当前读取，通过 `REQUIRED` 与业务整体提交 / 回滚；**保留宿主隔离级别，不检查或强制 `READ_COMMITTED`，不因 `REPEATABLE_READ` 改为重走**。缺少实际事务时直返明确失败，没有运行关联的启动和普通办理保持兼容。
- **新增能力（终态实例重启）**：`WorkflowService#restart(RestartCommand)` 将 `finish` / `termination` / `invalid` 实例恢复到指定普通人工节点；原 `reset(ResetCommand)` 保留但已废弃。`TaskStatus` 新增 `restart`，对任务状态做穷举 `switch` 表达式的宿主需补分支。
- **重启状态与权限**：实例默认恢复为 `waiting`，重启审计历史默认记 `restart`（`task_id=-1`），不要按实例 `flow_status='restart'` 查询重启成功。定义与实例须激活且无待办；重启接口的操作权限由宿主校验。
- **重启事务接入**：配置匹配数据源的事务管理器后，四套 starter 的内置 `WorkflowService` 为 `restart` / 废弃 `reset` 包装同实例锁和 `REQUIRED` 事务；自定义替换或无事务管理器的接入须自行保证原子性，不能只依赖节点检查。
- **事件并发**：MyBatis 与 MyBatis-Plus 的 SB3 / SB4 事件处理器在同一事务和实例锁内执行推进及完成回调，避免与挂起 / 人工办理并发时覆盖实例状态；自定义 `EventTaskHandler` 也须遵守该协议。保留宿主隔离级别，不要求 `READ_COMMITTED`。
- **Demo 登录**：Demo 前端改为登录后 HttpOnly Cookie 会话，`X-User-Name` 与 body `user` 不再作为身份来源；仅演示工程行为，不影响引擎 SDK 接入方。
:::

#### 从 2.1.1 升级的实际操作

| 顺序 | 要检查和执行的事项 | 什么时候必须做 |
| --- | --- | --- |
| 1 | 备份数据库、流程定义与当前依赖版本；若从 `2.1.0` 或更早版本升级，先按旧版本章节逐版完成迁移。 | 所有生产升级 |
| 2 | 将 `flow_user.seq_no`、`flow_node.cooperate_type` 两列加入旧库。MySQL 执行 [`warm-flow_2.1.2.sql`](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.1.2.sql)；其它数据库按脚本内对应方言执行。先检查列是否已存在，避免重复添加。 | 所有旧库，即使暂不启用组签 / 顺序会签 |
| 3 | 同步 `core`、所用 ORM、SB3 / SB4 starter、模式插件、JSON 插件及 UI 插件为同一版本；自定义 ORM 要映射新增的 `seq_no`、`cooperate_type`，自定义 `WorkflowService` 要实现新增的 `restart`。 | 所有 SDK 集成；自定义适配按需 |
| 4 | 实现并注册 `DesignerAuthHandler.isAuthorized()` Bean。删除 `canWrite()` / `canHandleTask()` 的旧 SPI 实现；把读写、发布、办理等细粒度权限迁到宿主权限层，同时清理 token-name、URL / localStorage token 和旧框架识别配置。 | 使用设计器接口 |
| 5 | 搜索所有流程定义、服务任务和监听器 SpEL：给实际调用的业务 Bean / 方法加 `@FlowExpressionBean`，或配置 `warm-flow.spel-allowed-bean-methods`；包装集合视图改为可信代码生成的纯数据快照。 | 使用 SpEL、表达式办理人 / 条件或服务任务委托 |
| 6 | 将终态恢复调用从 `reset(ResetCommand)` 迁到 `restart(RestartCommand)`；检查穷举 `TaskStatus` 的 `switch` 是否补上 `RESTART`。旧 `reset` 暂保留为废弃兼容入口。 | 使用终态实例恢复或自行穷举状态 |
| 7 | 若使用请求头认证的 iframe 设计器，宿主按 `postMessage` 的 `auth-request` / `auth` 协议提供并整体替换认证请求头；不要再把凭证放在 URL 或 localStorage。 | iframe 不能依赖同源 Cookie |
| 8 | 二开设计器先运行 `yarn build:prod`、`yarn sync:plugin`，再构建 / 安装 UI 插件；Maven 不会自动编译 Vue 源码。 | 修改或单独分发设计器源码 |
| 9 | 在预发用新实例验证顺序会签、组签、驳回直返、重启、认证与 SpEL；确认旧定义的 `@@sequence` 仍按兼容规则运行。 | 上线前回归 |

#### 代码与流程适配说明

##### 设计器权限 SPI 接入

`DesignerAuthHandler` 位于 `org.dromara.warm.flow.ui.service`，是设计器后端提供给宿主的登录态鉴权 SPI。它只有一个抽象方法 `boolean isAuthorized()`，宿主实现后注册为 Spring Bean。以下示例适用于已接入 Sa-Token 的宿主；其它认证框架请替换方法内的登录态检查，无需给 SDK 增加认证依赖：

```java
import cn.dev33.satoken.stp.StpUtil;
import org.dromara.warm.flow.ui.service.DesignerAuthHandler;
import org.springframework.stereotype.Component;

@Component
public class DesignerAuthHandlerImpl implements DesignerAuthHandler {

    @Override
    public boolean isAuthorized() {
        return StpUtil.isLogin();
    }
}
```

该方法在每个 `/warm-flow/**` 数据接口请求中执行。返回 `true` 表示请求已有可信身份；返回 `false`、未注册实现或认证检查异常时拒绝请求。静态资源 `/warm-flow-ui/**` 不经过此 SPI。SDK 不规定身份来源，单体应用可检查服务端 Session / Cookie，会话分域或微服务可读取网关验证后注入的内部请求头；不要直接信任客户端可任意伪造的用户名请求头。

这个 SPI 只回答“当前请求是否已登录”，不负责区分读、保存、发布或办理权限。升级前若旧实现含 `canWrite()` / `canHandleTask()`，需从 SPI 实现中移除，并把相应的流程管理员、设计器写入、发布权限放在宿主网关 / 拦截器 / 方法权限中；直接办理还要校验当前身份是否有权办理目标任务。Cookie 会话的写接口同时配置 CSRF 或等效防护。无法继续提供可靠登录态检查时，不要返回 `true` 放行。

- **组签 / 顺序会签**：只有要新建这两种节点时才需调整流程定义；数据库两列仍是引擎统一映射字段，不能因暂时不用功能而省略。旧的 `@@sequence` 配置继续兼容。组签节点不支持加签、减签、委托、任意跳转和自动审批。
- **驳回后直返**：不改数据库。规则写在被驳回节点（发起退回的节点）`nodeConfig.reject.afterApproval`，值为 `RETURN_TO_REJECTOR`。升级前检查同名业务 JSON 属性，避免被误识别为引擎规则。分支尚未完整汇聚时运行时按原路径重走；已经退回、但升级前没有建立关联的实例不会自动补出直返关系。
- **事务和自定义接入**：内置四套 starter 已为直返与重启提供同实例锁及事务处理；直返不要求 `READ_COMMITTED`，但必须有匹配数据源的事务管理器并处于实际事务中。自定义 `WorkflowService` / ORM / 事件处理器需自行遵守原子性、同实例锁及锁内当前读约定。
- **状态与历史**：本次新增 `TaskStatus.RESTART`；重启后实例状态默认为 `waiting`，`restart` 写在 `task_id=-1` 的审计历史，不要用实例状态 `restart` 判断重启成功。终止归档历史仍可能出现任务状态字典外的 `termination`。
- **仅使用 Demo 的项目**：Demo 登录改用 HttpOnly Cookie；这是示例应用的认证方式，不要求 SDK 集成方照搬。若基于 Demo 二开，需移除把 `X-User-Name` 或请求体 `user` 当作身份凭证的逻辑。

数据库迁移脚本只增加两列，不会自动改流程定义或搬迁业务数据。没有这些列时不要先启动新版本再等待查询报错；已有两列则跳过脚本。脚本注释附有各方言语句及回滚参考，回滚会删除列及其数据。

驳回直返本身不新增表或字段。自定义 core / ORM 集成须自行遵守同实例锁与锁内当前读取协议，不能用外层旧快照覆盖实例保留变量。

#### 回退前注意

保留升级前的 jar、数据库备份与定义导出。旧引擎不识别 `group` 等新配置，不能将新定义 / 新任务直接交给旧版本继续办理；仅回退 jar 或删除新增列不保证兼容。迁移脚本的回滚语句会删除 `seq_no` / `cooperate_type` 数据，执行前须停写、备份，并在预发确认恢复路径。

### v2.1.1

设计器鉴权、组签 / 显式顺序会签、驳回直返和终态重启在 `2.1.2` 引入，请阅读 [v2.1.2 升级说明](#v2-1-2)；直接升级到 `2.1.3` 时也须完成这些迁移。

- **新增能力（事件等待复活）**：`WorkflowService#reviveEvent(ReviveEventCommand)` / `EventWaitService#revive(Long id)` 只把 `DEAD` 置回 `WAITING`——重试计数归零、清空 `retry_at` / 租约，定时类事件按触发器从当前时间重排期，`last_error` 保留死亡原因；`CANCELLED` 与 `TIMER_START` 不支持复活（后者请重新发布或挂起后激活定义）。
- **自定义 ORM 适配需要留意**：`FlowEventWaitDao#revive(id, version, now, nextTriggerAt)` 提供默认实现，未适配的实现在调用复活时抛「未适配事件等待复活」，其余定时 / 消息 / 错误事件功能不受影响；自实现 DAO 请按 `id + version + status = DEAD` 条件补齐。
- **行为变更（任务状态维度收口）**：新建待办的 `flow_task.flow_status` 不再跟随实例状态。此前定时启动等「实例已进入 `waiting`、同时创建首个待办」的链路会把实例码 `waiting` 直接写进待办行，现只按任务维度推导，普通审批节点的待办固定 `pending`；审批留痕 `flow_his_task.flow_status` 同理，只记任务维度编码，不再回落实例状态。
- **查询口径要改**：按 `flow_status = 'waiting'` 查待办或已办的宿主 SQL，改查 `pending`；实例进展一律读 `flow_instance.flow_status`。
- **行为变更（撤回归档）**：被撤回归档的 `flow_his_task.flow_status` 由 2.1.0 的 `cancel` 改为按退回语义推导的 `back`；实例维度仍是 `cancel`。因此上文 [v2.1.0](#v2-1-0) 迁移表里「撤回归档可能写 `cancel`，是任务维度唯一会出现的实例码」这句从 2.1.1 起不再成立——任务维度目前的例外是**终止归档仍写实例终态码 `termination`**，宿主字典需为它保留标签。
- **存量数据**：2.1.0 上已经落库的被污染数据（`flow_task.flow_status` 落成 `waiting` 等实例码）引擎不会自动修正，需要宿主自行按实例状态回填；新发起的流程不再产生。
- **设计器**：节点扩展属性的长标签改为固定列宽折行显示（原先被面板裁掉左半截），单选 / 多选选项超长省略并悬浮显示全文；二开设计器请自行同步。
- **重复型事件**：成功重排期会清零 `retry_count`，历史零散失败不会累计成 `DEAD`；租约过期仍计一次失败。

### v2.1.0
::: warning 本次存在破坏性变更，升级前请先阅读本节
- **新增能力**：节点默认流程变量 `node_config.variables`，**任何节点**都可配置，走到该节点时只补缺失的变量，不覆盖办理时传入的同名变量；原先写在 `node_config.event.variables` 的旧 JSON 读不到新位置时会自动回落，**存量定义无需迁移**。用法见[流程事件与内置定时器](../advanced/event.md)。
- **状态枚举拆分**：`FlowStatus` 只保留实例状态，`PASS` / `INVALID` / `TASK_BACK` 已移除，任务维度改用新增的 `TaskStatus`（`pending` 待审批、`pass` 通过、`auto_pass` 自动审批、`back` 退回、`invalid` 失效、`take_back` 拿回、`copy` 抄送）；`CooperateType` 只保留协作动作（`none` / `transfer` / `delegate` / `add_signer` / `remove_signer`）。
- **扩展点更名**：`FlowStatusMapper` 改为 `StatusMapper`（新增 `taskStatus` / `cooperateStatus` 两个维度），注册方法 `FlowEngine.setFlowStatusMapper` 改为 `setStatusMapper`，配置项 `flow-status-mapper-path` 改为 `status-mapper-path`；使用文档见[自定义流程状态](../enhance/customstatus.md)。
- **落库编码变更（破坏性）**：实例、任务、协作三个维度都改为小写英文编码，不再使用数字。升级前必须执行对应数据库脚本并迁移存量数据；只改 jar 版本会导致引擎按新编码查不到旧数据。
- **行为变更**：实例状态不再复制落点待办的状态码，改由语义推导（结束→已完成、退回→已退回、其余→审批中），自定义映射后实例与任务两套编码不会互相串列。
- **行为变更**：流程结束时未办待办由「静默删除」改为按「失效」归档进 `flow_his_task`（历史列表会多出失效记录）；结束事件（终止结束 / 消息结束）另写一条 `task_id=0` 的留痕记录。
- **行为变更**：终止结束事件（`TERMINATE_END`）的实例状态由「已完成」改为**「终止」**（内置码 `termination`），消息结束与普通完成仍为「已完成」（`finish`）；自定义映射下分别取 `StatusMapper.instanceStatus(FlowStatus.TERMINATE)` 与 `instanceStatus(FlowStatus.FINISHED)`；若统计「完成量」需要包含终止单，请把「终止」显式计入。
- **行为变更**：普通完成现在会取消本实例的事件等待记录，完成后不再残留僵尸等待。
- **行为变更**：`revoke` 后实例状态固定为 `cancel`（撤销不是终态，会回到发起节点并重建待办）；退回仍为 `back`。
- **接口与扩展点**：新增 `WorkflowService#copy(CopyCommand)`、`waitingEvents`、`pageEventWaits` / `listEventWaits` / `countEventWaits` / `getEventWait`，新增 `EventPublisher` 服务扩展点；`core.handler` / `core.listener` 包已收口到 `core.spi`，`core.strategy.DefaultHandlerStrategy`、`core.dto.ValueHolder` 等包路径同步调整，具体以源码为准。
- **数据库**：新增 `flow_event_wait` 表；`flow_node` 新增 `node_config`、`event_type`、`event_name`、`attached_to_node_code`、`interrupting`；`flow_his_task` 新增 `node_config`；`flow_definition` 新增 `def_config`；`flow_user.type` 新增 `4`（抄送人），`associated` 对抄送记录改存 `flow_his_task.id`。

**存量数据迁移（必须执行）**

MySQL 升级脚本已包含列类型调整和末尾的存量数据迁移，请**整篇按顺序执行**，不要只摘取 `UPDATE` 语句：

[`sql/mysql/v1-upgrade/warm-flow_2.1.0.sql`](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.1.0.sql)

| 维度 | 旧数字码 → 2.1.0 编码 |
| --- | --- |
| 实例 `flow_instance.flow_status` | `0→draft`、`1→waiting`、`4→termination`、`5→invalid`、`6→cancel`、`8→finish`、`9→back`、`12→restart`；已移除的 `7→waiting`（取回归任务维度）、`13→draft`（暂存并入待提交） |
| 任务 `flow_task.flow_status` | `1→pending`、`2→pass`、`8→pass`（结束留痕按通过归档）、`9→back`、`10→invalid`、`11→take_back` |
| 任务 `flow_his_task.flow_status` | 同上；撤回归档记录可能写 `cancel`，这是任务维度唯一会出现的实例码 |
| 协作 `flow_his_task.cooperate_type` | `0/1→none`、`2→transfer`、`3→delegate`、`6→add_signer`、`7→remove_signer`；`4/5→none`（会签 / 票签改由 `node_ratio` 表达，迁移后原信息丢失） |

Oracle、PostgreSQL、SQL Server 当前提供的是全量脚本，没有对应的 2.1.0 增量脚本，请按上表转换为对应方言后迁移；执行前先备份，并在预发环境核对行数与关键状态。宿主中按旧数字码写的查询、统计和报表 SQL 也要一并修改。
:::

### v2.0.1
- **表结构变更**：`flow_instance.node_code` 由 `varchar(40)` 扩至 `varchar(100)`，MySQL 需执行 [warm-flow_2.0.1.sql](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.0.1.sql)：

  ```sql
  ALTER TABLE `flow_instance` MODIFY COLUMN `node_code` varchar(100) NOT NULL COMMENT '流程节点编码';
  ```

  Oracle 原本即为 `VARCHAR2(100)`，无需处理；PostgreSQL、SQL Server 请按对应方言转换。
- **行为变更**：已发布或已失效的流程定义不可再通过 `saveDef` 就地改图（返回「请复制新版本后编辑」），发布前会校验持久化流程图结构，依赖就地编辑已发布定义的集成方需改为复制新版本。
- **行为变更**：`unPublish` 对不存在的流程定义由静默返回 `false` 改为抛出「流程定义不存在」异常，依赖该返回值的调用方需改为异常处理。

### v2.0.0
::: warning 本次为大版本升级，存在破坏性变更，升级前请先阅读本节
- **Maven 坐标迁移**：groupId 由 `org.dromara.warm` 迁移为 `io.github.sgs98`（如 `io.github.sgs98:warm-flow-mybatis-plus-sb3-starter`），升级时请一并修改依赖 groupId，否则会继续解析到 1.8.9 版本
- **JDK 基线升级**：从 Java8 升级到 **JDK 17**，兼容 Java17、Java21，请先确认业务系统已升级到 JDK 17 及以上
- **移除 springboot2 适配**：`warm-flow-mybatis-sb-starter`、`warm-flow-mybatis-plus-sb-starter` 已删除，springboot3 请改用 `warm-flow-mybatis-sb3-starter`、`warm-flow-mybatis-plus-sb3-starter`，springboot4 用对应的 sb4 starter
- **移除 solon 适配**：solon 相关的 starter、表达式实现和设计器插件包均已移除
- **移除 easy-query 扩展包**：如需使用，请由社区自行扩展
- **流程操作接口重构**：新增统一门面 `FlowEngine.workflow()`（`WorkflowService`）+ 各操作命令（`StartCommand`、`CompleteCommand`、`RejectCommand`、`JumpCommand`、`RevokeCommand`、`TerminateCommand`、`TransferCommand`、`DelegateCommand`、`AddSignerCommand`、`RemoveSignerCommand`），统一返回 `WorkflowResult`；原 `FlowParams` 参数对象已删除，请参考[接口文档](../primary/api.md)迁移
- **移除 id 生成器配置**：`key_type`/`keyType` 配置已删除，主键生成策略由所用 orm 扩展包决定（见[id生成器](../primary/idGen.md)）
- **移除 JPA 配置**：`jpa_persistence_provider` 配置已删除
- **逻辑删除默认值变更**：2.0 起 `warm-flow.logic-delete` 默认由 `false`（物理删除）改为 `true`（逻辑删除），`warm-flow.logic-delete-value` 默认由 `2` 改为 `1`（与 MyBatis-Plus 对齐）。如果 1.8.x 已手工开启逻辑删除且库中已删除数据为 `del_flag='2'`，升级后需先将旧数据迁移为 `del_flag='1'`，否则已删除数据会被查询出来：

  ```sql
  UPDATE flow_definition SET del_flag = '1' WHERE del_flag = '2';
  UPDATE flow_node SET del_flag = '1' WHERE del_flag = '2';
  UPDATE flow_skip SET del_flag = '1' WHERE del_flag = '2';
  UPDATE flow_instance SET del_flag = '1' WHERE del_flag = '2';
  UPDATE flow_task SET del_flag = '1' WHERE del_flag = '2';
  UPDATE flow_his_task SET del_flag = '1' WHERE del_flag = '2';
  UPDATE flow_user SET del_flag = '1' WHERE del_flag = '2';
  ```

  未开启过逻辑删除（或已删除数据为 `del_flag='1'`）的库无需迁移；1.8.x 里关闭逻辑删除走物理删除的库也无影响。
- 如果二开设计器，请自行手动同步，就不一一列举，参考工作流引擎源码中`warm-flow/warm-flow-ui`文件夹的提交记录
:::

</div>
