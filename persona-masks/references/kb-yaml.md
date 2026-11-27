# KB YAML 通用规范

触发：T036 / issue #81，作者要求统一通用字段、项目扩展与工具主题档。本文随 persona-masks 包维护；使用者可复制到项目或引用安装包内本文件，不依赖任何个人仓库。建库与写入权限仍见 [维护规则](kb-maintenance.md)。

## 适用范围与读取

适用于新建或定向修订的主题、证据卡、工具入口与工具主题。原始日志、快照、协议、收件原件不强制套卡片格式。普通正文修订不触发无关历史元数据迁移；既有档案按 legacy 读取，缺字段标明「未记录」，不推断为 `verified`，无明确迁移指令不批量改写。

文件第 1 行为 `---`，其后为 YAML mapping，再以独立的 `---` 结束。UTF-8；键不重复；字符串列表不能写成逗号分隔的单字符串；日期用带引号的 `YYYY-MM-DD`，并核对日历有效性。旧未加引号日期可由 YAML 解析器读作日期对象。占位模板须先替换占位内容才作为真实记录使用。

`rg` 只定位候选文件：多行列表、注释、正文也会影响匹配。需要按字段放行或排除时，用安全 YAML 解析器读取 frontmatter，再检查类型、状态、别名与项目扩展；不能以全文出现 `verified` 作为核验结果。

## 通用必填

| 字段 | 类型与约束 | 含义 |
|---|---|---|
| `type` | 非空字符串；见下表 | 文档类别；不凭内容猜类型 |
| 稳定标识 | 按类型为 `id` / `citekey` / `theme_id` / `tool_id` | 创建后保持稳定，旧标识无需改名 |
| `title` | 非空字符串 | 人可读标题 |
| `status` | 下表列出的枚举 | 证据核验程度或入口可用性，两者分开理解 |
| `themes` | 非空字符串列表，至少一项 | 所属主题／跨工具场景；主题可含自身 `theme_id` |
| `updated` | 有效日期 `YYYY-MM-DD` | 本记录最近一次实质修订日期，不代表核验日期 |

## 类型必填与标识范围

以下字段叠加通用必填。空库主题的 `core_items: []` 合法；其他非空列表要求至少一个非空字符串。

| `type` | 稳定标识与额外必填 | `status` | 唯一性范围 |
|---|---|---|---|
| `kb_theme_synthesis` | `theme_id`、`core_items`（标识列表） | `active` / `deprecated` | 同一库全部主题的 `theme_id` 唯一 |
| `external_ref` | `id` 或 `citekey`；`stance` 为 `baseline` / `supports` / `contradicts` / `methodology` | `skimmed` / `verified` / `deprecated` | 同一库证据卡的规范标识唯一，含内外部卡 |
| `internal_finding` | `id` 或 `citekey`；`stance: our_finding` | `skimmed` / `verified` / `deprecated` | 同上，不能与外部卡重号 |
| `tool_card`（新建入口） | `tool_id`、`platforms`、`triggers`（均为非空字符串列表，`tool_id` 除外） | `active` / `deprecated` | 同一工具库的 `tool_id` 唯一 |
| `tool_topic` | **`id` 与 `tool_id` 均必填**；`platforms`、`triggers` 为非空字符串列表 | `active` / `deprecated` | `id` 在同一工具库的主题中唯一；`tool_id` 指所属工具，可重复 |

`tool_topic.id` 标识主题，`tool_id` 标识所属工具，二者不是互等别名。一个工具可有多个不同 `id` 的主题；引用主题时使用 `id` 与实际文件链接，不能只凭 `tool_id` 选定一个主题。主题／工具入口的 `active` 只表示仍供检索使用，不能证明每段内容已核实；正文中的推测须明标「未核」。

### 别名与旧格式

- 旧 `type: theme_synthesis` 按 `kb_theme_synthesis` 读取；新建使用后者。research 的 `literature_synthesis` 对应主题，`paper_note` 对应外部卡，保留原名。
- 证据卡 `id` / `citekey` 是同一稳定标识的别名；research 的 `finding_id` 亦是内部卡同一标识。可保留原键；任意两个并存时必须逐字相等，否则报冲突并停止使用该记录做字段过滤或定论，不静默选一个。
- 主题 `core_papers` 是 research 对 `core_items` 的别名；至少具备一个。两键并存时列表内容及顺序必须一致，否则报冲突。`theme_id` 为主题身份，不能用 `core_items` 代替；`themes` 为路由归属，也不能代替 `theme_id`。
- 旧工具入口仅有 `type: tool_card`、`tool_id`、`themes`、`platforms`、`triggers`、`updated` 六字段时，保留为 legacy 格式可读，不伪造 `title`、`status` 或核验者。定向升级为新格式时才按新建要求补齐。此例外不适用于新建 `tool_topic`。
- 新建缺必填、类型不符、枚举非法或别名冲突：明确列出错误，修正前不宣称符合规范。legacy 缺字段：列未记录与适用边界，不自动改值。无法确认是否 legacy 时报告不确定，不靠补默认核验状态消除错误。

## 通用选填

| 字段 | 类型／条件 | 使用规则 |
|---|---|---|
| `triggers` | 非空字符串列表 | 普通证据卡选填；工具入口与工具主题必填 |
| `sources` | 非空字符串列表（URL、路径或稳定来源标识） | 来源也可留在正文，逐条保持可追溯；项目已有结构化来源格式可另声明 |
| `verifiedBy` | 非空字符串列表 | 只记录实际核验者；无记录省略，不填占位人名 |
| `verified_at` | 有效日期 | 实际核验日期；不能由 `updated` 自动补出 |
| `verification_scope` | 非空字符串 | 核对了哪些主张、原件与条件；不暗示范围之外已核实 |
| `outcome` | 非空字符串；负结果用 `negative_result` | 结论方向，与 `status` 分列 |
| `stale_after` | 有效日期 | 当前日期超过该日时检索视为待重核；`stale` 是检索判定，不改成已重验 |
| `deprecated_reason` | `superseded` / `flawed` / `off_scope` / `stale_api` | 真淘汰时填写，配合 `status: deprecated` |
| `superseded_by` | 非空稳定标识 | `deprecated_reason: superseded` 时必填，正文附可用后继链接 |
| `deprecated_note` | 非空字符串 | 解释作废原因、范围或旧引用处理 |

`verified` 表示声明范围内的证据已核对，不自动等于独立审查或人类审查；项目可要求独立核验，但不能靠填 `verifiedBy` 证明已发生。没有核验记录时省略核验字段，未核线索保持 `skimmed`；空模板不能标 `verified`。

负结果用 `status: verified` 加 `outcome: negative_result`（或在正文明确记录），留在活动证据区防重踩；失败方向本身不构成归档理由。仅当证据有错、被新证据取代或失去适用性时使用 `deprecated`，同步主题矩阵与返回链接。已到 `stale_after` 的 API 卡先重核，再记录真实核验时间；不能把过期、重新保存或模板升级写成实测。

## 项目扩展与冲突

项目可增加字段、收紧允许状态或核验流程；须在项目协议声明适用类型、必填／选填、类型与含义，不能重定义通用字段。扩展与核心含义冲突时显式报告，保留原件待处理，不静默覆盖。

| 项目／适用类型 | 已采用字段及映射 | 本规范的边界 |
|---|---|---|
| research 主题 | `literature_synthesis`、`theme_id`、`core_papers`（映射 `core_items`） | 保留研究库名称，补通用 `themes` |
| research 外部卡 | `paper_note`、`citekey`、`year`（整数）、`venue`（非空字符串） | `year` / `venue` 为该项目必填，另有通用 `updated` |
| research 内部卡／独立故事档 | `internal_finding`、`citekey` 与 `finding_id`（相等）、`project`、`phase`、`year`、`venue`、`updated` | `project` / `phase` / `venue` 为非空字符串，`year` 为整数；正式定论要求 `verified`，未核线索不靠模板升级入库 |
| skills-hub | 沿用通用类型；选填 `evidence_scope`（非空字符串） | 如 `historical_records_reviewed_not_rerun` 只说明历史记录核对，不表示重跑 |
| 其他科研／竞赛／教材库的可选候选 | `project`、`phase`、`domain`、`year`、`venue_or_source`、`date`、`workstream`、数据划分／指标／版本字段 | 仅作扩展设计候选，不宣称具体仓库已采用；采用前在其协议声明 |

## 新建模板入口

- [项目协议](../templates/kb-PROTOCOL.md)：复制后按项目填写协议与规范位置。
- [主题](../templates/kb-theme.md)：`core_items` 可为空，填真实路由。
- [外部证据卡](../templates/kb-card-external.md)与[内部证据卡](../templates/kb-card-internal.md)：先以 `skimmed` 记录待核内容，核实后再升状态；research 正式内部卡另遵其强约束。
