# 命令参考

由实际命令定义生成。使用方法见 [操作流程](/docs/USAGE.md)。
全局参数 `--data-dir` 可放在子命令前或后。命令默认输出单个 JSON 对象，帮助输出文本。商品写操作默认预检，加 `--apply` 提交。

## shop list

查看本地店铺、快照来源时间和商品条数

实现入口 `sellerops.features.catalog.shops:run_list`

- `--name` 精确查找店名

## shop archive

将店铺软归档

实现入口 `sellerops.features.catalog.shops:run_status`

- `--shop-id` 店铺 ID

## shop restore

恢复店铺

实现入口 `sellerops.features.catalog.shops:run_status`

- `--shop-id` 店铺 ID

## catalog rename

纠偏/修改商品中文名（按卖家 SKU 重绑）

实现入口 `sellerops.cli.catalog_handlers:run_mapping_rename`

- `--vc` 要改名的 vendorCode
- `--cn` 新产品中文名
- `--reason` 改名原因说明
- `--file` 批量改名 JSON 文件路径（含 [{'vc': ..., 'cn': ...}]）

## catalog export-products

导出店铺标准商品表（.xlsx，不含底价；默认按源数字码跨店去重，便于查看与分享上架）

实现入口 `sellerops.features.catalog.export_products:run`

- 必选其一 --shops / --all-shops
- `--shops` 来源店铺 ID，逗号分隔
- `--all-shops` 导出全部活跃店铺
- `--out` 输出路径 .xlsx（单店默认 exports/shop_<shop_id>_products.xlsx，多店或 --all-shops 默认 exports/shops_products.xlsx）

## catalog product-summary

离线按商品中文名汇总在架货盘的价格、折扣和默认业务仓库存

实现入口 `sellerops.features.catalog.product_summary:run`

- 最多选一项 --name / --name-contains
- `--shops` 店铺 ID，逗号分隔（默认全部在营店铺）
- `--name` 精确匹配完整中文名
- `--name-contains` 匹配中文名子串
- `--sort` 按商品条数降序、覆盖店数降序或中文名升序（默认 count）（count / shops / name）
- `--limit` 最多返回 N 个中文名组（0=不限）

## product price

改价或按显式价格意图设折扣（默认 WB 后台，默认预览）

实现入口 `sellerops.cli.product:run_price`

- 必选其一 --shops / --all-shops
- 必选其一 --sku / --name / --name-contains / --prefix / --vc / --vc-file / --all-products
- 最多选一项 --price / --keep-price
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--sku` 商品价格表卖家 SKU
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--prefix` 商品价格表前缀码
- `--vc` 完整 VC，多个用逗号分隔
- `--vc-file` 从文件读取完整 VC 列表（每行一个 VC 的文本或 JSON 字符串数组）
- `--all-products` 目标店铺全部在架商品，保留人工排除记录（全店折扣按平台清单）
- `--apply` 提交操作（默认预检）
- `--price` 指定正整数价格
- `--keep-price` 保持各规格原价，须同时指定折扣
- `--discount` 折扣 0-100，配合 --price 或 --keep-price
- `--club-discount` BCS 俱乐部折扣 0-100，须明确价格意图
- `--auto-review` 改价后自动「应用新价格」（降价 30-49.9% 进审查时，精确匹配刚改价商品）
- `--chunk` 每批提交条数（≤300，对齐 discount 实践，默认 100）
- `--interval` 批/店间请求间隔秒
- `--channel` WB 支持设置批次，BCS 使用固定批次；俱乐部折扣仅 BCS 支持（wb / bcs）

## product stock

预览库存修改计划（默认 WB 原生在线接口，归零用 --amount 0）

实现入口 `sellerops.cli.product:run_stock`

- 必选其一 --shops / --all-shops
- 必选其一 --sku / --name / --name-contains / --prefix / --vc / --vc-file / --all-products
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--sku` 商品价格表卖家 SKU
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--prefix` 商品价格表前缀码
- `--vc` 完整 VC，多个用逗号分隔
- `--vc-file` 从文件读取完整 VC 列表（每行一个 VC 的文本或 JSON 字符串数组）
- `--all-products` 目标店铺全部在架商品，保留人工排除记录（全店折扣按平台清单）
- `--apply` 提交操作（默认预检）
- `--amount` 目标库存，归零传 0
- `--chunk` 每批提交条数（≤1000，探针实测 1000 可行，默认 500）
- `--interval` 批/店间请求间隔秒
- `--max-pages` WB 游标分页安全上限（--resolve live 时使用）
- `--resolve` snapshot=本地完整规格（默认，缺标识时官方API定向补齐）；live=另读本店默认业务仓当前库存，缺库存记录不减少规格（snapshot / live）
- `--channel` WB 支持实时库存；BCS 仅支持快照和固定批次（wb / bcs）

## product trash

下架（默认 WB 原生 moveNmsToTrash 移回收站；先清库存；不可逆）

实现入口 `sellerops.cli.product:run_trash`

- 必选其一 --shops / --all-shops
- 必选其一 --sku / --name / --name-contains / --prefix / --vc / --vc-file / --all-products
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--sku` 商品价格表卖家 SKU
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--prefix` 商品价格表前缀码
- `--vc` 完整 VC，多个用逗号分隔
- `--vc-file` 从文件读取完整 VC 列表（每行一个 VC 的文本或 JSON 字符串数组）
- `--all-products` 目标店铺全部在架商品，保留人工排除记录（全店折扣按平台清单）
- `--apply` 提交操作（默认预检）
- `--chunk` 每批移回收站条数（≤300，默认 300）
- `--interval` 批间间隔秒
- `--channel` 提交平台，默认 WB 后台（wb / bcs）

## product dimensions

批量修改尺寸（按价格表或 --dims 自定义，dry-run 默认，--apply 执行）

实现入口 `sellerops.features.products.dimension:run`

- 必选其一 --shops / --all-shops
- 必选其一 --sku / --name / --name-contains / --prefix / --vc / --vc-file / --all-products
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--sku` 商品价格表卖家 SKU
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--prefix` 商品价格表前缀码
- `--vc` 完整 VC，多个用逗号分隔
- `--vc-file` 从文件读取完整 VC 列表（每行一个 VC 的文本或 JSON 字符串数组）
- `--all-products` 目标店铺全部在架商品，保留人工排除记录（全店折扣按平台清单）
- `--limit` 每店最多处理 N 条（0=不限）
- `--dims` 自定义尺寸 '长*宽*高/毛重'（例: 8*14*26/0.3）
- `--apply` 真正执行（默认 dry-run）

## product check-dimensions

查询 WB 包装尺寸/重量偏差待验证商品（只读）

实现入口 `sellerops.features.products.dims_check:run`

- 最多选一项 --name / --name-contains
- `--type` dims=尺寸偏差 / weight=重量偏差 / all=两者合并去重（默认 dims）（dims / weight / all）
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--shops` 限定店铺 id 逗号分隔
- `--limit` 每店最多查询 N 条（0=不限）

## product banned

预检被阻止的商品，加 --apply 移至回收站

实现入口 `sellerops.features.products.banned:run`

- 必选其一 --shops / --all-shops
- `--apply` 提交操作（默认预检）
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--limit` 每店最多处理 N 条（0=不限）

## product clean

清理草稿箱/回收站

实现入口 `sellerops.features.products.clean:run`

- 必选其一 --shops / --all-shops
- `--target` basket=回收站 / draft=草稿箱 / all=先草稿后回收站（basket / draft / all）
- `--apply` 真正执行（默认 dry-run）
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--limit` 每店最多处理 N 条，草稿和回收站共用总额，0 为不限

## product discount

设目标折扣，--threshold 只修正超过阈值的商品。BCS 仅支持 --all-products

实现入口 `sellerops.cli.product:run_discount`

- 必选其一 --shops / --all-shops
- 必选其一 --sku / --name / --name-contains / --prefix / --vc / --vc-file / --all-products
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--sku` 商品价格表卖家 SKU
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--prefix` 商品价格表前缀码
- `--vc` 完整 VC，多个用逗号分隔
- `--vc-file` 从文件读取完整 VC 列表（每行一个 VC 的文本或 JSON 字符串数组）
- `--all-products` 目标店铺全部在架商品，保留人工排除记录（全店折扣按平台清单）
- `--channel` （wb / bcs）
- `--apply` 提交操作（默认预检）
- `--target` 目标折扣，必填（0 至 100）
- `--threshold` 仅修改平台当前折扣严格高于此值的商品
- `--below` 也修改平台当前折扣严格低于此值的商品（WB）
- `--limit` 每店最多处理的商品数
- `--chunk` 每批商品数（仅 WB Open API，1 至 1000，默认 1000）

## product review-price

预览价格审核计划（降价 30-49.9% 进审查的商品）

实现入口 `sellerops.features.products.price_review:run`

- 必选其一 --shops / --all-shops
- `--apply` 提交操作（默认预检）
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--limit` 每店最多审核 N 个（0=全部）

## listing replicate

[BCS建卡] 跨店复制上架：把部分覆盖的商品上架到缺失店铺（默认预览）

实现入口 `sellerops.features.publishing.replicate:run`

- 必选其一 --vc / --prefix / --name / --name-contains / --all-products
- 必选其一 --shops / --all-shops
- `--vc` 完整 VC
- `--prefix` 四位前缀
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--all-products` 源店全部商品
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--source-shops` 源店铺 id 逗号分隔（默认全部本地店铺，按完整 VC 去重）
- `--price-source` 价格来源：snapshot=源店快照价格；minimum=商品价格表最低售价（snapshot / minimum）
- `--price-multiplier` 价格来源乘数，按分四舍五入（默认 1）
- `--stock` 上架库存（默认999，可显式设为0）
- `--limit` 初筛后最多准备 N 个候选 VC（0=不限）
- `--apply` 提交操作（默认预检）
- `--interval` 批次上架请求间隔秒
- `--cn-stock` 按中文名指定上架库存：'中文名:库存,...'（未指定默认 999）

## listing publish

[旧通道/不保留完整VC，日常优先用 create-cards] 批量推送 WB 商品到店铺

实现入口 `sellerops.features.publishing.bulk_publish:run`

- 必选其一 --shops / --all-shops
- `nms` WB 商品码列表（支持空格或逗号分隔，如 123456789 123456790）
- `--nm` WB 商品码（逗号分隔多个，兼容命令行参数传参）
- `--vc` 完整 vendorCode（指定单个商品完整 VC；多商品时可用模版如 BCS-TAG-{nm} 或逗号分隔）
- `--prefix` 4位前缀码（如 ABCD 或 BCS-ABCD）
- `--sku` 商品价格表中的卖家 SKU，适用于本次输入商品
- `--random-prefix` 没有唯一登记前缀时，明确允许在预览时随机生成
- `--price` 指定售价（CNY），不填时使用本地快照价
- `--dims` 自定义尺寸重量 '长*宽*高/毛重'（例: 10*20*30/0.5）
- `--length` 包装长 (cm)
- `--width` 包装宽 (cm)
- `--height` 包装高 (cm)
- `--weight` 包装毛重 (kg)
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--stock` 上架库存量（默认 999）
- `--cn` 商品中文名（辅助匹配价格与包装规格）
- `--file` 批量上架文件路径（支持 .txt 每行一个商品码、.json 商品列表或 .csv 表格）
- `--cn-stock` 按中文名指定库存（'中文名:库存,...'）
- `--interval` 批次/商品请求间隔秒（默认 1.0）
- `--apply` 提交操作（默认预检）

## listing create-cards

[BCS建卡] 按 WB 商品码上架，支持保留完整 VC 和自定义详情

实现入口 `sellerops.features.publishing.card_publish:run`

- 必选其一 --shops / --all-shops
- `nms` WB 商品码列表（支持空格或逗号分隔，如 123456789 123456790）
- `--nm` WB 商品码（逗号分隔多个，兼容命令行参数传参）
- `--vc` 完整 vendorCode（指定单个商品完整 VC；多商品时可用模版如 BCS-TAG-{nm} 或逗号分隔）
- `--prefix` 4位前缀码（如 ABCD 或 BCS-ABCD）
- `--sku` 商品价格表中的卖家 SKU，适用于本次输入商品
- `--random-prefix` 没有唯一登记前缀时，明确允许在预览时随机生成
- `--price` 指定售价（CNY），不填时使用本地快照价
- `--dims` 自定义尺寸重量 '长*宽*高/毛重'（例: 10*20*30/0.5）
- `--length` 包装长 (cm)
- `--width` 包装宽 (cm)
- `--height` 包装高 (cm)
- `--weight` 包装毛重 (kg)
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--stock` 上架库存量（默认 999）
- `--cn` 商品中文名（辅助匹配价格与包装规格）
- `--file` 批量上架文件路径（支持 .txt 每行一个商品码、.json 商品列表或 .csv 表格）
- `--cn-stock` 按中文名指定库存（'中文名:库存,...'）
- `--interval` 批次/商品请求间隔秒（默认 1.0）
- `--apply` 提交操作（默认预检）

## listing publish-openapi

[备用/仅BCS通道不可用时] WB Open API 上架，支持按原记录续办

实现入口 `sellerops.features.publishing.open_api_publish:run`

- `--source-shop` 自有源店 BCS 店铺 ID；不传则从公开 CDN 读取任意商品码
- `--nm` 源 WB 商品码，逗号分隔；自有源店模式使用该店商品码
- `--vc` 源店模式为完整 VC 筛选；公开商品模式指定目标完整 VC（支持 {nm} 模板）
- `--all` 源店全部非回收站商品；仅自有源店模式
- `--file` 公开商品 JSON 对象数组：nmId/vendorCode/price，可用 card 覆盖官方字段
- `--shops` 目标店铺 ID，逗号分隔；不可包含源店
- `--price` 新建全部规格的整数价格（目标店币种）；文件可逐项指定 price
- `--dims` 覆盖包装尺寸：长*宽*高/毛重，单位 cm/kg
- `--stock` 本店默认业务仓各规格库存（默认 999，0 保留）
- `--limit` 最多选择 N 个源商品（0=不限）
- `--resume` 按 --shops/--vc 续办已有记录，不重新建卡；沿用原图片和库存计划
- `--wait-timeout` 等待完整商品/规格标识的总时限秒（默认1800，0=只查询一次，最多7200）
- `--wait-interval` 标识查询轮次间隔秒（默认15，范围1..60；仍遵守接口限流）
- `--apply` 提交操作（默认预检）

## listing normalize-vc

WB Open API：纠正历史 VC 前缀，保留原尾部，冲突时追加跨店一致序号

实现入口 `sellerops.features.publishing.vc_normalization:run`

- 必选其一 --vc / --name / --name-contains / --all
- 必选其一 --shops / --all-shops
- `--vc` 完整旧 VC，逗号分隔
- `--name` 已确认的完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--all` 全部非回收站商品；无明确归属的项记录阻止原因
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--apply` 提交操作（默认预检）

## listing import-publish

[BCS建卡] 导入标准商品表并上架（按 --prefix + 源数字码生成目标VC，默认预览，加 --apply 提交）

实现入口 `sellerops.features.publishing.import_publish:run`

- `--file` 标准商品表 .xlsx 或 UTF-8 .csv
- `--shops` 目标店铺 ID，逗号分隔
- `--prefix` 目标 VC 前缀，4 位大写英文字母
- `--price-multiplier` 表中售价的乘数（默认 1.0）
- `--price` 统一售价（CNY），覆盖表中售价和乘数
- `--stock` 上架库存（默认 999，可设 0）
- `--limit` 查重与校验后最多提交的商品组数（默认 0，不限）
- `--interval` 商品组提交间隔秒（默认 0.5）
- `--apply` 提交 BCS 建卡（默认只预览）

## listing sync-cards

WB Open API：按相同完整 VC 将源店商品内容同步到其他店

实现入口 `sellerops.features.publishing.open_api_sync:run`

- 必选其一 --vc / --nm / --all
- 必选其一 --shops / --all-shops
- `--source-shop` 修改后的源店 BCS 店铺 ID（例如示例店铺对应的 1001）
- `--vc` 源店完整 VC，逗号分隔
- `--nm` 源店 WB 商品码，逗号分隔
- `--all` 源店全部非回收站商品
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺
- `--fields` 同步字段：title,description,brand,dimensions,characteristics,photos,video（默认）；可选 sizes,documents,gtin,kizMarked
- `--force-video` 源店与目标店均有视频时强制覆盖目标店原视频（默认仅补空缺视频）
- `--limit` 最多选择 N 个源商品（0=不限）
- `--apply` 真正提交内容/媒体更新（默认预览）

## marketing enroll

促销报名（cookie 会话，applyAll）

实现入口 `sellerops.features.marketing.promo:run`

- `--apply` 真正报名（默认 dry-run 预览）
- `--shops` 限定店铺 id 逗号分隔
- `--days` 查询结束=N天后
- `--days-back` 查询起始=N天前
- `--sleep` 活动间请求间隔秒

## marketing ads

查询 WB 广告推广中被推广的商品（中文名/供应商代码/WB商品码，只读）

实现入口 `sellerops.features.marketing.adverts:run`

- `--shops` 限定店铺 id 逗号分隔（默认全部已填 cookie 店铺）
- `--status` 活动状态ID逗号分隔（默认 4,9,11 = 后台默认视图）
- `--page-size` 活动列表分页大小（默认 100）
- `--max-pages` 活动列表最多翻页数（安全上限，默认 50）
- `--limit` 每店最多拉取 N 个活动（0=不限，翻页到底）
- `--no-cn` 不解析商品中文名（供应商代码仍解析）

## marketing audit

只读：推广 × 销量双向错配审计（gap=该推没推 / waste=在推但没销量该关）

实现入口 `sellerops.features.marketing.promo_gap:run`

- `--mode` 审计方向：gap=该推没推(默认) / waste=该关的(在推广但本店单数<阈值) / both=两个都出（gap / waste / both）
- `--shops` 限定店铺，逗号分隔，支持店铺ID或短名（如 1001 或 示例店铺；默认全部已填 cookie 店铺）
- `--min` 单数阈值（默认 4）：gap=单数≥N；waste=单数<N
- `--days` 近 N 天（含今天，默认 7；仅当未给 --begin/--end/--date 时生效）
- `--date` 单天 YYYY-MM-DD（等价 --begin=--end）
- `--begin` 区间开始 YYYY-MM-DD（单独给按单天处理）
- `--end` 区间结束 YYYY-MM-DD（必须与 --begin 或 --date 同用）
- `--status` 推广活动状态ID逗号分隔（默认 4,9,11 = 含暂停；只算在投用 --status 9）
- `--listed-only` [gap] 只输出「可直接补推」组（默认两组都出）
- `--top` 每组控制台只显示前 N 名（0=全部；CSV 始终写全量）
- `--no-cn` 不补全商品中文名（飞书表内已有的仍显示）
- `--url` 飞书表格地址（可选，默认读配置 feishu.base_url）
- `--table` 飞书表名（默认 订单登记）
- `--page-size` 推广活动列表分页大小（默认 100）
- `--max-pages` 推广活动列表最多翻页数（默认 50）
- `--limit` 每店最多拉取 N 个活动（0=不限）

## marketing advert-balances

只读（Open API）：查询多店推广账户余额、结算额与推广积分

实现入口 `sellerops.features.marketing.advert_cli:run_balances`

- `--shops` 限定店铺 ID 或短名，逗号分隔（默认全部 BCS 店铺）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）
- `--parallel` 多店并发数（默认 4）

## marketing advert-list

只读（Open API）：查询多店推广活动、余额、当前出价与本地 VC/中文名

实现入口 `sellerops.features.marketing.advert_cli:run_list`

- `--shops` 限定店铺 ID 或短名，逗号分隔
- `--adverts` 限定活动 ID，逗号分隔
- `--status` 活动状态 ID，逗号分隔（默认 4,9,11）
- `--payment-type` 筛选出价模式（cpc / cpm）（cpc / cpm）
- `--no-budgets` 不额外查询各活动余额
- `--no-cn` 不解析商品中文名
- `--export-csv` 导出商品出价明细 CSV 到 exports/
- `--out` 指定导出 CSV 路径
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）
- `--parallel` 多店并发数（默认 4）

## marketing advert-stats

只读（Open API）：查询多店推广统计数据（v4/fullstats）

实现入口 `sellerops.features.marketing.advert_cli:run_stats`

- `--shops` 限定店铺 ID 或短名，逗号分隔
- `--adverts` 限定活动 ID，逗号分隔
- `--status` 活动状态 ID，逗号分隔（默认 9,11；支持 7,9,11）
- `--days` 统计最近 N 天（含今天，1~31，默认 7）
- `--begin` 开始日期 YYYY-MM-DD（优先级高于 --days）
- `--end` 结束日期 YYYY-MM-DD
- `--no-cn` 不解析商品中文名
- `--export-csv` 导出活动统计 CSV 到 exports/
- `--out` 指定导出 CSV 路径
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）
- `--parallel` 多店并发数（默认 4）

## marketing advert-bids

调整推广商品出价（默认预检，加 --apply 提交）

实现入口 `sellerops.features.marketing.advert_cli:run_bids`

- `--shops` 限定店铺 ID 或短名，逗号分隔
- `--adverts` 限定活动 ID，逗号分隔
- `--vc` 按完整 VC 筛选，逗号分隔
- `--name` 按商品中文名精确筛选，逗号分隔
- `--name-contains` 按商品中文名包含筛选
- `--nms` 按 WB 商品码 nmId 筛选，逗号分隔
- `--subjects` 按 WB 类目 subjectId 筛选，逗号分隔
- `--payment-type` 筛选 cpc 或 cpm 活动（cpc / cpm）
- `--status` 活动状态 ID，逗号分隔（默认 4,9,11）
- `--bid` 统一固定目标出价（元）
- `--search-bid` CPC/手动搜索目标出价（元）
- `--rec-bid` CPC/手动推荐目标出价（元）
- `--combined-bid` CPM 统一出价目标值（元）
- `--delta` 按当前出价或最低价增减偏移（元，如 +0.05 / -0.05）
- `--factor` 按当前出价倍率调整（如 1.1 / 0.9）
- `--align-to` 对齐基准（min=平台最低价，可叠加 --delta）（min）
- `--placements` 仅调整指定展示位（search,recommendations,combined）
- `--clamp-to-min` 低于最低价时自动抬升至平台最低价而非拦截
- `--apply` 确认提交修改（默认仅预检）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）
- `--parallel` 多店并发数（默认 4）

## marketing advert-nms

推广活动内增删商品（自动校验 WB 类目，默认预检，加 --apply 提交）

实现入口 `sellerops.features.marketing.advert_cli:run_nms`

- `--shop` 目标店铺 ID 或短名
- `--advert` 目标推广活动 ID
- `--add-nms` 待添加的本店 nmId，逗号分隔
- `--remove-nms` 待删除的本店 nmId，逗号分隔
- `--add-vc` 待添加的完整 VC，逗号分隔
- `--remove-vc` 待删除的完整 VC，逗号分隔
- `--add-name` 待添加的商品中文名，逗号分隔
- `--remove-name` 待删除的商品中文名，逗号分隔
- `--no-eligible-check` 跳过可推广资格检查（仍强制校验平台实时类目一致性）
- `--apply` 确认提交增删（默认仅预检）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）

## marketing advert-deposit

为推广活动充值预算（优先积分，不足补扣现金时告警；默认预检，加 --apply 提交）

实现入口 `sellerops.features.marketing.advert_cli:run_deposit`

- 最多选一项 --bonus-only / --no-bonus
- `--shop` 目标店铺 ID 或短名
- `--adverts` 目标活动 ID，逗号分隔
- `--amount` 单个活动充值金额（整数元）
- `--bonus-only` 严格仅使用推广积分，积分不足时拦截而不补扣现金/结算
- `--no-bonus` 不使用积分，直接从现金/结算扣款
- `--cash-source` 补扣资金顺序（web 默认 auto=统一账户优先，openapi 默认先结算后推广账户）（auto / unified / net / balance）
- `--deposit-channel` 充值通道（默认 web=WB推广后台门户支持100元与统一账户；openapi=WB官方接口）（web / openapi）
- `--allow-cash` 确认允许动用统一账户/结算/推广账户现金（仅与 --apply 配合使用）
- `--apply` 确认提交充值（默认仅预检）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）

## marketing advert-create

按单类目创建推广活动（默认预检，加 --apply 提交）

实现入口 `sellerops.features.marketing.advert_cli:run_create`

- 最多选一项 --bonus-only / --no-bonus
- `--shop` 目标店铺 ID 或短名
- `--name` 新活动名称（≤100 字符）
- `--nms` 初始商品 nmId，逗号分隔
- `--vc` 初始商品完整 VC，逗号分隔
- `--cn` 初始商品中文名，逗号分隔
- `--subject-id` 限定 WB 类目 ID（可省略：单类目自动按 WB 实时类目推断并校验；跨类目时预检会列出各 subjectId 分组）
- `--payment-type` 计费模式（默认 cpc）（cpc / cpm）
- `--bid-type` 出价方式（默认 manual；CPM 可选 unified）（manual / unified）
- `--placements` manual 展示区域，逗号分隔（默认 search,recommendations）
- `--deposit` 创建后可选初始预算充值额（整数元）
- `--bonus-only` 初始充值仅使用推广积分
- `--no-bonus` 初始充值不使用推广积分
- `--cash-source` 初始充值补扣资金顺序（web 默认 auto=统一账户优先，openapi 默认先结算后推广账户）（auto / unified / net / balance）
- `--deposit-channel` 初始充值通道（默认 web=WB推广后台门户支持100元与统一账户；openapi=WB官方接口）（web / openapi）
- `--allow-cash` 确认允许初始预算动用统一账户/结算/推广账户现金
- `--start` 初始充值成功后立即启动活动
- `--no-eligible-check` 跳过可推广资格检查（仍强制校验平台实时类目一致性）
- `--apply` 确认提交创建（默认仅预检）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）

## marketing advert-control

启停/删除/重命名推广活动（默认预检，加 --apply 提交）

实现入口 `sellerops.features.marketing.advert_cli:run_control`

- `--shop` 目标店铺 ID 或短名
- `--adverts` 目标活动 ID，逗号分隔
- `--op` 操作类型（start / pause / stop / delete / rename）
- `--new-name` op=rename 时的新活动名称
- `--apply` 确认提交（默认仅预检）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）

## order list

订单查询（自动同步 + 查询指定日期区间）

实现入口 `sellerops.features.orders.orders:run`

- `--begin` 开始日期 YYYY-MM-DD
- `--end` 结束日期 YYYY-MM-DD
- `--days` 查询最近 N 天（--begin/--end 未指定时，默认 1 天）
- `--no-sync` 跳过订单同步，直接查缓存
- `--shops` 限定店铺 id 逗号分隔（默认全部）
- `--page-size` 分页每页条数

## order match

按价格表发货方式分流待处理订单，匹配/更换马帮库存SKU

实现入口 `sellerops.features.orders.matching:run`

- `--shops` 限定店铺 ID 逗号分隔（默认全部已配马帮店铺）
- `--mabang-account` 限定马帮账号键逗号分隔（默认全部马帮账号）
- `--days` 新增待处理订单日期范围：0=不限日期（默认）；正数=最近 N 天
- `--page-size` 订单列表每页条数
- `--apply` 真正更换错误匹配（默认 dry-run 只出报表）

## order forecast

马帮预报批次：已匹配商品订单生成预报批次并上传（dry-run 默认；--check 查批次状态）

实现入口 `sellerops.features.orders.forecast:run_forecast`

- 最多选一项 --check / --resume-forecast
- `--shops` 限定店铺 ID 逗号分隔（默认全部已配马帮店铺）
- `--mabang-account` 限定马帮账号键逗号分隔（默认全部马帮账号）
- `--days` 新增待处理订单日期范围：0=不限日期（默认）；正数=最近 N 天
- `--page-size` 订单列表每页条数
- `--apply` 提交预报、等待批次全部成功后设置交运，或执行指定回执的续办
- `--check` 只查询预报批次（默认四 tab 概览：待预报/预报成功/预报失败/历史预报）
- `--resume-forecast` 按回执查询实时状态并预览续办，加 --apply 复核后执行
- `--status` --check 只看单个 tab：1=待预报 / 3=预报成功 / 99=预报失败 / 5=历史预报（默认四 tab 概览）（1 / 3 / 99 / 5）
- `--pages` --check --status 时最多打印页数（默认 1；0=翻到底）
- `--upload-timeout` 轮询等待新批次上传结束的最长秒数（默认读配置 mabang.upload_timeout_seconds，缺省 900）
- `--poll-interval` 批次状态轮询间隔秒数（默认读配置 mabang.upload_poll_interval，缺省 20）

## order register

马帮订单登记到飞书多维表格（按订单编号去重，dry-run 默认）

实现入口 `sellerops.features.orders.feishu_register:run`

- `--shops` 限定店铺 ID 逗号分隔（默认全部已配马帮店铺）
- `--mabang-account` 限定马帮账号键逗号分隔（默认全部马帮账号）
- `--url` 飞书多维表格地址（可选，默认读配置 feishu.base_url）
- `--table` 表格名（默认 订单登记）
- `--scope` latest=最近500条全状态去重只登新增（默认）；pending=待处理订单；all=全部状态订单（补录历史，配合 --date 或 --begin/--end）（latest / pending / all）
- `--date` 单天日期 YYYY-MM-DD（--scope all 用）
- `--begin` 开始日期 YYYY-MM-DD（--scope all 用）
- `--end` 结束日期 YYYY-MM-DD（--scope all 用）
- `--days` 待处理订单日期范围：0=不限日期（默认）；正数=最近 N 天；用于 pending 或 latest 合并待处理单
- `--page-size` 订单列表每页条数
- `--apply` 真正写入（默认 dry-run 只列出将登记订单）
- `--no-pending` 不合并「待处理订单」数据源（默认 scope=latest 会合并 orderalllist + 待处理订单，让只匹配但未进预报/上传/交运流程的订单也能登记）

## order deduplicate

存量修复：「订单登记」表内重复订单编号清理（按订单编号分组，每组保留表内最早一条、其余删除；dry-run 默认）

实现入口 `sellerops.features.orders.feishu_register_dedup:run`

- `--url` 飞书多维表格地址（可选，默认读配置 feishu.base_url）
- `--table` 表格名（默认 订单登记）
- `--apply` 真正删除重复记录（默认 dry-run 只出报告）
- `--limit` 本次最多删除 N 行（0=不限）

## order stock-register

拉取马帮全部库存 SKU → 全量重建飞书「马帮库存登记表」（含附件列「图」）

实现入口 `sellerops.features.orders.mabang_stock:run`

- `--shops` 限定店铺 ID 逗号分隔（仅 dry-run 预览定位账号，禁止局部清空共享表）
- `--mabang-account` 限定马帮账号键逗号分隔（默认全部；局部筛选仅允许预览）
- `--url` 飞书多维表格地址（可选，默认读配置 feishu.base_url）
- `--table` 目标表名（默认 马帮库存登记表）
- `--apply` 真正全量重建（默认 dry-run 预览）

## order stock-days

「马帮库存登记表」日期列管理：默认只建今天列+更新全部已有日期列；--begin/--date 任一显式给出即进入区间模式（删早于该日的旧列+补建区间缺列，--end 需同用）

实现入口 `sellerops.features.orders.mabang_stock_daily:run_daily`

- `--url` 飞书多维表格地址（可选，默认读配置 feishu.base_url）
- `--table` 库存表名（默认 马帮库存登记表）
- `--orders-table` 订单明细表名（默认 订单登记）
- `--date` 单天日期 YYYY-MM-DD（默认今天；显式给出即进入区间模式，会删除该日之前的旧日期列）
- `--begin` 区间开始 YYYY-MM-DD（显式给出即删除该日之前的旧日期列，并补建至 --end 的缺列）
- `--end` 区间结束 YYYY-MM-DD（必须与 --begin/--date 同用，单独使用直接报错）
- `--apply` 真正建列并填充（默认 dry-run 预览）

## order group-ship

WB 中国区 FBS 发货群供货：按店铺和中文名建供货、转配送并导出 PDF

实现入口 `sellerops.features.orders.fbs_group_ship:run`

- `--shops` 限定店铺 ID，逗号分隔（默认 BCS 全部店铺）
- `--name` 精确限定一个商品中文名（默认全部标记商品）
- `--resume` 查看已受理配送的待导出供货；加 --apply 补取 PDF
- `--apply` 执行供货和导出（默认预览）；与 --resume 同用时仅补取 PDF

## order mabang-void-wb

预览并作废 WB 已供货订单在马帮的待处理副本

实现入口 `sellerops.features.orders.mabang_void_wb:run`

- `--shops` 限定 WB 店铺 ID，逗号分隔（默认全部）
- `--mabang-account` 限定马帮账号键逗号分隔（默认按店铺自动路由）
- `--supply-id` 限定供货号（省略时扫描范围内已受理配送的供货）
- `--apply` 提交通过校验的订单（默认只预览）

## order process

处理新增订单。按发货方式分流，马帮发货进入匹配、预报上传和交运。有飞书地址和 lark-cli 时登记。

实现入口 `sellerops.features.orders.mabang_process:run`

- `--shops` 限定店铺 ID 逗号分隔（默认全部已配马帮店铺）
- `--mabang-account` 限定马帮账号键逗号分隔（默认全部马帮账号）
- `--days` 配置店铺的全部新增待处理订单，0=不限日期（默认）；正数=最近 N 天
- `--page-size` 订单列表分页大小（默认 100）
- `--upload-timeout` 轮询等待新批次上传结束的最长秒数（默认读配置 mabang.upload_timeout_seconds，缺省 900）
- `--poll-interval` 批次状态轮询间隔秒数（默认读配置 mabang.upload_poll_interval，缺省 20）
- `--url` 飞书表格地址（默认读配置 feishu.base_url；缺地址或 lark-cli 时跳过登记）
- `--table` 飞书订单登记表名（默认 订单登记）
- `--no-pending` 飞书登记时不合并「待处理订单」数据源（默认合并，覆盖只匹配未进预报/上传/交运的订单）
- `--apply` 真正执行（默认 dry-run 预览）
- `--resume-forecast` 按回执预览续办并跳过 SKU 更换，加 --apply 完成预报、交运和登记

## report mapping

从本地库导出价格映射总表或单店表

实现入口 `sellerops.features.catalog.mapping_sync:run_export`

- `--shop-id` 导出指定店铺；省略时导出总表
- `--out` 输出路径（默认 exports/ 下的 .xlsx）

## report products

只读：基于 WB Open API 筛选低评分、高退货率及近7/14天有效出单候选 → Excel

实现入口 `sellerops.features.reports.product_report:run`

- `--details` 追加 VC指标汇总、差评明细、订单明细三张表
- `--shops` 本机目标店铺ID，逗号分隔（默认本机BCS账号全部店铺；临时账号全部补充统计）
- `--extra-bcs-stdin` 从标准输入读取临时BCS账号的一个或多个fetch抓包，仅补充统计，凭证不落盘
- `--extra-mapping` 临时账号映射表，如 report mapping 导出的价格映射表；可重复传入，仅在本轮报告内存生效
- `--order-days` 退货统计下单窗口，UTC+8 含今天（1–31天，默认30；采集至少覆盖近14天）
- `--feedback-days` 评价日期窗口，含今天（默认0：接口可访问的全部历史）
- `--wb-region` WB官方主机区域（默认ru；不自动跨域重试）（ru / cn）
- `--out` 输出.xlsx路径（默认exports/商品运营报告_时间.xlsx）

## report vc-sales

只读：WB「订单动态」跨店按商品中文名和完整 VC 统计下单件数（默认近 7 天，UTC+8），导出 Excel

实现入口 `sellerops.features.reports.order_stats:run_vc_sales`

- 最多选一项 --date-field
- `--days` 近 N 天（含今天，默认 7；仅当未给 --begin/--end/--date 时生效）
- `--date` 单天 YYYY-MM-DD（等价 --begin=--end）
- `--begin` 区间开始 YYYY-MM-DD（单独给按单天处理）
- `--end` 区间结束 YYYY-MM-DD（必须与 --begin 或 --date 同用）
- `--timezone` 报告日期时区（默认 Asia/Shanghai，可选 Europe/Moscow、America/Los_Angeles、UTC）
- `--date-field` 按下单日期 created（默认）或状态更新日期 updated 筛选（created / updated）
- `--all-warehouses` 统计全部仓库（包括 WB 仓），默认只统计各店已确认的业务仓
- `--shops` 店铺过滤，逗号分隔，支持店铺ID或短名（如 1001 或 示例店铺；默认全部）
- `--top` 控制台每张表只显示前 N 名（0=全部；Excel 始终写全量）
- `--no-cn` 不解析商品中文名（仍按完整 VC 汇总）
- `--out` 输出 .xlsx 路径（默认 exports/VC销量统计_<时间戳>.xlsx）

## report delivery

只读：WB FBS「配送中」清单及其全部商品采集+统计（按清单 createdAt 时段、商品状态默认 shipment=待发货；控制台汇总 + CSV 明细）

实现入口 `sellerops.features.reports.fbs_delivery:run`

- `--shops` 店铺过滤，逗号分隔，支持店铺ID或短名（默认全部已填 cookie 店铺）
- `--days` 近 N 天（按清单 createdAt；0=不过滤，默认）
- `--date` 单天 YYYY-MM-DD（等价 --begin=--end）
- `--begin` 区间开始 YYYY-MM-DD（单独给按单天处理）
- `--end` 区间结束 YYYY-MM-DD（必须与 --begin 或 --date 同用）
- `--item-state` 商品级状态过滤，逗号分隔（默认 shipment=待发货；all=不过滤；可选 cancel/sold/readyForPickup/reshipment/sorted/expectedSorting=等待分拣）
- `--supply-state` 清单级状态过滤，逗号分隔（默认不过滤；可选 complete/onway/reshipment/sort）
- `--include-canceled` 把 cancel 并入 --item-state（默认排除已取消）
- `--limit` 每店最多处理 N 个清单（0=不限）
- `--max-pages` 清单/商品列表翻页安全上限（默认 50，防死循环）
- `--top` 控制台按中文名只显示前 N 名（0=全部；CSV 始终全量）
- `--no-cn` 不解析商品中文名（供应商代码仍解析）
- `--interval` 清单间/店铺间请求间隔秒（默认 0.3）

## report orders

只读：WB「订单动态」退货率与完单退货率，按商品、VC 和店铺导出 Excel

实现入口 `sellerops.features.reports.order_stats:run`

- 最多选一项 --date-field
- `--shops` 店铺过滤，逗号分隔，支持店铺ID或短名（默认全部已填 cookie 店铺）
- `--days` 近 N 天（含今天，默认 30；仅当未给 --begin/--end/--date 时生效）
- `--date` 单天 YYYY-MM-DD（等价 --begin=--end）
- `--begin` 区间开始 YYYY-MM-DD（单独给按单天处理）
- `--end` 区间结束 YYYY-MM-DD（必须与 --begin 或 --date 同用）
- `--timezone` 报告日期时区（默认 Asia/Shanghai，可选 Europe/Moscow、America/Los_Angeles、UTC）
- `--date-field` 按下单日期 created（默认）或状态更新日期 updated 筛选（created / updated）
- `--all-warehouses` 统计全部仓库（包括 WB 仓），默认只统计各店已确认的业务仓
- `--page-size` 每页条数（默认 50，抓包实测；服务端夹小会自动降级）
- `--max-pages` 每店翻页安全上限（默认 200，防死循环）
- `--limit` 每店最多拉取 N 行明细（0=不限）
- `--top` 控制台两张表（按中文名 / 按供应商代码）各只显示前 N 名（0=全部；xlsx 始终全量）
- `--no-cn` 不解析商品中文名（供应商代码仍解析）
- `--quiet` 不打印逐页翻页进度
- `--interval` 翻页/店铺间请求间隔秒（默认 0.3）
- `--out` 自定义 xlsx 路径（默认 exports/订单动态统计_<时间戳>.xlsx）
- `--no-detail` 不输出「订单明细」Sheet（行数大时提速、减小文件）
- `--detail-max-rows` 「订单明细」Sheet 最多写 N 行（0=不限）

## report ratings

只读：按 WB Open API 评价明细统计商品窗口评分与星级分布，导出报表

实现入口 `sellerops.features.reports.ratings:run`

- 最多选一项 --name / --name-contains
- `--shops` BCS 店铺 ID，逗号分隔（默认本机账号全部未归档店铺）
- `--wb-region` WB 官方评价主机区域（默认 ru）（ru / cn）
- `--rating` 匹配窗口平均分（容差 ±0.05）
- `--min-rating` 最低评分（>=）
- `--max-rating` 最高评分（<=，如 1 或 2 筛选低分商品）
- `--one-star` 筛选存在 1 星评论的商品（oneStar >= 1）
- `--two-star` 筛选存在 2 星评论的商品（twoStar >= 1）
- `--negative, --bad` 筛选存在差评的商品（即 1 星或 2 星差评数 >= 1）
- `--stars` 匹配含任一指定星级的商品（1–5，逗号分隔，例如好评用 4,5）
- `--min-one-star` 筛选 1 星评论数 >= N 的商品
- `--min-feedbacks` 最低评价总数（默认 1；0 从本店在架快照补入零评价商品）
- `--days` 近 N 天（UTC+8 含今天，默认 365；0 为接口可访问的全部历史）
- `--name` 完整中文商品名
- `--name-contains` 中文商品名包含指定文字
- `--prefix` 按 4 位前缀码筛选
- `--vc` 按 vendorCode 子串筛选（忽略大小写）
- `--limit` 每店聚合排序后送入筛选的商品上限（0=不限）
- `--out` 自定义导出文件路径（支持 .csv / .xlsx）

## report adverts

只读（Open API）：生成多店 WB 推广活动数据 Excel 报告（店铺汇总/按商品汇总/活动明细/商品明细）

实现入口 `sellerops.features.reports.advert_report:run`

- `--shops` 限定店铺 ID 或短名，逗号分隔（默认全部已配令牌的 BCS 店铺）
- `--adverts` 限定活动 ID，逗号分隔
- `--status` 活动状态 ID，逗号分隔（默认 9,11；支持 7=已结束、9=进行中、11=已暂停）
- `--days` 统计最近 N 天（含今天，1–31，默认 7；未给 --begin/--end 时生效）
- `--begin` 开始日期 YYYY-MM-DD（优先级高于 --days）
- `--end` 结束日期 YYYY-MM-DD
- `--no-cn` 不解析商品中文名
- `--out` 输出 .xlsx 路径（默认 exports/推广活动报告_<时间戳>.xlsx）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）
- `--parallel` 多店并发数（默认 4）

## report advert-plan

只读（Open API）：生成 WB 推广全周期决策报告（上推广/在投调价/下推广/覆盖与假设，含预检命令）

实现入口 `sellerops.features.reports.advert_plan:run`

- `--shops` 限定未归档店铺 ID 或短名，逗号分隔（默认全部已配令牌的 BCS 未归档店铺）
- `--order-days` 默认业务仓完单退货统计窗口，1–31 天（默认 30）
- `--feedback-days` 本店 nmId 评价窗口天数（默认 90，另统计近 30 天差评变化）
- `--wb-region` WB 推广官方主机区域（默认 cn）（cn / ru）
- `--ops-region` WB 订单与评价官方主机区域（默认 ru）（ru / cn）
- `--bids-only` 跳过全店新上推广候选扫描，仅算在投推荐出价与退出评估
- `--no-snapshot` 不写入本地轻量历史快照（默认随成功采集落库）
- `--parallel` 多店并发数（默认 4）
- `--out` 输出 .xlsx 路径（默认 exports/推广调价与上下架建议_<时间戳>.xlsx）

## support questions

买家未处理提问查询与回复

实现入口 `sellerops.features.support.questions:run`

- `--shops` 限定店铺 id 逗号分隔
- `--reply` 回复内容（配合 --question-id 或 --reply-all）
- `--apply` 真正提交回复（默认预览）
- `--question-id` 回复指定提问 ID
- `--reply-all` 回复本店全部未处理提问（公开发言）
- `--no-detail` 跳过 WB 商品详情拉取（只显示本地中文名，速度快）

## support watch-questions

买家提问实时监听（front=前台AI打印提问/商品信息+手动回复，back=后台AI LLM 自动回复）

实现入口 `sellerops.features.support.questions_watch:run`

- `--interval` 轮询间隔秒（默认 90，或 credentials 的 ai.watch_interval）
- `--mode` front=展示提问/商品信息；back=LLM 生成草稿，提交仍需 --apply（front / back）
- `--apply` 提交后台生成的回复；单独使用时选择 back，不能与 front 同用
- `--shops` 限定店铺 id 逗号分隔
- `--once` 只跑一轮就退出（测试用）

## support watch-chats

AI 售后客服：买家聊天实时监听（front=前台AI展示/手动，back=后台AI自动回复；默认只展示）

实现入口 `sellerops.features.support.chat_watch:run`

- `--interval` 轮询间隔秒（默认取 credentials 的 ai.watch_interval，90）
- `--mode` front=展示买家消息/商品信息；back=LLM 生成草稿，发送仍需 --apply（front / back）
- `--apply` 发送后台生成的回复；单独使用时选择 back，不能与 front 同用
- `--shops` 限定店铺 id 逗号分隔
- `--once` 只跑一轮就退出（测试用）
- `--limit` 每店最多取 N 个会话（默认 20）
- `--history-limit` 会话历史拉取条数（默认 50）
- `--since-hours` 只处理最近 N 小时内的买家消息（默认 72；0=不限，会补回历史旧账）
- `--max-turns` 拼进提示词的最近对话轮数（默认 3）

## support chats

查询 WB 买家聊天会话与消息历史（只读，用于验证/排障）

实现入口 `sellerops.features.support.chat_inspect:run`

- `--shops` 限定店铺 id 逗号分隔
- `--limit` 每店最多取 N 个会话（默认 20）
- `--chat-id` 只看指定会话 chatID
- `--history` 展示最近 N 条消息历史（默认仅在指定 --chat-id 时展示 10 条）
- `--since-hours` 只列出最新消息在最近 N 小时内的会话（0=不限，默认）
- `--no-detail` 跳过 WB 商品详情拉取（只显示本地中文名，速度快）

## support appeals

查询 WB 平台投诉单（只读；未处理/剩余天数筛选，输出去重商品编号与供应商代码）

实现入口 `sellerops.features.support.complaints:run`

- `--shops` 限定店铺 id 逗号分隔（默认全部已填 cookie 店铺）
- `--days` 仅命中剩余天数恰好=N 的未处理投诉（decide_counter，0=不筛选，默认）
- `--days-max` 仅命中剩余天数≤N 的未处理投诉（0=不筛选，默认；与 --days 同给时 --days 优先）
- `--type` 投诉方向：in=发往本店（默认）/ out=本店发出（in / out）
- `--limit` 每店最多拉取 N 条投诉列表（0=不限，翻页到底）
- `--no-cn` 不解析商品中文名（供应商代码仍会解析；本地真源查不到的商品标注「本地真源未收录」）

## support ai-test

使用本地问答集调用 LLM 对照生成回复（会联网）

实现入口 `sellerops.features.support.ai_reply_test:run`

- `--qa` 测试数据集 json（默认 data/ai_test_qa.json）

## task run

每日任务（morning=促销报名+预检折扣 / adjust-discounts=只预检折扣）

实现入口 `sellerops.features.system.daily:run_daily_cmd`

- 必选其一 --shops / --all-shops
- `mode` （morning / adjust-discounts）
- `--apply` 运行每日流程（默认只列步骤）；折扣步骤只预检
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--all-shops` 本动作的全部目标店铺

## task schedule

创建/删除 Windows 计划任务（默认预览，--apply 执行）

实现入口 `sellerops.features.system.schedule:run`

- 最多选一项 --shops / --all-shops
- `--shops` 注册在这些店铺运行的任务
- `--all-shops` 注册覆盖全部配置店铺的任务
- `--remove` 删除全部任务
- `--apply` 真正注册或删除任务

## task clean

按保留天数清理日志、交付物和临时目录（默认预览）

实现入口 `sellerops.features.system.clean:run`

- `--days` 保留最近 N 天，至少 1 天（默认 20）
- `--apply` 删除过期文件和空子目录

## map candidates

查看待认领分组、唯一前缀和最低售价倍数参考

实现入口 `sellerops.features.catalog.vc_mapping:run_candidates`

- `--limit` 最多返回的候选组数

## map workbench

生成带图待认领工作台（exports/workbench/）

实现入口 `sellerops.features.catalog.workbench:run_workbench`


## map batch-set

按完整 VC 导入工作台审核结果或批量确认

实现入口 `sellerops.features.catalog.vc_mapping:run_batch_set`

- `--file` 审核结果 JSON 数组文件路径，省略时从标准输入读取
- `--apply` 保存审核结果（默认预检变更和剩余待认领数）
- `--full` 返回完整 VC 列表（默认最多 100 条）

## map check-mismatch

生成货不对板大图画廊（按中文名分组并标记异常）

实现入口 `sellerops.cli.catalog_handlers:run_mismatch_check`

- `--cn` 只渲染指定中文名（精确匹配，如『牙膏-紫色』）
- `--begin` 开始日期 YYYY-MM-DD（按商品创建时间筛选）
- `--end` 结束日期 YYYY-MM-DD（缺省=今天）
- `--days` 最近 N 天（含今天；与 --begin/--end 冲突时以具体日期为准）

## doctor

快速体检

实现入口 `sellerops.features.system.doctor:run`

- `--check-online` 显式进行只读鉴权
- `--check-updates` 跳过缓存，立即检查 GitHub 仓库更新

## sync

同步商品快照

实现入口 `sellerops.cli.catalog_handlers:run_fetch`

- 最多选一项 --all / --shop-id / --shops
- 最多选一项 --needs-refresh / --no-sync
- `--all` 选择全部在营店铺（默认）
- `--shop-id` 单个店铺 ID
- `--shops` 目标店铺 ID，多个用逗号分隔
- `--source` 快照来源（默认bcs快照；wb-openapi需显式选择官方读取，不自动回退）（bcs / wb-openapi）
- `--parallel` WB Open API 并发店铺数（正整数，默认 4，1 为串行）
- `--bcs-parallel` BCS 批量后台同步并发数（默认 2，直接单店同步和缓存读取不受影响）（1 / 2 / 3 / 4）
- `--needs-refresh` 只补刷本地在营且快照超期、未确认、确认时间未知或尚无快照的店铺
- `--no-sync` BCS 来源直接读取缓存。Open API 来源无需同步

## login

安装专用浏览器或连接 BCS、马帮、WB

实现入口 `sellerops.features.system.login:run`

- 最多选一项 --resume / --keep-open
- `platform` （setup / bcs / mabang / wb）
- `--account` 平台账号键（单账号时可省略，多账号时必填）
- `--resume` 仅检查专用浏览器中已保存的登录态
- `--keep-open` 等待网页登录成功后，在同一个窗口完成连接
- `--bind` 仅 WB，确认一组新店对应关系，可重复指定

## migrate-legacy

离线迁移旧商品资料、快照和提交记录

实现入口 `sellerops.persistence.migrate_legacy:run`
