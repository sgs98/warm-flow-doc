# 计划/日志

<div class="wf-timeline">



## 未来发布计划

### vx.x.x

- 流程图合法性检验
- 子流程
- 动态修改流程
- 并行任务驳回支持多个任务
- 设计器可支持新增额外的文本
- 自定义节点类型（自动审批）


## 更新日志
### v2.1.3  2026-12-14

::: tip 发布准备
`2.1.3` 是基于 `2.1.2` 的修复版本，以下为本版新增修复，不替代下方 `2.1.2` 的完整变更说明。
:::

- [升级指南](./upgrade_guide.md#v2-1-3)
- fix：修复设计器切换中间节点后办理人回显为空，兼容数组与 `@@` 分隔配置，防止旧节点异步查询结果覆盖当前节点。
- fix：修复节点扩展页签校验的组件实例引用，校验失败时停留在对应页签。
- update：优化窄属性面板的页签滚动箭头，居中且不遮挡页签，并补充暗色与键盘焦点样式。
- 版本：Maven 各模块、设计器与 Demo 依赖统一为 `2.1.3`。
- 数据库：相对 `2.1.2` 无新增表结构变更，不新增升级脚本；从 `2.1.1` 或更早版本升级仍须完成下方 `2.1.2` 的字段、鉴权与 SpEL 迁移。

### v2.1.2  2026-12-14

::: warning 从 2.1.1 升级不只是更换版本号
本版包含 `2.1.1..2.1.2` 的 24 次提交：组签 / 顺序会签、终态重启、驳回直返、设计器强制鉴权与凭证桥接、SpEL 安全授权及事件并发修复。数据库新增两列，认证和表达式接入存在破坏性变化，升级到 `2.1.2` 或直接升级到 `2.1.3` 均须完成相应迁移。
:::

#### 升级时需要做什么

- **必须做**：旧库增加 `flow_user.seq_no` 与 `flow_node.cooperate_type`；升级所有 warm-flow 模块到同一版本；设计器接入 `DesignerAuthHandler.isAuthorized()` 并把原细粒度权限迁到宿主权限层；清理旧 token-name / URL token 用法；审查并显式授权仍在使用的 SpEL Bean / 方法。
- **按使用情况做**：终态恢复调用迁到 `restart(RestartCommand)`；iframe 请求头认证接入 `postMessage` 凭证桥接；自定义 ORM / WorkflowService / EventTaskHandler 同步新增字段、接口与并发事务约定；二开设计器重建并同步静态资源。
- **无需为 2.1.2 额外做**：不需要为组签、顺序会签、驳回直返或终态重启另建表；直返配置本身不需要数据库字段。仅 Demo 用户需要关注示例应用的 HttpOnly Cookie 登录改动。
- **若从 2.1.1 直升 2.1.3**：仍执行本节全部必做项及 [`warm-flow_2.1.2.sql`](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.1.2.sql)（仅当旧库缺少两列）；`2.1.3` 本身没有新增 SQL。逐项操作与条件详见[升级指南](./upgrade_guide.md#v2-1-2)。

- [升级指南](./upgrade_guide.md#v2-1-2)
- **破坏性变更（设计器认证）**：`/warm-flow/**` 数据接口默认拒绝，宿主必须注册 `DesignerAuthHandler` Bean；SPI 仅保留 `boolean isAuthorized()`，统一检查登录态。保存、表单写入与直接办理的细粒度权限由宿主负责，旧预览实现的 `canWrite()` / `canHandleTask()` 不再作为裁决点。
- **破坏性变更（历史透传移除）**：删除 `warm-flow.token-name`、URL / localStorage token 透传、`WarmFlow.tokenName` / `WarmFlowVo.tokenNameList`、`WarmFlow.framework` / `FrameworkType` 与 `/warm-flow-ui/config`；同源 Cookie 继续使用，请求头认证可按下述桥接协议接入。
- **破坏性变更（SpEL 安全边界）**：默认拒绝未授权 Spring Bean、构造器 / 类型引用 / 反射 / 任意对象方法与写表达式。旧 `@bean.method(...)`、服务任务委托 `#{@beanName}` 需显式授权，见[表达式安全接入](../advanced/variableStategy.md#_8、spel-安全接入)。
- feat：支持 `@FlowExpressionBean` 注解授权业务方法与服务任务委托，也可用 `warm-flow.spel-allowed-bean-methods` 精确补充第三方 Bean；授权不解除沙箱与宿主接口权限限制。
- feat：新增组签 `cooperateType=group`，组内或签、全部组完成后流转，支持组间并行 / 顺序和组槽一人或多人转办。
- feat：顺序会签的完成规则与办理顺序分离，`cooperateType=sequence`、`flow_user.seq_no` 记录顺序位，只有当前位可见、可办；兼容旧 `@@sequence` 后缀。
- feat：新增终态实例重启 `WorkflowService#restart(RestartCommand)`（原 `reset` 废弃保留）与 `TaskStatus.RESTART`；每次重启新增目标待办与一条 `task_id=-1` 审计历史，旧历史不变。
- feat：新增[驳回后直返](../primary/reject_return.md)，D 配置 `RETURN_TO_REJECTOR` 后驳回 A，A 整节点办结直接生成 D 新待办；中间普通 / 会签 / 票签 / 顺签 / 组签节点不重建本轮待办和历史，运行关联只存实例变量 `_wf_reject_return`。
- fix：驳回发起节点位于未完整汇聚的并行 / 包容分支内时，只允许按原流程逐步重走；完整汇聚后的节点允许跨已完成网关直返。修复部分汇聚、嵌套与循环拓扑误判。
- fix：驳回直返保留宿主隔离级别，不检查或强制 `READ_COMMITTED`，也不因 `REPEATABLE_READ` 改为重走；同实例行锁、锁内当前读取与 `REQUIRED` 事务保障整体回滚，缺少实际事务时明确失败。
- fix：补齐 MyBatis SB3 / SB4 事件处理器的同实例锁与锁内当前读取，推进和等待完成回调共享作用域，修复事件并发覆盖已提交挂起状态的问题；与 MyBatis-Plus 对齐。
- fix：SpEL 不再把只读 / 同步包装视图当作纯数据，拒绝前不遍历或调用底层自定义 Map / Collection；可信的普通 JDK 容器和不可变数据快照保持支持。
- fix：协作节点部分办理、委派交回意见不提前消费直返关联；修复一票否决清理误删本次新待办、自动节点推进遗漏任务及旧关联重走时误用直返事件门禁。
- feat：设计器 / 流程图支持 `postMessage` 内存凭证桥接，`auth-request` 请求凭证、`auth` 整体替换请求头；不把 token 放回 URL / localStorage，服务端仍负责验证凭证。
- fix：设计器按最新网关规则禁用分支内直返，节点改名与拓扑调整后同步判定；修复仿钉钉 SVG 阴影类型导致画布空白、侧栏收起后横向溢出与坐标错位。
- update：二开设计器提供 `yarn build:prod` → `yarn sync:plugin` → Maven 安装的资源同步步骤；过期 `dist` 拒绝同步，避免宿主仍加载旧页面。
- update：Demo 接入 HttpOnly Cookie 登录认证，未登录访问 `/api/**` 与 `/warm-flow/**` 返回 401；Demo 行为不替代 SDK 宿主自己的认证体系。
- 数据库：旧库必须补齐 `flow_user.seq_no` 与 `flow_node.cooperate_type`；MySQL 执行 [`warm-flow_2.1.2.sql`](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.1.2.sql)，其它数据库使用该脚本内的对应方言。实体 / 查询已读取新列，不是只有启用组签时才需要迁移；已迁移的库不要重复执行。
- 升级检查：同步 core、ORM、starter、模式插件和设计器版本，先在预发核对旧定义、组签 / 顺签、跨网关直返、业务回滚与认证权限；发布不会自动执行数据库迁移。

### v2.1.1  2026-10-28
- [升级指南](./upgrade_guide.md#v2-1-1)
- feat：新增事件等待记录复活能力 `WorkflowService#reviveEvent(ReviveEventCommand)` / `EventWaitService#revive(Long id)`
- feat：复活只允许 `DEAD → WAITING`，重试计数归零、清空租约、定时类事件按触发器重排期，`last_error` 保留死亡原因
- feat：复活前校验目标仍有效——实例存在且激活、未越过事件节点；边界事件要求附着待办仍存在；`CANCELLED` 与 `TIMER_START` 不支持复活
- update：Demo 定时任务页对 `DEAD` 记录提供「复活」操作，接口 `POST /api/event-waits/{id}/revive`
- 注意：定时任务转 `DEAD` 的口径是「同一条记录当前重试计数超过 `timer-max-retry-count`（默认 3，即第 4 次失败）」，`RUNNING` 租约过期同样按一次失败计入；重复型事件成功重排期会清零 `retry_count`，不把历史零散失败累计成 `DEAD`
- docs：新增「定时任务 `DEAD` 判定与救活」（事件章节 11.2）与常见问题「定时任务显示已死（DEAD）怎么办」
- fix：撤回发起人校验补判 `ignore`——系统调用 / 超管代撤销不再因「非发起人」被拒，与 `ignorePermission` 口径一致
- fix：跳过权限不再强制访问 `PermissionHandler`——`ignore` 完全不接触处理器、`ignorePermission` 只跳过权限集合；未传操作人时回落 `warm-flow.system-handler`，修复任务补偿 / 定时推进的历史审批人为空
- fix：重复型定时事件成功重排期时清零 `retry_count`，不再把历史上的零散失败累加成 `DEAD`
- docs：事件章节 11.2 补充 `DEAD` / `CANCELLED` 终态记录的清理 SQL（含各方言时间条件）
- fix：新建待办的 `flow_task.flow_status` 不再跟随实例状态——定时启动等「实例已进入 `waiting`、同时创建首个待办」的链路，此前会把实例码 `waiting` 直接写进待办行，现只按任务维度推导（普通审批节点为 `pending`）
- fix：审批留痕 `flow_his_task.flow_status` 只记任务维度编码（办理 / 转办 / 委派 / 加签减签 / 会签票签），不再回落实例状态
- fix：事件中断附着任务、终止归档不再把任务状态写进上下文的实例状态字段
- 行为变更：被撤回归档的历史记录由 `cancel` 改为按退回语义推导的 `back`；实例状态仍是 `cancel`
- 注意：终止归档的历史记录仍写实例终态码 `termination`（与 2.1.0 一致），这是任务维度目前唯一会出现实例码的位置，宿主字典需为它保留标签
- update：设计器节点扩展属性长标签改为固定列宽折行显示，不再被面板裁掉左半截；单选 / 多选选项超长省略并悬浮显示全文
- update：Demo 的 `HistoryVo` / `TaskVo` / `InstanceVo` 状态字段收口，任务维度只留 `taskStatus` / `taskStatusName`，实例维度只留 `flowStatusKey` / `flowStatusName`

### v2.1.0  2026-10-24
- [升级指南](./upgrade_guide.md#v2-1-0)
- feat：新增服务任务节点（`SERVICE`），支持 `class` / `delegateExpression` / `expression` 三种处理器配置
- feat：新增定义级自动审批（`def_config.autoPass`），自动审批历史记 `auto_pass`
- feat：新增流程事件与内置定时器，覆盖定时启动 / 捕获 / 边界、消息启动 / 捕获 / 抛出 / 结束、错误捕获 / 边界、终止结束
- feat：新增 `flow_event_wait` 等待表、`EventPublisher` 发布器扩展点及等待记录查询 API
- feat：新增节点级抄送 `node_config.copy`，并提供 `TaskService#copy` 与 `WorkflowService#copy(CopyCommand)` 手动追加抄送
- feat：节点默认流程变量统一放在 `node_config.variables`，所有节点可配置；旧 `node_config.event.variables` 兼容读取
- refactor：实例状态、任务状态、协作动作拆为 `FlowStatus` / `TaskStatus` / `CooperateType` 三个维度
- 破坏性变更：三个维度落库编码由数字改为小写英文，存量数据必须迁移，MySQL 升级脚本 `warm-flow_2.1.0.sql` 已包含迁移段
- 破坏性变更：`FlowStatusMapper` 更名为 `StatusMapper`，新增任务状态与协作动作映射；扩展点包路径收口到 `core.spi`
- 行为变更：流程结束或退回一票否决时，未办任务按 `invalid` 归档，不再静默删除
- 行为变更：`TERMINATE_END` 的实例状态改为 `termination`，普通完成与消息结束仍为 `finish`
- 行为变更：撤回后实例状态为 `cancel`，撤销不再属于终态；退回仍为 `back`
- update：设计器支持事件节点、节点默认变量、定义级自动审批、抄送人配置与发起人快捷选择
- update：四套全量 SQL 同步 `def_config`、`node_config`、事件列与 `flow_event_wait` 表

### v2.0.1  2026-10-12
- [升级指南](./upgrade_guide.md#v2-0-1)
- feat：新增 `DefService#copyDefReturnId`，复制流程定义并返回新定义主键，复制产物固定为未发布草稿
- update：发布流程定义前校验持久化流程图，结构非法的定义不允许进入已发布状态
- update：已发布或已失效的流程定义不再允许保存修改，需复制新版本后编辑，与设计器只读规则对齐
- update：设计器保存与发布校验改由服务端从目标节点派生连线节点类型，不再信任客户端回传值，防止绕过中间节点多出口限制
- refactor：流程定义保存与导入合并为共享结构校验核 `FlowConfigUtil#validateGraph`
- fix：`unPublish` 对不存在的流程定义改为报「流程定义不存在」，与 `publish` 行为对齐
- update：`flow_instance.node_code` 由 `varchar(40)` 扩至 `varchar(100)`，MySQL 升级脚本 `warm-flow_2.0.1.sql`

### v2.0.0  2026-10-03
- [升级指南](./upgrade_guide.md#v2-0-0)
- 破坏性变更：JDK 基线升级到 17，移除 springboot2、solon、easy-query 适配
- 破坏性变更：Maven 坐标由 `org.dromara.warm` 迁移为 `io.github.sgs98`，升级需同步修改依赖 groupId
- 破坏性变更：移除 id 生成器配置 `key_type`/`keyType` 与 JPA 配置 `jpa_persistence_provider`
- feat：新增统一流程操作门面 WorkflowService，一个操作对应一个命令对象，统一返回 WorkflowResult
- feat：监听器上下文新增 eventType，可读取本次实际触发的监听器事件类型
- feat：设计器支持经典 ↔ 仿钉钉画布内一键互转（经典转仿钉钉自动重排、仿钉钉转经典保留坐标，并重建折点与标签），双模式视觉美化、拖拽磁吸对齐、属性分组可折叠
- feat：逻辑删除默认开启，新增物理删除模式（`logic-delete: false` 时 starter 自动注册处理器关闭流程表逻辑删除），逻辑删除值默认 1
- refactor：流程操作按步骤链重构（启动、执行、撤回、终止、办理人调整）
- perf：新增流程执行作用域，一次操作内复用流程定义、节点、跳线查询结果
- perf：优化节点图遍历与网关路径解析，ORM 批量保存改用批处理
- feat：新增实例流程历史图
- fix：运行态流程图只展示已办节点办理人，连线标签对齐、节点防重叠；修复设计器双模型互转的撤销错乱、网关标签重叠与折点脱开
- docs：补充流程定义导入导出示例，补充核心单测

</div>
