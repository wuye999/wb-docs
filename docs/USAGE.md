# CLI 命令用法

本文件按业务模块汇总 CLI 操作流程、关键参数边界与业务统计口径，供命令行使用者与 AI 按需查阅。完整参数以自动生成的 [命令参考](/docs/CLI.md) 为准，AI 决策与汇报规范见 [AI 日常操作指南](/docs/AI_GUIDE.md)，运营大白话手册见 [用户使用手册](/user-guide/README.md)。

## 通用约定与读写边界

- 在项目根目录运行示例；店铺 ID `1001`、商品码 `123456789`、商品名和回执号均为占位值。
- 所有命令默认在 `stdout` 输出单条 UTF-8 JSON 回执（`ok`、`summary`、`data`、`next_action`，过程日志走 `stderr`，不传 `--json`）；所有写操作统一为「**默认预检 + `--apply` 提交**」（无计划单、无 `--yes`）。

| 操作类型 | 代表命令 | 执行行为 |
| --- | --- | --- |
| 本机检查与预览 | 任意 `--help`、`doctor`、不加 `--apply` 的 `task run`/`schedule` | 离线检查或打印步骤（`doctor` 缓存失效时短查 GitHub，联网鉴权加 `--check-online`） |
| 本地查询与工作台 | `shop list`、`catalog product-summary`/`export-products`、`map workbench`/`candidates`/`check-mismatch`、`report mapping` | 仅读本地快照与映射，按需导出 HTML / Excel |
| 本地归属修改 | `map batch-set`、`catalog rename` | 前者默认预检、加 `--apply` 写库；后者直接更新本地归属 |
| 平台查询与报表 | `report products`/`adverts`/`advert-plan`/`vc-sales`/`orders`/`delivery`/`ratings`、`order list`、`product check-dimensions`、`marketing ads`/`audit`/`advert-balances`/`advert-list`/`advert-stats`、`support chats`/`appeals` | 只读平台并导出报表（`order list` 默认先同步订单，可加 `--no-sync`） |
| 快照更新 | `sync` | 默认 BCS 同步再读缓存；`--no-sync` 直读 BCS 缓存；`--source wb-openapi` 直读 WB 中国区接口 |
| 业务写入与任务 | `product *`、`listing *`、`marketing enroll`/`advert-bids`/`advert-nms`/`advert-deposit`/`advert-create`/`advert-control`、`order *`、`support questions`/`watch-*`、`task run`/`schedule`/`clean` | 默认预检，确认后加 `--apply` 提交；写后不追加查询或同步 |
| 会话与 AI 测试 | `login`、`support ai-test` | 回写平台凭证或调用真实 LLM |

## 商品映射与人工审核

```powershell
python run.py shop list
python run.py catalog product-summary --shops 1001,1002 --name-contains "示例" --sort shops --limit 10
python run.py sync --all
python run.py sync --shop-id 1001 --no-sync
python run.py sync --needs-refresh
python run.py sync --source wb-openapi --parallel 4
python run.py map workbench
python run.py map candidates --limit 20
python run.py map batch-set --file "_scratch/待认领审核.json"
python run.py map batch-set --file "_scratch/待认领审核.json" --apply
python run.py map check-mismatch --cn "示例商品" --days 7
python run.py report mapping --shop-id 1001
python run.py catalog rename --vc "BCS-TEST-123456789" --cn "修正后的商品名"
```

- **本地查资产**：`shop list` 返回每店快照状态、在架/回收站条数（未同步为 `null`）；`catalog product-summary` 按中文名汇总活跃店已归属在架货盘的原价区间（按币种）、折扣区间与默认业务仓库存。`doctor`、`shop list`、`catalog product-summary` 及商品预检均附带 `data.snapshot_freshness`。
- **快照同步 `sync`**：范围参数 `--shop-id`、`--shops`、`--all` 互斥（默认全店）；`--needs-refresh` 筛选超期/未确认/无快照在营店（与 `--no-sync` 互斥）。BCS 后台同步默认并发 2（`--bcs-parallel 1..4`），总预算 30 分钟（同步阶段截止于第 25 分钟，单店轮询上限 600 秒）；`--source wb-openapi` 默认 4 店并发（`--parallel`），不依赖 WB 网页会话且失败不回退旧缓存。`bcs_synced`、`bcs_cache_only`、`wb_openapi` 成功保存均刷新确认时间并核销本店历史写锁，被动降级缓存（`bcs_cache_fallback`）保留原确认时间与旧锁。`sync` 按现行价格表唯一 4 位前缀自动归属在架待认领 VC（来源 `prefix`）；完整清单缺失活跃店时见 `data.missing_shops`，经运营确认后用 `shop archive` 软归档（恢复用 `shop restore`）。
- **工作台与归属导入**：`map workbench` 在 `exports/workbench/` 生成分页待认领 HTML（默认每页 300 组，按「前缀命中 → 倍数参考 → 待手动归属」排序，默认 1–10 倍、误差 ≤1 元且 ≤1%）；导出 JSON 含全部跨页已处理完整 VC。`map batch-set` 支持 `map`/`mapped`、`rebind`、`exclude`、`block`、`unblock`（默认返回前 100 条 `updated_vcs`，全量加 `--full`）。
- **货不对板双路交接**：`map check-mismatch` 逐店核对前缀冲突与售价倍数（任意正整数倍，容差 ≤1 元或 ≤2%），主图由运营人工比对。勾选导出 `货不对板vc.json` 或复制完整 VC 后：线上挂错货按店铺和完整 VC 用 `product trash` 预览下架；本地归属错/非货盘另建含 `action` 的审核 JSON 走 `map batch-set --file`；两项都需要时**先下架、再排除**。

## 改价与库存

```powershell
python run.py product price --shops 1001 --name "示例商品" --price 55
python run.py product price --shops 1001 --name "示例商品" --keep-price --discount 35
python run.py product price --shops 1001 --name "示例商品" --price 55 --apply
python run.py product stock --shops 1001 --vc "BCS-TEST-123456789" --amount 20
python run.py product dimensions --shops 1001 --name "示例商品"
python run.py product dimensions --shops 1001 --vc "BCS-TEST-123456789" --dims "10*20*30/0.5"
python run.py product check-dimensions --shops 1001 --type all
python run.py product trash --shops 1001 --vc "BCS-TEST-123456789"
python run.py product banned --shops 1001 --limit 10
python run.py product clean --target draft --shops 1001 --limit 10
python run.py product review-price --shops 1001
```

- **范围与方向**：`--shops` / `--all-shops` 选店；`--name` 精确中文名，`--name-contains` 包含匹配，`--sku` 按卖家 SKU，`--vc` 按完整 VC，`--all-products` 全品。`--price` 为正整数原价（吊牌价）；保价调折扣用 `--keep-price --discount D`；系统拦截目标价 ≤ 已知原价一半的商品。库存必须显式传 `--amount`（清零传 `0`），仅操作各店默认业务仓。可显式加 `--channel bcs` 切 BCS 通道（BCS 保价要求各规格同价且精度到分）。
- **按动作最小必要字段与定向补齐**：默认基于本地映射与快照；已有本店商品缺必要标识（`nmId` / `chrtId`）时，提交前按本店官方接口按完整 VC 仅在内存定向补齐（不刷新快照或换通道，401/403 阻止该店）：

| 操作 | 必要字段 | 说明 |
| --- | --- | --- |
| 设置库存 | 本店唯一 `chrtId` + 默认业务仓 `id` | 不要求旧库存/现价/尺寸；`--resolve live` 仅查询默认业务仓实时库存 |
| 改原价 / 保价调折扣 | 本店 `nmId` + 目标价或折扣 | 仅调折扣不传价格；按原折扣阈值筛选时读 WB 官方当前值 |
| 改包装尺寸 | 本店 `nmId` + 目标尺寸（省略 `--dims` 取价格表） | 不要求旧尺寸或库存 |
| 下架（`trash` / `banned`） | 本店 `nmId` + 完整 `chrtId` + 默认业务仓 `id` | 先清全部规格库存，任一规格失败或回执不完整则阻止该卡移回收站 |
| 清理（`clean`） | `--target draft` / `trash` / `all` | 回收站需归零时先经 BCS 清默认业务仓，再经 WB 删除 |

- **价格审核**：独立审核用 `product review-price`（`quarantineGoods: null` 表示暂无待审）；仅运营明确要求整合时才加 `--auto-review`。

## 发布商品、跨店同步与改码

### 日常上架与跨店复制（BCS 通道）

日常上架统一走 BCS 建卡通道（`create-cards` / `replicate` / `import-publish`），不要主动选 `publish` 或 `publish-openapi`：

```powershell
python run.py listing create-cards 123456789 --shops 1001 --sku SKU-1 --vc "BCS-TEST-123456789" --price 59 --dims "10*20*30/0.5" --stock 20
python run.py listing create-cards --file "examples/publish.example.json" --shops 1001
python run.py listing replicate --source-shops 1001,1002 --shops 1003 --price-source minimum --price-multiplier 10 --stock 999 --all-products
```

- **编码与归属**：`create-cards` 须确认价格表商品（`--sku` 或唯一 `--cn`），编码优先级 `--vc` > `--prefix` > 价格表唯一前缀（缺唯一前缀时补 `--prefix`，或先 `--random-prefix` 预检生成候选 VC，确认后再显式传 `--vc`/`--prefix` 加 `--apply`）；平台明确受理后写入 `vc_map`（来源 `publish`）。
- **查重与定价**：`create-cards` 与 `replicate` 逐目标店按完整 VC 及 ≥6 位最长连续源数字段查重（覆盖含回收站快照与未核销提交记录）。`replicate` 按完整 VC 合并源店，`--price-source` 支持 `snapshot`（默认）或 `minimum`（价格表最低售价 × `--price-multiplier`，精确到分），默认库存 999（显式 0 保留）。BCS 建卡默认用 `card.json` 合成单规格（尺码 `0`）；当日已提交 + 待提交超 1,000 张时逐店弹出 `[警告]` 建议分批。
- **Python 批量入口**：自定义脚本统一构造字典列表调用 `sellerops.features.publishing.card_publish.publish_cards_simple`（默认 `apply=False` 预览，确认后 `apply=True`）。

### 导出标准商品表与导入他人表格上架

```powershell
python run.py catalog export-products --shops 1001
python run.py catalog export-products --all-shops
python run.py listing import-publish --file exports/shop_1001_products.xlsx --shops 1002,1003 --prefix ABCD --price-multiplier 1.2 --stock 999 --limit 50
```

- `catalog export-products` 只读本地快照，过滤回收站与人工排除，按 ≥6 位最长源数字段跨店去重，导出 13 列单 Sheet XLSX（单店 `exports/shop_<id>_products.xlsx`，多店/全店 `exports/shops_products.xlsx`）。外发须保留原表头及「源数字码」、原 `vendorCode`、本店 `nmId` 等交换列。
- `listing import-publish` 支持标准 `.xlsx` 与同表头 UTF-8 `.csv`；`--prefix` 为 4 位大写字母，生成 `BCS-<PREFIX>-<源数字码>`；`--limit` 按查重和校验后的待提交商品分批（0 不限），跳过明细写入 `商品操作跳过_*.csv`。

### 备用官方上架、跨店内容同步与 VC 规范化（Open API）

以下三条命令走 WB 中国区官方接口（不依赖 WB 网页会话）：

```powershell
python run.py listing publish-openapi --source-shop 1001 --shops 1002,1003 --vc "BCS-TEST-123456789" --price 59 --stock 20
python run.py listing publish-openapi --nm 123456789 --vc "BCS-TEST-123456789" --shops 1002 --price 59 --dims "10*20*30/0.5"
python run.py listing publish-openapi --file "examples/publish-openapi.example.json" --shops 1002
python run.py listing publish-openapi --resume --shops 1002 --vc "BCS-TEST-123456789"
python run.py listing sync-cards --source-shop 1001 --vc "BCS-TEST-123456789" --shops 1002,1003
python run.py listing sync-cards --source-shop 1001 --nm 123456789 --fields title,description,dimensions --shops 1002
python run.py listing normalize-vc --shops 1001,1002 --name "示例商品"
```

- **备用官方上架（`listing publish-openapi`）**：仅 BCS 通道不可用时使用。支持自有源店（`--source-shop` 配 `--vc/--nm/--all`，自动剥离源 `nmID/chrtID`/条码/证书 ID 并生成新条码）与任意 WB 商品码（从公开 `card.json` 映射类目属性，有尺码商品须在 `--file` 的 `card.sizes` 显式列出）。`--price` 为目标店币种正整数，`--stock` 默认 999。提交后执行「建卡 → 有限等待新 `nmID/chrtID` 与条码核对（默认 `--wait-timeout 1800`、`--wait-interval 15`）→ 上传图片 → 设置默认业务仓库存」；超时保留阶段记录，用 `--resume`（仅配 `--shops/--vc`，不混新参数）预览续办并加 `--apply` 提交。
- **跨店内容同步（`listing sync-cards`）**：按完整 VC 将源店最新官方卡片同步至目标店（不新建、不恢复回收站、不改价/折扣/库存）。默认 `--fields` 为 `title,description,brand,dimensions,characteristics,photos,video`（可选额外 `sizes`/`documents`/`gtin`/`kizMarked`；未选字段从目标原卡完整保留）。属性按 ID 合并且源空白不覆盖目标原值。**视频保护**：源有视频目标无视频时自动补齐；源无视频不删目标原视频；双方均有视频默认保留目标原视频（传 `--force-video` 才强制覆盖）；媒体合并提交前自动解析视频直链，无法解析原视频时阻止更新以防静默丢视频。
- **历史 VC 前缀规范化（`listing normalize-vc`）**：将随机 4 位前缀改为价格表唯一前缀并原样保留尾部（冲突追加 `-1`、`-2`，超过 72 字符阻止）。最多 4 店并发实时读取（含回收站），任一店读取不完整整轮零提交；同旧 VC 跨店分配统一新码，每批 ≤1,000 卡且 ≤10 MB 串行提交。仅提交远端改码，不修改本地价格表/快照/映射；提交后对该店运行 `sync` 核销写锁。

## 折扣、促销与 WB 付费推广

### 折扣、促销报名与推广审计

```powershell
python run.py product discount --shops 1001,1002 --name "示例商品" --target 50
python run.py product discount --shops 1001,1002 --threshold 55 --below 40 --target 50 --all-products
python run.py product discount --channel bcs --shops 1001 --threshold 50 --target 50 --all-products
python run.py marketing enroll --shops 1001
python run.py marketing ads --shops 1001
python run.py marketing audit --shops 1001 --mode both --days 7
```

- `product discount` 的 `--target`（0–100）必填；WB 折扣越大折后价越低。`--threshold`（严格大于）与 `--below`（严格小于）取并集；大批量指定 VC 时可用 `--vc-file <路径>`（支持每行一个 VC 或 JSON 字符串数组，同样适用于 `price`/`stock`/`trash`/`dimensions`）。默认通道读写均走 WB 官方价格/折扣接口（自动跨店并行，默认 1,000 张/批，无需网页 Cookie），多店同规则用逗号合并传入 `--shops` 一次执行；全店分页不完整时该店零提交。`marketing audit` 结合飞书登记与推广信息输出缺口/浪费建议，不自动改动广告。

### WB 付费推广管理与报告

```powershell
python run.py report adverts --days 7
python run.py report advert-plan
python run.py report advert-plan --bids-only --no-snapshot
python run.py marketing advert-balances
python run.py marketing advert-list --shops 1001,1002 --export-csv
python run.py marketing advert-stats --shops 1001,1002 --days 7 --export-csv
python run.py marketing advert-bids --shops 1001 --adverts 123456 --search-bid 0.45 --rec-bid 0.35
python run.py marketing advert-bids --name "示例商品" --factor 1.1 --clamp-to-min
python run.py marketing advert-nms --shop 1001 --advert 123456 --add-name "示例商品"
python run.py marketing advert-deposit --shop 1001 --adverts 123456 --amount 100
python run.py marketing advert-create --shop 1001 --name "示例商品-牙膏" --cn "示例商品" --payment-type cpc
python run.py marketing advert-create --shop 1001 --name "示例商品-牙膏" --cn "示例商品" --subject-id 438 --payment-type cpc
python run.py marketing advert-control --shop 1001 --adverts 123456 --op pause
```

- **`report adverts`（只读）**：生成 5 页多店推广数据工作簿（店铺汇总、按商品汇总、活动明细、商品明细、报表说明），默认近 7 天、`--status 9,11`（可加 `7` 含已结束活动）。
- **`report advert-plan`（只读）**：生成 5 页 WB 推广全周期决策工作簿（决策总览、上推广建议、在投调价建议、下推广与退出、覆盖与假设），附默认预检命令，绝不自动写入平台；默认将轻量历史快照落库（`--no-snapshot` 关闭，`--bids-only` 仅算在投调价与退出）。
- **出价与类目防呆**：CPC 用 `--search-bid` / `--rec-bid`，CPM 统一出价用 `--combined-bid`，支持 `--delta` / `--factor` / `--align-to min`；低于平台底价默认拦截（`--clamp-to-min` 抬升至底价）。WB 单活动仅允许单一类目（`subjectId`），`advert-create` 可省略 `--subject-id`（单类目商品会自动按 WB 实时类目推断并校验；若跨类目，预检会自动拦截并列出各 `subjectId` 分组供分别建活动），`advert-nms` 同样自动校验并拦截跨类目商品。
- **积分优先充值与现金补扣红线**：`advert-deposit` / `advert-create --deposit` 默认 `--deposit-channel web`（复用 WB 网页会话，支持 CNY 100 元充值与统一账户；可选 `--deposit-channel openapi` 走官方接口）。优先用推广积分（`cashbacks` 次之 `bonus`），积分不足补扣现金时在 `warnings` 明确提示金额、来源与余额，CLI 提交动用现金必须显式附加 `--allow-cash`（严禁扣现金加 `--bonus-only`）。复杂跨店规则可在 `_scratch/` 调用 `sellerops.features.marketing.advert_ops`（写函数同样默认 `apply=False`）。

```python
from sellerops.features.marketing import advert_ops

balances = advert_ops.fetch_balances()
preview = advert_ops.adjust_bids(vcs=["BCS-TEST-123456789"], search_bid=0.50, recommendations_bid=0.35, apply=False)
dep_preview = advert_ops.deposit_budget(1001, 123456, 100, apply=False)
```

## 订单履约与飞书

```powershell
python run.py order list --shops 1001 --days 1 --no-sync
python run.py order match
python run.py order forecast --check
python run.py order forecast --resume-forecast "F20261201-001"
python run.py order process
python run.py order process --shops 1001,1002
python run.py order process --mabang-account main
python run.py order process --resume-forecast "F20261201-001" --apply
python run.py order register --scope all --date 2026-10-01
python run.py order deduplicate --limit 20
python run.py order stock-register
python run.py order stock-days
```

- **发货分流与默认范围**：按价格表「发货方式」分流（`马帮发货` 须填「马帮库存SKU」，`WB发货` 走发货群，`不处理` 跳过；缺失或无效报 `NO_SKU`）。`order process` / `match` / `forecast` / `register` / `mabang-void-wb` 默认 `--days 0`（不限日期）且**默认覆盖全部已配置马帮账号与店铺**，也可用 `--shops` 与 `--mabang-account`（逗号分隔，同时指定取交集）收窄范围；分页异常直接中止。`order process` 按账号顺序执行「匹配 → 预报上传与轮询 → 交运」，完成后汇总写入共享飞书表（缺飞书时自动跳过登记）。
- **预报断点续办**：预报建批与上传按马帮账号独立保存断点状态（`state/mabang-forecast.<账号>.json`）并输出回执 ID。中断后严禁重跑建批，先用 `--resume-forecast <回执ID>` 预览实时状态，确认后加 `--apply` 续办（自动定位所属账号并校验范围；仅补传未发上传的批次、轮询处理中批次，全部成功且 `failNum=0` 才交运；`order process --resume-forecast` 自动跳过重复换 SKU 并衔接飞书登记）。重新预检时自动按马帮实时列表核销已完结/未生效旧回执。
- **飞书辅助命令**：`order register --apply` 全量分页去重后增量登记；`order deduplicate` 清理已有重复；`order stock-register --apply` 须拉齐全部马帮账号且无跨账号同名 SKU 冲突后才清空重建共享库存表（局部 `--shops` / `--mabang-account` 仅支持 dry-run 预览）；`order stock-days` 默认补今日，显式 `--begin`/`--date` 进入会删早于起始日旧列的区间模式。

### WB 发货群供货与 PDF

```powershell
python run.py order group-ship
python run.py order group-ship --shops 1001 --name "示例商品"
python run.py order group-ship --shops 1001 --name "示例商品" --apply
python run.py order group-ship --shops 1001 --resume --apply
```

- 单独查询 BCS 店铺的 WB FBS 新增订单，按完整 VC 匹配本店默认业务仓内「WB发货」商品，同店同名合为一个供货（每次加单 ≤100 单，超过分批加入同一供货）。
- 提交后在 `exports/fbs_shipments/YYYYMMDD/` 导出供货码 PDF（58×40mm）与订单标签 PDF（40×30mm）。配送已受理但漏导 PDF 时用 `--resume --apply` 补取；异常中断记录在下次预检时按 WB 实时新单自动核销。

### WB 已供货订单的马帮侧作废

```powershell
python run.py order mabang-void-wb
python run.py order mabang-void-wb --shops 1001,1002
python run.py order mabang-void-wb --supply-id WB-GI-1234567 --apply
```

- WB 配送受理后，用于清理马帮滞留待处理副本（**需飞书登记时，先完成 `order register` 或 `order process` 再作废**）。逐单校验 5 道关（WB 仍在原供货且已转配送、店号单号一致、价格表仍为 `WB发货`、马帮未预报/未选渠/未交运/未开票），只作废马帮配货库副本，绝不影响 WB 买家订单。逐单 CSV 回执见 `data.artifacts.csv`（区分 `ACCEPTED` / `BLOCKED` / `FAILED` / `UNKNOWN`）。

## 经营报告、销量与客服

### 商品运营报告（report products）

```powershell
python run.py report products
python run.py report products --shops 1001,1002 --wb-region cn
python run.py report products --order-days 30 --feedback-days 365 --out exports/product_report.xlsx
python run.py report products --details
python run.py report products --extra-bcs-stdin --extra-mapping exports/extra_mapping.xlsx
```

- **数据源与并发**：只读 WB Open API（默认 `.ru`，中国区传 `--wb-region cn`，多店最多 4 店并发）+ 本机快照与归属，无需飞书（旧参数 `--url`/`--table` 已移除）。日期统一 UTC+8 含今天，仅统计各店默认业务仓。订单接口按每店 60 秒间隔限流，评价 0.35 秒间隔；429 停止该阶段并标未知，401/403 停该店。
- **临时引入其他 BCS 账号与映射表**：`--extra-bcs-stdin` 通过子进程标准输入管道传入 UTF-8 `fetch(...)` 抓包（上限 1 MiB，支持多块，仅在内存中解析会话认证且不落盘、不写本机配置，仅补充统计，`--shops` 只筛本机目标店）。可重复传 `--extra-mapping <xlsx>`（校验含 `vendorCode` 与 `产品中文名` 列）在本轮内存补齐临时账号随机前缀 VC 的中文名——**本机现行归属、历史归属与非货盘始终优先，绝不写本机库**，且仅精确命中本机现行价格表中文名的候选才进「近期出单筛选」。
- **核心统计口径**：
  - **分组键**：按 VC 中唯一最长的连续数字段跨店归组。
  - **有效出单（口径 A）**：近 7/14 天仅计在途（`created`）和已买断（`buyout`），每行计 1 件，采集窗口至少覆盖 `max(order_days, 14)` 天。
  - **退货口径（按 `--order-days` 1–31，默认 30）**：退货取消数 = `cancel` + `return` + `returnDefective`；退货率 = 退货取消数 ÷ 订单数；完单数 = `buyout` + 退货取消数（不含在途和未知）；**完单退货率** = 退货取消数 ÷ 完单数（分母为 0 留空）。
  - **差评口径**：1–2 星为差评，**差评率** = 1–2 星差评数 ÷ 评价数；评价默认全历史（`--feedback-days 0`），按评价 ID 去重，均分为所取评价算术平均。
- **默认工作表与 `--details`**：默认输出「低评分VC（合并评分 ≤3.5 且本机目标店在架）」「高退货率VC（完单退货率 ≥30% 且本机目标店存在）」「近期出单筛选（近 14 天有有效出单、排除已知低分/高退货风险、精确命中现行价格表且排除历史删行归属，直接展示合并评分、差评率、退货率、完单退货率及本机缺口/待确认店铺）」「数据覆盖说明」「店铺数据覆盖」「异常与缺失」。加 `--details` 追加 `VC指标汇总`、`差评明细`、`订单明细` 三张表。有采集错误仍导出部分结果并返回非零。

### 销量、订单、配送与评价查询

```powershell
python run.py report vc-sales --shops 1001 --days 7
python run.py report orders --shops 1001 --days 30
python run.py report delivery --shops 1001 --days 7
python run.py report ratings --shops 1001 --days 7 --stars 4,5
python run.py report ratings --shops 1001 --days 30 --negative
python run.py report ratings --shops 1001 --days 7 --min-feedbacks 0
```

- `report vc-sales`（默认近 7 天，2 张汇总表）与 `report orders`（默认近 30 天，4 张表含中文状态明细）均按北京时间下单日、默认业务仓统计；如需与 WB 网页端对账，加 `--date-field updated --timezone Europe/Moscow --all-warehouses`。
- `report ratings` 默认 `.ru`、近 365 天（`--days 0` 全历史），好评 `--stars 4,5`，差评 `--negative` / `--bad`，`--min-feedbacks 0` 从同店在架快照补入零评价商品；有 `data.failed_shops` 返回非零但仍导出可用结果。

### 买家提问、聊天与 AI 客服

```powershell
python run.py support questions --shops 1001 --no-detail
python run.py support questions --shops 1001 --question-id "QUESTION_ID" --reply "回复内容"
python run.py support chats --shops 1001 --limit 10 --no-detail
python run.py support appeals --shops 1001 --days-max 5
python run.py support watch-questions --shops 1001 --mode back --once
python run.py support watch-chats --shops 1001 --mode back --once
python run.py support ai-test --qa "examples/ai_test_qa.example.json"
```

- `support questions` 回复单条提问默认预览、加 `--apply` 发送（批量回复本店全部未处理须显式 `--reply-all --apply`）。
- 监听默认 `front` 只展示；`--mode back` 调用 LLM 生成草稿，须 `--apply` 才自动发送；`--once` 单轮遇错非零退出，持续监听按 Ctrl+C 停止；`watch-chats` 默认只看最近 72 小时。`support ai-test` 调用真实 LLM 并写对照报告，不向买家发送。

## 每日任务与定期清理

```powershell
python run.py task run morning --all-shops
python run.py task run adjust-discounts --all-shops
python run.py task schedule
python run.py task schedule --all-shops --apply
python run.py task schedule --remove --apply
python run.py task clean
python run.py task clean --days 30 --apply
```

- `task run morning --apply` 提交促销报名后输出折扣预检；`task run adjust-discounts --apply` 仅输出折扣预检（目标 `--target 50`）。`task schedule --apply` 注册 Windows 任务 `SellerOps_Morning`（09:00）与 `SellerOps_Check11/15/19`（11:00/15:00/19:00），绑定当前解释器与路径，移动目录需重注册；日志写入 `data/logs/YYYY-MM-DD/daily_YYYYMMDD.log`。
- `task clean` 默认预览 20 天前的 `data/logs/`、同级 `exports/`（以及默认数据目录时的 `_scratch/`），加 `--apply` 删除过期文件与空子目录，始终保护 `exports/workbench/` 与 `_scratch/README.md`，跳过符号链接与目录联接并报告。
