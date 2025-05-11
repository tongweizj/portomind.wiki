# 产品模块

基于当前项目功能拆分出的功能模块：

- [[A5_Dashboard]]
前端 Dashboard 页面展示



- [[A1_Portfolio]]
  - [[A1A_PortfolioManager]] 组合的增删改查、目标配比与阈值配置
  - [[A1B_PositionTracker]] 持仓情况分析

- 交易建议
  - RebalanceEngine
再平衡阈值检测与建议生成


## MarketObserver  

- PricePulse

dataFetcher, 实时/历史价格抓取与存储  
dataStore, 历史数据管理  

- analytics
均值、极值、盈亏预估、涨幅预警  
  
- AssetCatalog
资产品种管理（symbol、name、type）
分类标签与元数据（行业、地域、目标价、定投策略）
