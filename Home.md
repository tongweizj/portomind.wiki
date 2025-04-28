Welcome to the portomind wiki!

## 项目模块

基于当前项目功能拆分出的功能模块：

#### Dashboard

前端 Dashboard 页面展示

- DashboardView 
仪表盘数据汇总
统计指标计算接口；首页汇总数据

- UserAuth
用户认证与权限管理
注册／登录／JWT 验证；鉴权中间件

- LogCollector
全局日志采集与管理 | HTTP 请求日志；业务操作日志；Error/Exception 捕获；切割归档

- ReportGenerator
CSV/PDF 导出
配比趋势与统计报表接口

- AlertCenter
再平衡与预警消息生成
通知调度（站内／邮件／推送）

- TransactionFlow
交易记录的新增/编辑/删除、分页与筛选


#### PortfolioService

- PortfolioManager：组合的增删改查、目标配比与阈值配置
- PositionTracker：持仓增删改查、成本与市值计算
- RebalanceEngine：再平衡阈值检测与建议生成


#### MarketObserver  

- dataFetcher      // 原 PricePulse：实时/历史价格抓取与存储  
- dataStore        // 原 PricePulse 的历史数据管理  
- analytics        // 原 FundAnalytics：均值、极值、盈亏预估、涨幅预警  
- queryService     // 对外提供价格与分析结果的查询接口  
- AssetCatalog
资产品种管理（symbol、name、type）
分类标签与元数据（行业、地域、目标价、定投策略）

