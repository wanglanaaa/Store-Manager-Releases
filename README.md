# 门店管家 v2.3.2

面向门店日常经营的 Windows 单机进销存软件，使用 SQLite 本地账套。**Modern 为默认主界面**，支持经营总览、POS 收银、商品与库存、采购销售、客户供应商、资金结算、报表及保修档案；Classic 保留为同业务核心的兼容备用程序。

本仓库仅发布程序包、校验文件、更新说明及合成数据截图，不包含私有源码或经营数据。GitHub 自动生成的 “Source code” 压缩包仅包含本发行仓库的说明及截图，请下载下方程序 ZIP。

## 最新下载：V2.3.2 · 2026-11-29 构建

[查看发布说明及全部附件](https://github.com/wanglanaaa/Store-Manager-Releases/releases/tag/v2.3.2)

| 程序 | 下载 | 启动文件 |
| --- | --- | --- |
| Modern 主程序（推荐） | [Windows x64 ZIP](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.2/StoreManager-Modern-v2.3.2-win-x64.zip) · [SHA-256](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.2/StoreManager-Modern-v2.3.2-win-x64.zip.sha256) | `StoreManager.ModernUI.exe` |
| Classic 兼容备用 | [Windows x64 ZIP](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.2/StoreManager-Classic-Backup-v2.3.2-win-x64.zip) · [SHA-256](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.2/StoreManager-Classic-Backup-v2.3.2-win-x64.zip.sha256) | `StoreManager.WinForms.exe` |

完整解压到固定、可写的目录后运行，无需另装 Python 或 .NET。两包分别解压，不混用文件，不同时写入同一账套。包内提供使用说明和 `SHA256SUMS.txt`。

正式版本为 **2.3.2**。已安装 2.3.1 的用户可通过“检查更新”发现新版、阅读说明并打开下载页；之后手动下载、完整解压到新的程序目录。旧程序退出后再启动新版，账套与程序分开存放，先保留主库和配套草稿备份。软件不自动下载或安装。

## 本次改进

- 统一 Modern 字体、色彩、表格及状态标签，提升字段名称、实际内容与主要金额的可读性。
- 修复右侧详情面板的内容高度、长文本换行与滚动，保留已有标题和底部操作区。
- 继续使用公共金额语义样式，保留本版已有的单据更正、采购销售和结算能力。
- 本次仅调整 Modern UI，Classic、业务计算与数据库结构沿用原有实现。

## 界面预览

以下为本版沿用的已验收 Modern 界面，截图于 2026-11-29 由实际 WinForms 控件绘制，使用全新合成账套；商品、客户、单据及金额均为虚构演示数据。真实显示环境为 1920×1080、125% DPI，其他真实 DPI 仍需对应环境人工验收。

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
