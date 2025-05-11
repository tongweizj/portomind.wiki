# 产品模块

基于当前项目功能拆分出的功能模块：

- [[A5_Dashboard]]
前端 Dashboard 页面展示

- [[A1_Portfolio]]
  - [[A1A_PortfolioManager]] 组合的增删改查、目标配比与阈值配置
  - [[A1B_PositionTracker]] 持仓情况分析

- [[A2_Asset]]
  - [[A2A_资产属性]]
  - [[A2B_价格采集]]
  - [[A2C_资产分析]]

- [交易](https://github.com/tongweizj/portomind/wiki/A3_Transactions)
  - 交易建议
  - RebalanceEngine
再平衡阈值检测与建议生成


## MarketObserver  

- PricePulse

dataFetcher, 实时/历史价格抓取与存储  
dataStore, 历史数据管理  


