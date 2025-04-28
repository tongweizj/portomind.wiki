Welcome to the portomind wiki!

## 项目模块

基于当前项目功能拆分出的功能模块：

模块名 (Module) | 职责概述 | 包含功能
-- | -- | --
UserAuth | 用户认证与权限管理 | 注册／登录／JWT 验证；鉴权中间件
PortfolioManager | 投资组合的创建、修改与配置 | CRUD 组合；目标配比设置；阈值配置接口
PositionTracker | 持仓（资产）管理 | CRUD 持仓记录；平均成本计算
TransactionFlow | 交易记录流水控制 | 新增／编辑／删除交易；分页／筛选查询
PricePulse | 市场行情与报价抓取 | 定时拉取最新价格；持久化到 Price 表；价格更新触发事件
RebalanceEngine | 再平衡计算与建议 | 阈值检测（绝对偏离、相对偏离、价值差异、时间间隔）；建议生成接口
AlertCenter | 再平衡与异常警示 | 警示生成（Alert 表）；通知调度（站内／邮件／推送）
LogCollector | 全局日志采集与管理 | HTTP 请求日志；业务操作日志；Error/Exception 捕获；切割归档
ReportGenerator | 数据导出与报表 | 导出 CSV/PDF 报告；组合配比趋势图数据接口
DashboardView | 仪表盘数据汇总 | 统计指标计算接口；首页汇总数据

</div></div>