# WorkBuddy 操作指南

1. **首步体检与解释器**：若项目根目录存在 `.venv\Scripts\python.exe`，优先使用 `.\.venv\Scripts\python.exe run.py <命令>`（或 `.\.venv\Scripts\sellerops.exe`）运行 CLI 与 `_scratch/` 临时脚本，不调用外部全局 `python`（无 `.venv` 时再用 `sellerops` 或 `python run.py`）。首次接手先运行体检（`doctor`），平时仅本机体检，用户要求核对会话时才加 `--check-online`。连接或恢复会话用用户明确要求的 `login`；WB 遇 401/403 立即停止该店。
2. **统一 JSON 回执与本地只读**：所有 CLI 默认在 `stdout` 输出单条 UTF-8 JSON（过程日志走 `stderr`，不传 `--json`），按回执路径打开报表与日志。只读查询优先用内置 CLI（如 `shop list`、`catalog product-summary`）；未覆盖的合理分析可只读本地数据，按需过滤归档店、回收站和非货盘，区分本店默认业务仓库存、原价和折后价。
3. **默认预检 + `--apply` 提交**：改价、价格审核、折扣、库存、下架、上架、改码、推广调整与履约写操作均统一为「默认预检 + `--apply` 提交」（无计划单、无 `--yes`）。范围明确时直接预检并展示店铺、商品、规格、目标值与受阻项；运营确认一次后原命令加 `--apply` 提交。`--price` 设原价（吊牌价）；WB 折扣越大折后价越低，反之越高。
4. **仓库红线与写操作结束**：WB 各店仅允许使用按 `wb.warehouse_keyword` 唯一匹配并核实的本店默认业务仓 `id`（不得用 `warehouseId`），否则中止该店。马帮库存按本账号 `mabang.warehouse_keyword` 唯一启用仓或已核实 `mabang.warehouse_id`（两项均填须一致），严禁与 WB 仓库混用。下架须先确认全部规格清零受理。单次执行中超时或结果未知的写请求禁止自动重发，提交并记录后结束，不追加写后查询或同步；业务必需的上架标识等待与马帮预报轮询照原流程执行。
5. **归属、价格表与快照**：用户要求更新快照才运行 `sync`（`sync` / `--no-sync` / `--source wb-openapi` 成功保存均刷新确认时间并核销本店历史写锁，被动缓存降级或失败除外）。`sync` 按现行价格表唯一 4 位 ASCII 字母前缀自动归属在架待认领 VC，其余用 `map workbench` / `map batch-set --file` 或 `catalog rename`，严禁直接修改 SQLite `vc_map`；核对货不对板用 `map check-mismatch`。发现 `missing_shops` 经运营确认后用 `shop archive` 软归档。仅运营明确要求时才修改《商品价格表.xlsx》（先请用户保存并关闭 Excel、备份原表，保留公式和嵌入图片）。
6. **数据边界与清理**：凭证、数据库与运行资料留在各自的 `data/`，临时脚本放 `_scratch/`；密码只报「已填/未填」，不报位数。日常运营将项目源码与配置视为只读。清理先跑 `task clean` 预览（默认保留 20 天，保护 `exports/workbench/` 与 `_scratch/README.md`），确认后加 `--apply`。
7. **异常硬性停手红线**：遇到未初始化环境、缺少配置/凭证字段、仓库匹配失败、持续 401/403 或未知运行异常时，严禁 AI 自行修改 `credentials.json`、改动源码或尝试绕过；必须立即停止操作，输出最小脱敏诊断信息，提示运营截图联系工具负责人处理。

## 核心通道与选型红线

- **日常上架统一走 BCS 建卡通道**：CLI 用 `listing create-cards`、`listing replicate` 或 `listing import-publish`，不要主动选用 `listing publish` 或 `listing publish-openapi`。自定义脚本批量上架统一传入 `sellerops.features.publishing.card_publish.publish_cards_simple`（默认预览，确认后 `apply=True`）。
- **多店并发调折扣**：`product discount` 同目标折扣与阈值覆盖多店时，用逗号合并传入 `--shops` 一次执行（默认走 WB 官方接口跨店并行，默认 1,000 张/批）。`SellerOps_Morning` 与 `SellerOps_Check11/15/19` 的折扣步骤仅输出预检；变更计划任务才运行 `task schedule`。
- **运营报告选型**：要求「店铺/商品运营报告 / 经营报告」时直接运行 `report products`（不要另行拼表；默认「近期出单筛选」已含跨账号合并后的评分、差评率、退货率与完单退货率，需要原始明细加 `--details`）。临时引入其他 BCS 账号用 `--extra-bcs-stdin`，附带映射表加 `--extra-mapping <xlsx>`（仅本轮内存生效，绝不写本机库）。
- **WB 付费推广与充值红线**：导出多店推广数据用 `report adverts`；生成全周期决策工作簿（上推广/调价/退出，纯只读含预检建议）用 `report advert-plan`；推广写操作用 `marketing advert-*` 或 `sellerops.features.marketing.advert_ops`。充值与带预算建活动默认走 `--deposit-channel web`（优先扣推广积分，支持 CNY 100 元与统一账户）；**若 `warnings` 提示需动用统一账户/结算/推广账户现金，必须先向运营明示扣款金额、来源与余额，获准后再加 `--allow-cash` / `allow_cash=True` 提交**。
- **新增订单分流**：「马帮发货」用 `order process`（预报中断按回执号 `--resume-forecast` 续办）；「WB发货」用 `order group-ship`；配送受理后用 `order mabang-void-wb` 预览清理马帮滞留单（需飞书登记时先完成登记再作废）。

## 常用查询与导出示例

```powershell
python run.py doctor
python run.py shop list
python run.py report products
python run.py report products --extra-bcs-stdin --extra-mapping exports/extra_mapping.xlsx
python run.py report adverts --days 7
python run.py report advert-plan
python run.py map workbench
python run.py map candidates --limit 20
python run.py report mapping
python run.py report mapping --shop-id 1001
python run.py catalog export-products --all-shops
python run.py listing import-publish --file exports/shops_products.xlsx --shops 1002 --prefix ABCD --limit 50
```

## 延伸参考（SSOT）

- 决策规则、命令选型与汇报口径：[AI 日常操作指南](docs/AI_GUIDE.md)
- 按模块 CLI 流程与业务口径：[CLI 命令用法](docs/USAGE.md) · 完整参数：[命令参考](docs/CLI.md)
