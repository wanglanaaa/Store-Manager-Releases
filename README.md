# 门店管家 v2.3.3

面向门店日常经营的 Windows 单机进销存软件，使用 SQLite 本地账套。**Modern 为默认主界面**，支持经营总览、POS 收银、商品与库存、采购销售、客户供应商、资金结算、报表及保修档案；Classic 保留为同业务核心的兼容备用程序。

本仓库仅发布程序包、校验文件、更新说明及合成数据截图，不包含私有源码或经营数据。GitHub 自动生成的 “Source code” 压缩包仅包含本发行仓库的说明及截图，请下载下方程序 ZIP。

## 最新下载：V2.3.3 · 2026-11-30

[查看发布说明及全部附件](https://github.com/wanglanaaa/Store-Manager-Releases/releases/tag/v2.3.3)

| 程序 | 下载 | 启动文件 |
| --- | --- | --- |
| Modern 主程序（推荐） | [Windows x64 ZIP](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.3/StoreManager-Modern-v2.3.3-win-x64.zip) · [SHA-256](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.3/StoreManager-Modern-v2.3.3-win-x64.zip.sha256) | `StoreManager.ModernUI.exe` |
| Classic 兼容备用 | [Windows x64 ZIP](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.3/StoreManager-Classic-Backup-v2.3.3-win-x64.zip) · [SHA-256](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.3/StoreManager-Classic-Backup-v2.3.3-win-x64.zip.sha256) | `StoreManager.WinForms.exe` |

完整解压到固定、可写的目录后运行，无需另装 Python 或 .NET。两包分别解压，不混用文件，不同时写入同一账套。包内提供使用说明和 `SHA256SUMS.txt`。

正式版本为 **2.3.3**。已安装 2.3.2 的用户可通过“检查更新”发现新版、阅读说明并打开下载页；之后手动下载、完整解压到新的程序目录。旧程序退出后再启动新版，账套与程序分开存放，先保留主库和配套草稿备份。软件不自动下载或安装。

## 本次改进

- 增加历史及新增销售毛利分析，覆盖经营总览、销售列表与详情、商品参考毛利及默认隐藏的 POS 预计毛利。
- 利润报表支持历史日期查询、日/月/年趋势、商品/分类/客户排行、亏损明细和七个工作表的 Excel 导出。
- 成本缺失或不可靠时明确标记待确认，不按零成本计利润，不使用当前商品成本替代历史成本，不批量修改历史记录。
- 时间趋势默认折线，支持面积、多折线、纵向/横向/分组柱状及环形图；切换不重查数据库，金额和百分比独立显示。
- 修复 POS 窄窗口购物车与毛利显隐布局、销售报表单号列裁剪；待结货款改为仅金额文字点击。Classic 界面、打印模板及数据库结构保持不变。

## 界面预览

以下保留 v2.3.2 的已验收 Modern 界面截图，本版新增利润与图表以实际程序为准。截图于 2026-11-29 由实际 WinForms 控件绘制，使用全新合成账套；商品、客户、单据及金额均为虚构演示数据。真实显示环境为 1920×1080、125% DPI，其他真实 DPI 仍需对应环境人工验收。

**经营总览**

![Modern 经营总览](docs/images/overview.png)

<details>
<summary>查看更多：库存、POS 收银、客户应收</summary>

**商品与库存**

![Modern 库存管理](docs/images/inventory.png)

**POS 收银**

![Modern POS 收银](docs/images/checkout.png)

**客户应收与收退款**

![Modern 客户应收](docs/images/receivables.png)

</details>

## 账套与备份

首次使用可新建空白账套；使用旧账套时，优先通过“从旧账套创建副本”保留原件，再在新工作副本上完成兼容检查、备份及必要升级。进入后核对账套完整路径及工作状态。

主库备份不包含未出库销售草稿。先暂存草稿并退出程序，将 `<主库完整路径>.sale-drafts.sqlite3` 与同一时点主库配套保留；详细恢复步骤见包内使用说明。不要用旧版软件直接写入不兼容的新版账套，回退时使用升级前备份。

发行包仅含程序、运行依赖、说明和校验文件，不包含账套、草稿、凭据、测试数据、开发工具或调试符号。
