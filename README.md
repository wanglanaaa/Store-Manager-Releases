门店管家 Modern V2.3.9

Windows单机进销存与POS收银软件。Modern提供经营总览、商品库存、采购销售、客户供应商、应收应付、资金结算、报表与保修档案。

下载
Modern V2.3.9 Windows x64便携版：
https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.9/StoreManager-Modern-v2.3.9-win-x64.zip
ZIP的SHA-256校验文件：
https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.3.9/StoreManager-Modern-v2.3.9-win-x64.zip.sha256
本版发行说明：
https://github.com/wanglanaaa/Store-Manager-Releases/releases/tag/v2.3.9
历史发行：
https://github.com/wanglanaaa/Store-Manager-Releases/releases

ZIP大小：55,369,136字节。
ZIP SHA-256：A22E8699AA4C756180572D7DA512EF3125D0B74D32CFC8C7F64EE1431075739A
完整解压后运行StoreManager.ModernUI.exe，无需额外安装.NET Runtime。保留全部运行依赖，程序与经营账套分开存放。本版提供与已验证私有发行完全相同的Modern ZIP和独立SHA-256文件，不重新构建或改变程序包。

V2.3.9更新
修复旧账套成本切换边界识别，支持有合法历史来源证明的零库存商品继续经营。
加强条码按业务日期的来源、分配数量和未来来源校验。
现有账套维护入口提供可选的固定库存历史基准，先预检、备份并最终确认后建立。
保留原库存、精确成本、资金及历史业务，保护基准前库存操作和单据更正范围。
加强基准快照不可变保护、备份恢复及旧程序写入协议保护。建立基准不修复基准前历史异常。

使用与保护
更新前备份账套及配套未出库销售草稿，退出旧程序，再完整解压新程序。安装新版不会自动切换经营账套。
使用已确认的基准候选时，通过现有“从备份创建恢复账套”另建唯一永久经营文件；保留原件和候选，核对新路径、基准、库存成本及往来余额后，只在新账经营，不并行记账。
启用固定基准后使用协议3，不兼容旧程序不得写入，禁止删除基准或降低协议。新账已有真实业务时，不得直接用旧账覆盖回退。
主库备份不包含未出库销售草稿侧库；草稿需与同一时点主库配套另行保存，不覆盖或合并目标已有侧库。
Modern为唯一主动维护界面；Classic冻结，本版不提供Classic新包，历史资源保留，不混用程序文件或并行写同一账套。
F05采购单据更正及原暂缓事项继续保留；历史批次弹层高度问题、未分配采购退货的特定UI选择缺口和历史账套异常不因本版发布自动消除。

本仓库仅提供程序包、校验文件和公开说明，源码及其历史、开发记录保持私有；程序包不包含账套、用户数据、源码或测试工具。本次不新增公开截图。
包内说明保留私有发行时的下载来源描述；本次公开同步以本页和发行说明为准。内置检查更新通过公开发行源查询，现可识别V2.3.9，更新仍需手动下载解压。
