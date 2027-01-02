门店管家 Modern V2.4.3

Windows单机进销存与POS收银软件。Modern提供经营总览、商品库存、采购销售、客户供应商、应收应付、资金结算、报表与保修档案。

下载
Modern V2.4.3 Windows x64便携版：
https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.4.3/StoreManager-Modern-v2.4.3-win-x64.zip
ZIP的SHA-256校验文件：
https://github.com/wanglanaaa/Store-Manager-Releases/releases/download/v2.4.3/StoreManager-Modern-v2.4.3-win-x64.zip.sha256
本版发行说明：
https://github.com/wanglanaaa/Store-Manager-Releases/releases/tag/v2.4.3
历史发行：
https://github.com/wanglanaaa/Store-Manager-Releases/releases

ZIP 大小为 55,451,323 字节。

SHA-256  F4A16741965C06308CE9147193362B64859294AFD25D318BAB08A1E57D5273B2

V2.4.3 更新

金额与数量录入
修复输入小数时数字顺序异常、内容被提前格式化的问题。金额框可在编辑时清空并重新输入，留空离开时恢复上次确认的值。需要设为零时，请在允许的范围内输入 0。
金额框使用手动输入，上下键和滚轮不会改变金额。带加减按钮的数量框保留上下键及两侧按钮。

结算与页面稳定性
修复窄窗结算时输入框边缘可能出现残影、底边显示不完整的问题。
修复收银、商品、库存、销售与采购页面在关闭过程中重复释放资源时可能出现的异常。

使用提示
请先备份账套及未完成的销售草稿，将压缩包完整解压到新目录，运行 StoreManager.ModernUI.exe。无需另装 .NET。
请将账套与程序分开存放，开始录单前核对当前账套和路径。

使用与保护
更新前备份账套及配套未出库销售草稿，退出旧程序，再完整解压新程序。安装新版不会自动切换经营账套。
使用已确认的基准候选时，通过现有“从备份创建恢复账套”另建唯一永久经营文件；保留原件和候选，核对新路径、基准、库存成本及往来余额后，只在新账经营，不并行记账。
启用固定基准后使用协议3，不兼容旧程序不得写入，禁止删除基准或降低协议。新账已有真实业务时，不得直接用旧账覆盖回退。
主库备份不包含未出库销售草稿侧库；草稿需与同一时点主库配套另行保存，不覆盖或合并目标已有侧库。
Modern为唯一主动维护界面；Classic冻结，本版不提供Classic新包，历史资源保留，不混用程序文件或并行写同一账套。
采购单据更正等暂缓事项仍保留。历史批次弹层高度问题、未分配采购退货的特定UI选择缺口和历史账套异常不因本版发布自动消除。

本仓库仅提供程序包、校验文件和公开说明。源码及其历史、开发记录保持私有。内置检查更新使用公开发行源，更新仍需手动下载解压。
