# 产品文档

基于当前项目功能拆分出的功能模块：

## Dashboard

- [[A5_Dashboard]]
前端 Dashboard 页面展示


## 组合
[组合](https://github.com/tongweizj/portomind/wiki/A1_Portfolio)

  - [[A1A_PortfolioManager]] 组合的增删改查、目标配比与阈值配置
  - [[A1B_PortfolioTracker]] 组合跟踪器
    - [[A1B1_PositionTracker]] 持仓情况分析
  - [[A1C_PortfolioRebalancer]] 输入当前比例与目标比例，给出买卖建议
  - 风险分析, 夏普比率 / 最大回撤分析
  - 通知提醒
  - [[A1D_Rebalance reminder]]（定期或偏离阈值触发的再平衡通知）
  - Portfolio Visualizer（支持历史模拟和再平衡策略测试）
  - [[A6C_组合相关通知]]
## 交易

- [交易](https://github.com/tongweizj/portomind/wiki/A3_Transactions)
  - 交易建议
  - RebalanceEngine
再平衡阈值检测与建议生成


## 价格

- [A4A_全资产价格](https://github.com/tongweizj/portomind/wiki/A4A_Prices-of-all-aset)
- [A4A_单资产价格](https://github.com/tongweizj/portomind/wiki/A4B_Prices-of-one-aset)



## 资产模块

- [资产](https://github.com/tongweizj/portomind/wiki/A2_Asset)
  - [[A2A_资产属性]]
  - [[A2B_价格采集]]市场数据抓取 MarketData
  - [[A2C_资产分析]]

## NotifiCore
- 警和交易建议 AlertCenter
- [[A6B_chatbot]]
- [[A6C_组合相关通知]]
