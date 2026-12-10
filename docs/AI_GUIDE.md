# AI 日常操作指南

本文件是 AI（如 WorkBuddy）执行日常运营任务的决策与汇报规范（唯一事实来源）。首屏红线见 [AGENTS.md](/AGENTS.md)，各业务模块命令流程与统计口径见 [CLI 命令用法](/docs/USAGE.md)，完整参数见 [命令参考](/docs/CLI.md)，运营大白话手册见 [用户使用手册](/user-guide/README.md)。

## 判断任务边界

1. 确认项目目录、Python 解释器和入口 `run.py`。所有 CLI 默认在 `stdout` 输出单条 UTF-8 JSON 回执（过程日志走 `stderr`，不传 `--json`）。只读查询优先用内置 CLI（如 `shop list`、`catalog product-summary`），参数以当前 `--help` 与 [命令参考](/docs/CLI.md) 为准；CLI 未覆盖的合理分析可只读本地数据目录文件。
2. 明确用户意图是查询、报表、本地修改、远端提交还是持续任务，以及店铺、商品、日期、数量范围。能从指令和已有数据明确推断的内容无需反复追问；会实质扩大范围且无法确定的先澄清。
3. 普通运营只读项目源码、依赖、文档和配置，业务资料留各自 `data/`，临时脚本和产物放 `_scratch/`。默认数据目录与 `run.py` 同级，仅用户明确要求切目录时覆盖；手动操作、备份与计划任务共用同一生产数据目录。
4. 本地分析注明数据来源与快照时间：统计在架货盘时过滤归档店、回收站及人工排除的非货盘商品，分别统计未归属与已排除；库存按本店默认业务仓与规格统计，缺少证据记未知；原价、折扣、折后价分别标注并保留币种。
5. 未归属商品、目标折扣或库存有歧义时先核对。用完整 VC 确认商品，按动作与店铺取本店 `nmId`、`chrtId`；商品有卖家 SKU 时用 SKU，空白时用唯一的产品中文名。
6. 仅用户明确要求时才编辑《商品价格表.xlsx》：请用户先保存并关闭 Excel、备份原表到 `data/`，再用能保留公式和嵌入图片的编辑方式修改指定单元格（避免用 `openpyxl` 简单加载覆写原表），保存后核对公式、图片与目标单元格。`report --out` 拒绝写入同名价格表。

## 仓库、会话与停手红线

- **WB 仓库红线**：涉及 WB 仓库的读写仅允许使用各店在 `shops[]` 中按 `warehouse_keyword` 唯一匹配并核实的本店默认业务仓 `id`（不得用 office `warehouseId`），异常立即中止该店；马帮库存仓按账号独立配置，严禁混用。
- **会话与鉴权**：用户明确要求连接或恢复会话时才运行 `login wb` / `login bcs` / `login mabang`（多账号用 `--account <账号>`，各账号浏览器 Profile 独立），日常业务命令不自行启动浏览器。WB 后台 401/403 立即停止该店操作，提示另行 `login wb --account <账号>`；若重新登录后仍持续 401/403 或提示官方接口令牌/权限失效，立即停止并提示联系工具负责人处理。BCS/马帮遇滑块/短信验证停止并提示人工 `login`，已发出的写请求不因续期重放。
- **异常硬性停手红线**：遇到未初始化环境、缺少配置/凭证字段、仓库匹配失败、持续 401/403 或未知运行异常时，严禁 AI 自行修改 `credentials.json`、改动源码或尝试绕过；必须立即停止操作，输出最小脱敏诊断信息，提示运营截图联系工具负责人处理。

## 首次体检、同步与归属流程

首次接手运行 `sellerops doctor`（或 `python run.py doctor`）。仅用户要求核对平台会话时加 `--check-online`；需强制刷新仓库更新缓存时加 `--check-updates`。即使退出码为 0，也核对各分项结果，依据 `data.repository_update` 与 `data.snapshot_freshness` 转述温和提醒，由用户决定是否更新（用户要求更新时可在项目目录运行 `git pull --ff-only` 自行更新，若更新报错、冲突或更新后异常则停止并联系工具负责人）；若体检提示环境未初始化或配置/凭证缺失，直接停止并提示运营联系工具负责人协助处理。

- **按需同步**：仅用户明确要求更新快照时单独运行 `sync`。默认 BCS 先同步再读缓存；已在 BCS 后台同步完可加 `--no-sync`；直读 WB 中国区官方接口用 `--source wb-openapi`。三者成功保存均刷新确认时间并自动核销本店历史写锁；仅被动降级缓存（`bcs_cache_fallback`）或失败保留原确认时间和旧写锁。完整清单缺少本地活跃店时，根据 `missing_shops` 请运营确认后再 `shop archive`。
- **前缀自动归属与工作台**：`sync` 按现行价格表唯一 4 位 ASCII 字母前缀自动归属本次在架且无禁上架限制的待认领 VC（来源 `prefix`），按 `data.fetched[].prefix_mapped` 与 `data.prefix_mapping` 汇报。首次保存快照后主动引导打开 `map workbench` 看图认领；人工确认结果用 `map batch-set --file`（默认预检，确认加 `--apply`）或 `catalog rename` 写入，严禁直接修改 SQLite `vc_map`。
- **货不对板双路交接**：用 `map check-mismatch` 生成大图画廊并汇报 `data.counts`（前缀冲突与价格倍数异常，主图由运营人工核对）。勾选导出后按问题性质分流：线上挂错货按核实店铺与完整 VC 用 `product trash` 预览下架；本地归属错或非货盘另建带 `action` 的审核 JSON 用 `map batch-set --file` 预检保存（不要把 `货不对板vc.json` 直接当审核表导入）；两项都需要时**先下架、再排除**。
- **历史归属**：价格表删行后保留 `vc_map.last_cn` 供订单、评价、销量、飞书与映射表回溯；选品、履约、报价及价格表依赖的上架/改码只用现行资料。

## 选择与执行命令

所有写操作统一为「**默认预检 + `--apply` 提交**」（无计划单、无 `--yes`）。店铺、商品和目标值明确时直接预检，展示范围、目标值与受阻明细；运营确认一次后原命令加 `--apply` 提交，已获明确授权的不再人为增加反复确认。不用执行写入命令“试参数”。

**上架选型规则**：日常上架统一走 BCS 建卡通道（`listing create-cards`、`listing replicate`、`listing import-publish`），**禁止主动选用 `listing publish` 或 `listing publish-openapi`**（仅 BCS 不可用时考虑备用官方上架）。自定义脚本批量上架统一构造字典列表传入 `sellerops.features.publishing.card_publish.publish_cards_simple`（默认预览，确认后 `apply=True`）。预览须展示目标店、完整目标 VC、售价、包装、库存、跳过原因及每日超 1,000 张限额提醒。

| 用户意图 | 首选入口与关键边界 |
| --- | --- |
| 指定原价 / 原价+折扣 / 保价调折扣 | `product price --price P` / `--price P --discount D` / `--keep-price --discount D` |
| 只设折扣 / 按区间批量调折扣 | `product discount --target D`（可加 `--threshold` / `--below`）；多店同规则用逗号合并 `--shops` 一次并发走 WB 官方接口 |
| 设置库存 / 清零库存 | `product stock --amount N`（归零显式 `--amount 0`），仅操作本店默认业务仓 |
| 审核新价格 / 改尺寸 / 下架 / 清理 | `product review-price` / `product dimensions` / `product trash`（先清库存再移回收站） / `product banned` / `product clean` |
| 店铺/商品运营报告 / 经营报告 | 直接运行 `report products`（不自行拼表）；默认表已含合并评分、差评率、退货率与完单退货率，原始明细加 `--details`；临时加账号用 `--extra-bcs-stdin`（UTF-8 管道传入，绝不落盘或拼命令行），带映射表加 `--extra-mapping <xlsx>`（可重复，本机归属优先，仅内存生效） |
| WB 推广报告 / 全周期决策 / 推广管理 | 推广数据报表用 `report adverts`；全周期决策（上推广/调价/退出，含预检建议、只读不写入）用 `report advert-plan`；查询与写操作用 `marketing advert-*` 或 `_scratch/` 调用 `sellerops.features.marketing.advert_ops`。充值与带预算建活动默认 `--deposit-channel web`（支持 CNY 100 元与统一账户，严禁因 Open API 1000 元限制自行放大金额），默认 `allow_cash=False`；**`warnings` 提示积分不足需动用现金/结算时，必须先向运营报告扣款金额、来源与余额，获准后再加 `--allow-cash` / `allow_cash=True` 提交**。跨类目商品按 `--subject-id` 分建活动 |
| 销量 / 订单动态 / 配送 / 评价 | `report vc-sales` / `report orders` / `report delivery` / `report ratings`（有 `data.failed_shops` 必标明不完整） |
| 新建 / 跨店补齐 / 导入标准表 / 跨店同步 / 改旧前缀 | `listing create-cards` / `listing replicate` / `listing import-publish` / `listing sync-cards` / `listing normalize-vc`；导标准表用 `catalog export-products` |
| 处理新增订单 | 按价格表「发货方式」分流：「马帮发货」用 `order process`（默认 `--days 0` 覆盖全部新增待处理单；预报中断按回执号 `--resume-forecast` 预览并 `--apply` 续办，绝不盲目重建批；缺飞书自动跳过登记）；「WB发货」用 `order group-ship`；配送受理后用 `order mabang-void-wb` 预览清理马帮滞留单（需飞书登记时先登后作废） |
| 客服与持续任务 | `support questions` / `chats` / `watch-*`；自动发送与 `task schedule` 注册须明确授权 |

- **价格与折扣口径**：逐店用同币种核对原价、最低售价基准、倍率、折扣百分比与折后价；常规折后价按 `原价 × (1 − 折扣百分比 / 100)`，平台额外优惠或实取值单列并注明来源。临时折扣规则仅用于本次任务，运营明确要求改内置定时任务时才运行 `task schedule`。
- **库存与下架本地定位**：默认基于本地映射与快照定位，缺失必要标识时提交前按店用官方令牌定向补齐（仅内存，不刷新快照或换通道）；仍缺仓库或完整规格的阻止该商品并如实汇报。

## 写操作结束规则

WB 与 BCS 写入均为异步生效，提交并记录本次返回后**立即结束**：
- 不追加写后结果查询、快照同步、拉取或审核导入；不把「本地快照仍是旧值」当作失败或重发理由。
- 单次执行中超时或结果未知的写请求禁止自动重发，也不以 WB 超时/会话异常自动改走 BCS 重放同一批；待用户独立执行 `sync` 刷新快照或核对实时平台状态后，再按最新状态重新预检提交。
- 保留业务必需步骤：WB 两阶段确认、明确要求的价格审核、`listing publish-openapi` 建卡后的有限标识等待与 `--resume` 续办、马帮交运前的预报状态轮询与 `--resume-forecast` 续办、WB 发货群 PDF 导出与 `--resume` 补取。

## 根据什么汇报

- 整体解析 `stdout` 的 JSON 回执（`ok`、`summary`、`data`、`next_action`）；即使 `ok` 为假，也查看 `data` 中已保存的预览、部分回执或报表路径。
- 区分商品卡数、规格数、平台任务号、阻止原因与逐项明细路径（`data.artifacts`，如 `receipts_csv`、`skips_csv`、`workbook`、`html`）。大批量操作必须检查并汇报 `data/logs/YYYY-MM-DD/商品操作跳过_*.csv` 完整清单，不能只看前 30 条或成功数。
- 退出码 0 不证明平台已最终生效；非零退出也可能已有部分提交。未执行的步骤不得声称完成，失败须指明具体阶段。
- 脱敏与留痕：候选店铺只展示名称和编号；密码只报「已填/未填」，不报位数；严禁 AI 自行修改 `credentials.json` 或把敏感副本放入 `_scratch/`、公开目录及对话输出中。遇到环境、配置或未知异常时输出最小脱敏诊断信息，提示运营截图联系工具负责人处理。

## 高频操作口径与禁止误用

| 编号 | 操作口径 |
| --- | --- |
| W1 计数与导出 | `shop list` 按店计在架/回收站条数；标准商品表过滤回收站与非货盘，按 ≥6 位最长源数字段去重（缺则用完整 VC），外发保留原表头及「源数字码」等交换列。 |
| W2 价格审核 | 仅用户明确要求整合审核时加 `--auto-review`；单独审核用 `product review-price`。 |
| W3 建卡查重 | `listing create-cards` 与 `listing replicate` 共用完整 VC 及 ≥6 位最长连续源数字段查重，覆盖目标店含回收站快照与同步前未核销提交记录。 |
| W4 范围变更 | 确认提交按本次命令范围执行；大批量预览优先提供完整 CSV 路径和分店汇总；运营只确认部分范围时，缩小条件重新预检后再加 `--apply`。 |

**常见禁止误用**：
- 误把 `task run` / 计划任务折扣步骤当成自动提交（四项定时任务的折扣均只输出预检，提交须人工确认后运行 `product discount ... --apply`）。
- 误把 `support watch-* --mode back` 当成已发送（仅生成草稿，自动发送须显式 `--apply`）。
- 误把 `support ai-test` 当成离线单元测试（它会调用真实 LLM）。
- 手动删改 `state/` 或 SQLite 数据库来「重置重跑」（应通过 `sync` 或按实时平台状态核销）。
- 用新数据覆盖生产 `data/`，或在代码更新时打包公开本地数据。
