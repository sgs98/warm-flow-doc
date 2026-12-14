# 配置yml和定义json

## yml配置文件

```yml
warm-flow:
  # 可选：关闭引擎启动 banner 或设计器 UI
  # banner: false
  # ui: false
  # 可选：自定义逻辑删除策略。MP 实体默认使用 @TableLogic；设为 false 会关闭删除标记与查询过滤
  # logic-delete: false
  # 仅 MyBatis 未能自动识别数据库时才需要手动指定
  # data-source-type: mysql
  # 使用定时、消息或错误事件前，先按事件文档初始化 flow_event_wait 表
  timer-enabled: true
  # 定时 / 消息触发以及 ignore 调用未传操作人时使用的兜底身份
  system-handler: system
  # 定时器执行线程池大小
  timer-pool-size: 2
  # 抢占后等待执行的最大积压条数
  timer-queue-capacity: 1000
  # 定时器扫描间隔（毫秒）
  timer-scan-interval: 5000
  # 单轮扫描目标条数及每个状态最多扫描页数
  timer-batch-size: 100
  timer-max-scan-pages: 10
  # 抢占租约时长（秒）、最大重试次数、租约续期间隔（毫秒）
  timer-lease-seconds: 60
  timer-max-retry-count: 3
  timer-lease-renew-interval: 20000
```

普通流程使用默认行为时无需添加 `warm-flow` 配置。事件配置项均可按需调整；事件表要求、参数语义及重试说明见[流程事件与内置定时器](../advanced/event.md)。逻辑删除、数据库类型及流程图颜色也可按需配置。MyBatis-Plus 默认使用实体上的 `@TableLogic`；配置 `logic-delete: false` 会关闭流程表逻辑删除及查询过滤，切换前需处理已有逻辑删除数据。

::: tip 设计器接口鉴权
自 v2.1.2 起，`/warm-flow/**` 数据接口不再通过 `token-name` 透传业务 token。宿主必须实现 `DesignerAuthHandler.isAuthorized()` 并注册为 Bean，统一做登录级裁决；未实现时数据接口返回 401，`/warm-flow-ui/**` 静态资源仍可匿名访问。读 / 写 / 办理的细粒度权限由宿主网关、拦截器或业务接口负责，不再通过 `canWrite` / `canHandleTask` 裁决。无可用 Cookie 时可用内存 `postMessage` 桥接认证请求头，不恢复 URL / localStorage token 机制。详见[设计器接口鉴权](./designerIntroduced.md#_4-设计器接口鉴权-designerauthhandler)。
:::

::: tip 处理器「类路径」与「容器 Bean」的优先级（重要）
`data-fill-handler-path` / `tenant-handler-path` / `permission-handler-path` / `status-mapper-path` 四个配置项都是**可选**的，引擎初始化时按下面的顺序取实现：

1. **配了类路径** → 反射 `new` 该类的无参实例，**不经过容器、拿不到 Spring 依赖注入**；
2. 没配类路径（或实例化失败）→ 从容器取同类型 Bean；
3. 仍没有 → 回落内置默认实现（`DataFillHandler` 空实现、`DefaultStatusMapper`；租户 / 权限处理器回落为「不启用」）。

因此：实现类要用到 Spring Bean（查配置、查库、注入 Mapper）时**不要配类路径**，把它注册成 `@Component` 即可。配了类路径反而会让引擎用反射造一个没有依赖的裸实例，典型表现是空指针或「配置了但不生效」。全局监听器 `GlobalListener` 已彻底移除类路径配置，只能走 Bean。
:::

## 流程定义json

```yaml
{
  "flowCode": "leaveFlow-serial3",                  -- 流程编码       
  "flowName": "串行-驳回互斥",						-- 流程名称
  "category": "请假",								-- 流程类别  
  "formCustom": "N",                                -- 审批表单是否自定义（Y是 N否）
  "formPath": "system/leave/approve",               -- 审批表单路径
  "listenerPath": "x.x@@x.x@@x.x",                  -- 流程监听器路径，全限定名
  "listenerType": "start,assignment,finish",        -- 流程监听器类型
  "version": "1",                                   -- 流程版本
  "ext": "xxx",                                     -- 扩展字段，预留给业务系统使用
  "nodeList": [                                     -- 流程节点集合
    {                                               
      "coordinate": "380,200|380,200",              -- 流程节点坐标
      "nodeCode": "2",                              -- 节点编码，definitionId+nodeCode唯一
      "nodeName": "组长审批",                        -- 节点名称
      "nodeRatio": 0.000,                           -- 流程签署比例值, 0:或签，0-100：票签，100：会签
      "nodeType": 1,                                -- 节点类型（0开始节点 1中间节点 2结束节点 3互斥网关 4并行网关 5包容网关 6服务任务）
      "permissionFlag": "1@@role:1",                 -- 权限标识（权限类型:权限标识，可以多个，用@@隔开)
	  "anyNodeSkip": "1",                           -- 任意结点跳转，目标节点编码
      "listenerPath": "x.x@@x.x@@x.x",              -- 节点监听器路径，全限定名
      "listenerType": "start,assignment,finish",    -- 节点监听器类型
	  "formCustom": "N",                            -- 审批表单是否自定义（Y是 N否），不同节点可设置不同审批页面
      "formPath": "system/leave/approve",           -- 审批表单路径
	  "ext": "xxx",                                 -- 节点扩展属性
      "eventType": "TIMER_CATCH",                   -- 事件类型，事件节点专用，详见[流程事件与内置定时器](../advanced/event.md)
      "eventName": "resume",                        -- 消息名称（消息事件）/ 错误码（错误事件，可空表示通配）
      "attachedToNodeCode": "2",                    -- 边界事件附着的任务节点编码
      "interrupting": true,                         -- 边界事件是否中断型
      "nodeConfig": "{\"variables\":{\"veto\":0},\"event\":{\"timerType\":\"AFTER\",\"timerValue\":\"PT30M\"}}",  -- 节点配置：variables 是节点默认流程变量（任何节点都可配），event 段放定时参数，详见[流程事件与内置定时器](../advanced/event.md)
      "skipList": [                                 -- 跳转线集合
        {                                          
          "coordinate": "430,200;550,200",          -- 流程跳转坐标
          "nowNodeCode": "2",                       -- 当前流程节点的编码
          "nextNodeCode": "3",                      -- 下一个流程节点的编码
          "skipName": "xx",                         -- 跳转名称
          "skipType": "PASS",                       -- 跳转类型（PASS审批通过 REJECT退回）
          "skipCondition": "gt@@flag|4",            -- 跳转条件
        }
      ]
    },
  ]
}
```
