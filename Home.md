Welcome to the portomind wiki!

## 项目模块

基于当前项目功能拆分出的功能模块：

- 基础业务

模块名 (Module) | 职责概述 | 包含功能
-- | -- | --
DashboardView | 仪表盘数据汇总 | 统计指标计算接口；首页汇总数据
UserAuth | 用户认证与权限管理 | 注册／登录／JWT 验证；鉴权中间件
AlertCenter | 再平衡与异常警示 | 警示生成（Alert 表）；通知调度（站内／邮件／推送）
TransactionFlow | 交易记录流水控制 | 新增／编辑／删除交易；分页／筛选查询
PricePulse | 市场行情与报价抓取 | 定时拉取最新价格；持久化到 Price 表；价格更新触发事件
LogCollector | 全局日志采集与管理 | HTTP 请求日志；业务操作日志；Error/Exception 捕获；切割归档
ReportGenerator | 数据导出与报表 | 导出 CSV/PDF 报告；组合配比趋势图数据接口

- 核心业务

模块名 (Module) | 职责概述 | 包含功能
-- | -- | --
PortfolioService | 投资组合的创建、修改与配置 | 
FundAnalytics

