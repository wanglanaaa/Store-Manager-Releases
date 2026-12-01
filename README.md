# 门店管家 v2.3.4

面向门店日常经营的 Windows 单机进销存软件，使用 SQLite 本地账套。Modern 是推荐主界面，提供经营总览、POS 收银、商品与库存、采购销售、客户供应商、资金结算、统计报表及保修档案。Classic 是兼容备用程序。

本仓库提供程序包、校验文件和发布说明。请在发布页选择 Windows x64 程序 ZIP。

## 下载与启动

[下载 v2.3.4 正式版](https://github.com/wanglanaaa/Store-Manager-Releases/releases/tag/v2.3.4) · [历史版本](https://github.com/wanglanaaa/Store-Manager-Releases/releases)

| 程序 | 下载 | 启动文件 |
| --- | --- | --- |
| Modern 主程序（推荐） | [ZIP](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.4/StoreManager-Modern-v2.3.4-win-x64.zip) · [SHA-256](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.4/StoreManager-Modern-v2.3.4-win-x64.zip.sha256) | `StoreManager.ModernUI.exe` |
| Classic 兼容备用 | [ZIP](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.4/StoreManager-Classic-Backup-v2.3.4-win-x64.zip) · [SHA-256](https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.4/StoreManager-Classic-Backup-v2.3.4-win-x64.zip.sha256) | `StoreManager.WinForms.exe` |

两包分别完整解压到固定、可写的目录。无需另装 Python 或 .NET。包内提供使用说明和 `SHA256SUMS.txt`，发布附件中另有 ZIP 的 `.sha256` 校验文件。通过“检查更新”可查看已发布新版并打开下载页。

## 本次改进

- 商品管理支持零库存筛选，POS 分类随商品变更同步，重置筛选时保留购物车，结算支持逐商品设置保修截止日。
- 采购和销售列表显示备注，管理页右侧突出商品、关联业务和完整备注。销售管理和客户应收的利润列可按需显示。
- 采购、销售和资金结算导出包含全部符合筛选条件的单据。经营总览标明统计日期范围及无业务数据的状态。
- 改进旧账套副本兼容检查、工作账套路径重新绑定及手动备份恢复。

## 账套与备份

升级前先退出旧程序，保存主库和配套未出库销售草稿。主库备份不会包含 `<主库完整路径>.sale-drafts.sqlite3`，请退出程序后单独保留同一时点的草稿文件。工作账套与程序分开存放。打开新版后，在“账套与维护”检查当前账套完整路径和工作状态。

使用旧账套时，通过“从旧账套创建副本”保留原件，在独立新文件上按提示完成必要升级。恢复备份时选择新的工作文件路径。Modern 和 Classic 请分开运行，避免同时写入同一个账套。回退旧版本时使用升级前备份。
