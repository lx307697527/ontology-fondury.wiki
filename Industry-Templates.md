# Industry Templates

战略结论:**一个内核 + 三个行业包**。平台内核不随行业变化,行业差异全部落在四类可复用资产上——用「行业本体模板 + LLM 现场适配」替代 Palantir 的前向部署工程师,行业进入成本从几百万人天压到一次下载。

## 模板机制

`templates/*.yaml` 为行业本体模板:预置 object/link types 定义,加载为本体基座后,LLM 在模板上适配扩展,而非每家从零归纳。`templates/health-commerce.yaml` 为第一个模板(保健品与大健康带货合规)。

模板 YAML 结构:

```yaml
name: health-commerce          # 模板标识
display_name: 保健品与大健康带货合规
description: ...
object_types:                  # 每类含 properties(name/display_name/dtype/description)
  - name: product
    ...
link_types:                    # 关系约束(source/target 类型)
  - ...
```

平台需新增「模板加载器」(见 Issues):读取 YAML → 创建 object_types / link_types(provenance=human 或 template)→ 归纳/抽取提示词注入垂直词汇表。

## 四类可复用行业资产

1. **行业本体模板**:预置 YAML(1-2 天/个)
2. **行业提示词包**:垂直词汇表(金融对手方类型、带货违禁词体系)注入提示词
3. **行业评估集**:每行业 20 条人工金标准
4. **演示数据包**:公开数据组装的 end-to-end demo

## 三大垂直行业摘要

| 行业 | 杀手场景 | 优先级 |
|---|---|---|
| **零售带货合规**(旗舰 demo) | 直播话术 vs 广告法/平台规则审查(绝对化用语、功效宣称)——罚款 20-100 万,MCN 真实出血点 | 第一:数据当天可得 × 中文壁垒 × 痛点货币化明确 |
| **制造业** | 设备手册 + 维修工单 → KG → 维修助手问答(Ursa Major × Palantir 同构验证,年省 1 万+ 工程小时) | 第二:等 CSV 导入就绪(W3-W4) |
| **金融** | AML 调查辅助(资金链路多跳展开)、KYC 360、投研知识层 | 第三(次年):销售周期长、POC 门槛高,需案例背书后进场 |

## 本体工程原则(来自 Palantir 社区,直接约束模板与 API 设计)

1. **决策倒推设计**:先写"用户要做决策 X"再检查所需 objects——"Ontology 是组织的 API,不是 datastore"
2. **命名硬规则**:object 用自然语言业务概念命名;禁止版本化命名(`Message_v3`)与 `[tag]` 前缀;FK 统一 `{type}_id`;`id` 必须内在唯一
3. **成熟度状态**:每个 object type 配 Experimental/Active/Deprecated + 具名负责人(现有 status + 审核流,补 owner 字段即对齐)
4. **图形态检查**:孤立 object 与"蛛网"都是坏设计信号,纳入抽取管线评估指标
5. **项目分层**:数据源层 → 整合层 → 本体层 → 应用层 → 沙箱,权限按层收口

完整分析见仓库 `docs/BRAINSTORM.md`。
