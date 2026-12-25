# 命令使用总览

在项目根目录操作。先选[业务流程](/docs/README.md)，再按需查看[完整参数](/docs/CLI.md)。本文和各流程中的店铺编号、商品编码、文件名及回执号都是示例。

## 如何运行

有项目虚拟环境时，用下面的解释器。业务页为简洁写成 `python run.py`，使用时把 `python` 换成 `.\.venv\Scripts\python.exe`。没有虚拟环境时再使用已安装的 `sellerops` 或 `python run.py`。

```powershell
.\.venv\Scripts\python.exe run.py doctor
.\.venv\Scripts\python.exe run.py shop list
.\.venv\Scripts\python.exe run.py product stock --help
```

`--help` 只显示帮助。一般命令在标准输出返回单条 UTF-8 JSON，过程日志在标准错误输出。无需传 `--json`。默认读项目下的 `data/`，只有明确指定其他资料目录时才用 `--data-dir`。

## 先判断会改动什么

| 操作 | 影响范围 |
| --- | --- |
| 本机体检 | `doctor` 默认不验证平台会话，版本缓存（10 分钟）到期时检查远端 `main`；运营发行包经 `run.py` 检测到更新会自动快进拉取。要求检查会话才加 `--check-online` |
| 本地查询与导出 | `shop list`、`catalog product-summary`、`map workbench`、`report mapping` 读取本机资料，部分命令生成文件 |
| 更新本地资料 | `sync` 保存快照并可能自动归属。登录会保存会话。`catalog rename`、店铺归档和恢复直接改本机记录。`map batch-set` 需要预检后提交 |
| 平台查询与报表 | 可能访问网络、导出文件或记录本机历史。`order list` 默认先同步订单，可用 `--no-sync` 读取缓存。`report advert-plan` 可用 `--no-snapshot` 关闭本机历史记录 |
| 业务修改 | 改价、上架、履约、推广等默认预览。核对后，获得确认才给同一条命令加 `--apply` |
| 真实模型和定时任务 | 后台生成草稿、`support ai-test` 可能产生模型费用。计划任务注册、文件清理和实际发送要单独核对 |

## 从预览到提交

以调整原价为例，先运行预览。

```powershell
python run.py product price --shops 1001 --name "示例商品" --price 55
```

查看命中店铺、商品、原价和目标值，检查跳过清单。**仅在确认以上范围后**执行下方提交命令。范围变化需重新预览。

```powershell
python run.py product price --shops 1001 --name "示例商品" --price 55 --apply
```

## 读回执

看 `ok` 和 `summary` 了解整体结果，再查 `data` 的逐店状态、任务号和文件路径。非零退出也可能有部分已受理。超时、结果未知或仅看到旧快照时不得自动重发。按 [AI 日常操作指南](/docs/AI_GUIDE.md) 汇报，再根据 `next_action` 判断后续是否需要另行授权。

## 按任务选示例

- [商品与归属](/docs/workflows/01-商品与归属.md) · 查店、同步、认领和纠偏
- [价格与库存](/docs/workflows/02-价格与库存.md) · 调价、折扣、尺寸、下架与清理
- [上架与铺货](/docs/workflows/03-上架与铺货.md) · 建卡、导表、复制、同步图文与改码
- [订单与履约](/docs/workflows/04-订单与履约.md) · 马帮、WB 供货、飞书与中断续办
- [报表与统计口径](/docs/workflows/05-报表与统计口径.md) · 经营报告、出单、退货和评价
- [促销与付费推广](/docs/workflows/06-促销与付费推广.md) · 报名、投放分析、调价与预算
- [客服与系统任务](/docs/workflows/07-客服与系统任务.md) · 提问、聊天、定时运行和清理文件
