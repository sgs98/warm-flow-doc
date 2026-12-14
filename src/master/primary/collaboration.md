# 或、票、会签、顺序与组签

::: tip 
- 审批过程中可能存在一人或多人审批的情况，不同情况对应不同协作模式（或签、票签、会签、顺序会签和组签）
- 或签 / 票签 / 会签由 `node_ratio` 决定；顺序由 `cooperate_type=sequence` 决定；组签由 `cooperate_type=group` + `node_config.groupSign` 决定

:::

## 1、流程协作规则

- 或签：一名办理人审批通过，审批节点才会通过
- 票签：满足设定的通过策略，部分审批人审批通过，审批节点才会通过
- 会签：所有审批人审批通过，审批节点才会通过
- 顺序会签：按办理人顺序逐个办理，只有当前位可见、可办，末位办结后才通过
- 组签：节点拆成多个审批组，组内任一成员通过即该组完成，全部组完成节点才通过

### 协作类型一览
引擎 `CooperateType` 枚举只表达**协作动作**（`flow_his_task.cooperate_type` 存对应 key），会签 / 票签属于节点的多人审批模式，不在此枚举中：

| key | 枚举 | 含义 |
| --- | --- | --- |
| `none` | NONE | 无（普通办理） |
| `transfer` | TRANSFER | 转办：任务转给其他人办理 |
| `delegate` | DELEGATE | 委派：求助他人审批，再参照其意见决定是否通过 |
| `add_signer` | ADD_SIGNER | 加签：办理中途增加办理人 |
| `remove_signer` | REMOVE_SIGNER | 减签：办理中途移除办理人 |

> 或签/票签/会签的区分靠 `flow_node.node_ratio`：`0`=或签，`0~100`=票签，`100`=会签。
>
> 办理顺序另由 `flow_node.cooperate_type` 表达：空或 `parallel` 为并行，`sequence` 为顺序；组签固定为 `group`。
>
> 抄送也不落 `cooperate_type`：结果记在 `flow_his_task.flow_status=copy`，协作列为 `none`。

## 2、注意事项
> 票签和会签会会根据用户数量计算通过率或者通过策略等，如果节点配置的是角色，这种情况不好统计，要解决这种问题，请把角色全部转成用户id-[转换办理人](./permission_handler.html)

## 3、使用演示
### 3.1、或签
<div><img src="/img/50101415_2218307.png" alt="3.1、或签"/></div>

### 3.2、票签
- **票签策略**
  - 通过率：通过率在(0.001-100)这之间，也就是审批通过人数占比总人数比例大于这个通过率，审批流程才往下执行，反之提前不满足通过率，直接驳回
  - 固定通过人数：类型为正整数，审批通过人数大于等于这个人数，审批流程才往下执行，反之提前不满足通过人数，直接驳回
  - 固定驳回人数：类型为正整数，审批驳回人数大于等于这个人数，审批流程才往下执行，反之提前不满足驳回人数，直接驳回
  - 默认表达式：格式如: `${flag > 4}`，如果`${}`内部返回的结果为true，则通过，否则驳回。实际上是基于spring的spel表达式简化使用，会把flag替换成#flag，然后由spel执行#flag == 5 && #flag > 4
  - spel（Spring Expression Language）表达式：格式如: `#{@user.eval(#flag)}`，如果`#{}`内部返回的结果为true，则通过，否则驳回

<table>
    <tbody>
        <tr>
            <td><img src="/img/a86fdeb3_2218307.png" alt="3.2、票签"/></td>
        </tr>
        <tr>
            <td><img src="/img/e5a209ea_2218307.png" alt="3.2、票签"/></td>
        </tr>
        <tr>
            <td><img src="/img/c90154b9_2218307.png" alt="3.2、票签"/></td>
        </tr>
        <tr>
            <td><img src="/img/034dd696_2218307.png" alt="3.2、票签"/></td>
        </tr>
        <tr>
            <td><img src="/img/60a850e0_2218307.png" alt="3.2、票签"/></td>
        </tr>
    </tbody>
</table>

### 3.3、会签
<div><img src="/img/23ce23da_2218307.png" alt="3.3、会签"/></div>

## 4、票签策略注意事项
> 通过策略特别需要讲一下<span class="wf-em">默认表达式和spel表达</span>，因为不管通过什么方式，通常需要知道已通过的
<span class="wf-em">人数和总人数</span>等，才能在自己的表达式中判断是否满足条件，那么<span class="wf-em">如何获取</span>已通过和总人数呢？

- 组件在执行表达式的时候会注入内置变量，如下：
    - skipType：跳过类型
    - passNum：通过数量
    - rejectNum：拒绝数量
    - todoNum：待处理数量
    - allNum：总人数
    - passList：通过历史任务列表
    - rejectList：拒绝历史任务列表
    - todoList：待处理用户列表
- 在表达式中获取对应的变量，可以获取部分变量，spel表达式只是示例，实际使用中按需设置参数，参数可以以上变量之外的，只要自己在流程变量中设置了就行
  - 默认表达式：`${passNum * 1.0 / allNum > 0.5}`，加上这个`* 1.0`，防止大于号左边0.x变成0去比较
  - spel表达式：`#{@voteSignService.eval(#skipType, #passNum, #rejectNum, #todoNum, #allNum, #passList, #rejectList, #todoList)}`
  

```java
@Component("voteSignService")
public class VoteSignService {

    /**
     * 票签通过率计算
     *
     * @param skipType 跳转类型
     * @param passNum  审批通过人数
     * @param rejectNum 审批驳回人数
     * @param todoNum  待处理人数
     * @param allNum  总人数
     * @param passList List<HisTask> 通过历史任务列表，HisTask中approver字段是审批人的唯一标识
     * @param rejectList List<HisTask> 拒绝历史任务列表，HisTask中approver字段是审批人的唯一标识
     * @param todoList 待处理用户列表
     * @return  boolean
     */
    public boolean eval(String skipType, Integer passNum, Integer rejectNum, Integer todoNum, Integer allNum
            , List<HisTask> passList, List<HisTask> rejectList, List<User> todoList ) {

        log.info("跳过类型: {}", skipType);
        log.info("通过数量: {}", passNum);
        log.info("拒绝数量: {}", rejectNum);
        log.info("待处理数量: {}", todoNum);
        log.info("总人数: {}", allNum);
        log.info("通过历史任务列表: {}", passList);
        log.info("拒绝历史任务列表: {}", rejectList);
        log.info("待处理用户列表: {}", todoList);
        log.info("开始票签通过率计算......");

        return true;
    }

}
```

## 5、入库值
- 或签 / 票签 / 会签的完成规则保存在 `flow_node.node_ratio`：0 就是或签，0-100 就是票签，100 就是会签
- 办理顺序保存在 `flow_node.cooperate_type`：空 / `parallel` 为并行，`sequence` 为顺序，`group` 为组签
- 顺序会签的办理人顺序保存在 `flow_user.seq_no`：同一任务内从 0 递增；转办 / 委托保留原顺序位

## 6、顺序会签

::: tip 版本范围
本节的显式 `cooperateType=sequence`、`seq_no` 顺序位及下一节组签自 v2.1.2 起提供；旧 `nodeRatio` 的 `@@sequence` 后缀仍兼容，升级检查见[升级指南](../other/upgrade_guide.md#v2-1-2)。直接升级到 v2.1.3 也须完成相同字段迁移。
:::

顺序会签用于「按固定顺序逐个审批」的场景。节点配置：

```json
{
  "nodeRatio": "100",
  "cooperateType": "sequence",
  "permissionFlag": "user:approver1@@user:approver2@@user:approver3"
}
```

规则：

- `cooperate_type=sequence` 时，`permissionFlag` 的书写顺序即办理顺序，`flow_user.seq_no` 记录 0 / 1 / 2。
- 只有当前最小 `seq_no` 的办理人能在待办中看到并办理；后续办理人查询待办为空，直接调用办理接口返回无权限。
- 末位办理完成后节点才通过；票签规则提前达标时，清退尚未轮到的办理人并继续流转。
- 未被轮到的办理人也可以提前转办 / 委托自己，顺序位置保持不变；但接手人在轮到前仍不可见、不可办。
- 转办 / 委托 / 加签目标已在审批、转办或委托队列中时会被拒绝，避免同一办理人占用多个顺序位。
- 旧库需要 `flow_user.seq_no` 与 `flow_node.cooperate_type` 列；实体 / 常规查询已读取新字段，升级时必须补齐，不是只在开启顺序会签时才执行。MySQL 使用 [`warm-flow_2.1.2.sql`](https://github.com/sgs98/warm-flow/blob/main/sql/mysql/v1-upgrade/warm-flow_2.1.2.sql)，其它数据库使用该脚本内的对应方言；已有两列的库不要重复执行。存量数据不回填，旧任务按并行处理。

## 7、组签

组签把一个审批节点拆成多个审批组：**组内任一成员通过即该组完成，全部组通过后节点才完成**。组间可并行或顺序办理。

### 7.1 节点配置

```json
{
  "cooperateType": "group",
  "nodeRatio": "0",
  "permissionFlag": null,
  "nodeConfig": "{\"groupSign\":{\"groups\":[{\"id\":\"legal\",\"name\":\"法务组\",\"members\":[\"user:approver1\",\"dept:001\"]},{\"id\":\"finance\",\"name\":\"财务组\",\"members\":[\"user:approver2\",\"dept:002\"]}],\"order\":\"parallel\"}}"
}
```

- `groups` 数组顺序即组顺序，每项 `id` 必填且节点内唯一（`[A-Za-z0-9_-]{1,32}`），`name` 可选，`members` 为权限标识数组。
- `order` 为 `parallel`（默认）或 `sequence`。
- 组签节点 `permission_flag` 必须为空，`node_ratio` 固定为 `0`。

### 7.2 运行规则

- **成员展开**：宿主 `PermissionHandler#resolveGroupHandlers` 把 `user:`、`dept:` 等标识展开为具体用户；展开不到人的标识直接丢弃。core 不解析身份前缀。
- **办理人落库**：每个具体成员一行 `flow_user`，`seq_no` 为组下标（并行组签也写入）；同一组多人共享 `seq_no`。
- **通过**：当前用户匹配的组完成；并行模式一次完成其命中的全部组，顺序模式只完成当前组。最后一组完成才流转，未完成前写一条 `pass` 签名历史。
- **驳回**：任一当前组成员驳回即清空全部组，按节点驳回线流转。
- **转办**：按槽位整体转出——删除当前组全部成员行，为目标用户新增 `transfer` 行并保留原 `seq_no`；目标可一人或多人（多人即组内或签）。顺序模式只有当前组可转。
- **禁用动作**：组签节点不支持加签、减签、委托与任意跳转，也不参与自动审批；终态实例重启 / 重置的目标列表排除组签节点。Demo 按钮权限会隐藏对应动作，服务端仍会拒绝直调。
- **驳回直返**：驳回节点或返回节点为组签时，按组规则整节点办结后才推进；直返重新进入组签时生成全新一轮成员和 `seq_no`，不复用上一轮 `flow_user`。详见[驳回后直返](./reject_return.md)。
- **旧引擎风险**：旧版本引擎不识别 `group`，会把组签节点当成无办理人的或签节点推进；组签定义只能发布到支持组签的引擎版本，不能依赖「权限为空」做安全降级。

### 7.3 设计器配置

设计器「完成方式」选择「组签」后，可添加审批组、设置组间并行 / 顺序、为每组选择成员。组标识需在节点内唯一；成员可选用户、部门或角色，由宿主解析为具体办理人。
