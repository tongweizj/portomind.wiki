没错，PositionTracker（持仓分析）模块的核心职责就是基于交易流水，做“持仓快照计算与分析”。它不再做写入操作，而是专注于读与算，包括：  

1. **持仓聚合**  
   - 从 TransactionFlow 拉取所有交易记录，按 `portfolioId + symbol` 聚合出当前持仓数量。  
   - 计算加权平均成本（Weighted Average Cost）  

2. **市值与占比**  
   - 调用 MarketDataService 拿到最新 `price`，计算每个持仓的市值 = `quantity × price`  
   - 计算组合总市值与各资产市值占比  

3. **盈亏分析**  
   - 计算实时浮动盈亏 = `(price − avgCost) × quantity`  
   - 计算盈亏比例 = `(price/avgCost − 1) × 100%`  

4. **历史持仓曲线**  
   - 按天/周/月汇总持仓数量与市值，支持前端绘制成本曲线、净值曲线  

5. **只读查询接口**  
   - `GET /api/portfolios/:pid/positions`：返回当前持仓列表（symbol、quantity、avgCost、price、marketValue、pnl、pnlPct）  
   - 支持分页、按 symbol 过滤  

---

### 前端视图对应

- **持仓概览页面（PositionOverview）**  
  - 表格展示：`symbol`、`quantity`、`avgCost`、`price`、`marketValue`、`pnl`、`pnl%`  
  - 可按 `pnl%` 或 `marketValue` 排序  

- **持仓趋势页面（PositionHistory）**  
  - 折线图：展示选定资产或组合的市值/成本随时间变化  

这样，PositionTracker 就是专门的“持仓分析”模块，负责把交易明细转化成用户关心的当前持仓与盈亏指标。

# PositionTracker（持仓分析）模块产品需求文档

## 1. 文档概述

- **目的**：明确 PositionTracker 模块（持仓分析）的前后端产品需求，确保开发团队理解并高效实现该功能。  
- **范围**：涵盖持仓数据聚合、成本计算、市值与占比、盈亏分析、历史曲线、以及前端展示与后端接口规范。  
- **目标读者**：产品经理、前后端开发、测试。  

## 2. 背景与目标

当前系统已有交易流水（TransactionFlow）记录所有买入/卖出等操作，缺少将交易明细转化为用户可视化持仓快照与分析的功能。PositionTracker 模块旨在：

- **聚合持仓**：实时或按周期计算当前持有资产数量与加权平均成本  
- **分析盈亏**：基于最新价格计算浮动盈亏和盈亏比例  
- **可视化趋势**：提供历史持仓及市值变化曲线  
- **只读查询**：前端通过接口获取以上数据，不直接支持写操作  

## 3. 核心功能概览

| 功能       | 描述                                                     | 类型   |
| ---------- | -------------------------------------------------------- | ------ |
| 持仓聚合   | 从交易流水聚合出每个组合、每个标的的持仓数量与加权平均成本 | 后端   |
| 市值与占比 | 调用 MarketDataService 获取价格，计算市值及在组合中的占比  | 后端   |
| 盈亏分析   | 计算实时浮动盈亏（金额、比例）                            | 后端   |
| 历史趋势   | 按天/周/月汇总持仓数量与市值，支持前端绘制成本与净值曲线   | 后端   |
| 查询接口   | 提供只读 API：`GET /api/portfolios/:pid/positions`        | 后端   |
| 持仓概览页 | 表格展示当前持仓数据，支持分页、排序、过滤                | 前端   |
| 持仓趋势页 | 折线图展示选定标的或组合的市值/成本历史                  | 前端   |

## 4. 前端需求

### 4.1 持仓概览页面（PositionOverview）

- **地址**：`/portfolios/:pid/positions`  
- **布局**：  
  - **顶部**：组合名称、总市值、更新提示（如“数据于 2025-04-28 20:00:00 更新”）  
  - **主体**：可分页的表格，列包括：  
    1. `Symbol`（资产标识）  
    2. `Quantity`（持仓数量）  
    3. `AvgCost`（加权平均成本）  
    4. `Price`（最新价格）  
    5. `MarketValue`（市值）  
    6. `PnL`（浮动盈亏）  
    7. `PnL%`（盈亏比例）  
- **交互**：  
  - 表格列可按 `PnL%`、`MarketValue` 排序  
  - 支持按 `Symbol` 模糊搜索与过滤  
  - 显示数据加载状态与错误提示  

### 4.2 持仓趋势页面（PositionHistory）

- **地址**：`/portfolios/:pid/positions/history`  
- **布局**：  
  - **资产选择下拉**：可选择单个标的或“所有持仓”视图  
  - **时间粒度开关**：日/周/月  
  - **折线图组件**：  
    - 折线 A：持仓数量或市值（可切换）  
    - 折线 B：成本基准线（成本不随时间变化）  
- **交互**：  
  - 切换标的、时间粒度时重新拉取数据  
  - 悬浮提示：显示具体日期、值  
  - 显示数据加载与错误处理  

## 5. 后端需求

### 5.1 服务层设计

- **PositionAggregator 服务**：
  ```js
  async function aggregatePositions(portfolioId) {
    // 1. 查询该组合所有 Transaction
    // 2. 按 symbol 聚合计算 quantity 与 avgCost
    // 3. 调用 MarketDataService.getLatestPrice 批量获取价格
    // 4. 计算 marketValue = quantity × price
    // 5. 返回 [{ symbol, quantity, avgCost, price, marketValue }]
  }
</code></pre>
<ul>
<li>
<p><strong>PnLCalculator 服务</strong>：</p>
<pre><code class="language-js">function calculatePnL(positions) {
  return positions.map(pos =&gt; ({
    ...pos,
    pnl: (pos.price - pos.avgCost) * pos.quantity,
    pnlPct: (pos.price / pos.avgCost - 1) * 100
  }));
}
</code></pre>
</li>
<li>
<p><strong>HistoryService 服务</strong>：</p>
<pre><code class="language-js">async function getPositionHistory(portfolioId, symbol, interval) {
  // 1. 按 interval 聚合 Transaction 与 Price
  // 2. 返回 [{ date, quantity, marketValue, costBaseline }]
}
</code></pre>
</li>
</ul>
<h3>5.2 API 设计</h3>

功能 | 路径 | 方法 | 请求参数 | 响应
-- | -- | -- | -- | --
持仓概览查询 | /api/portfolios/:pid/positions | GET | page, pageSize, symbol? | { total, data: [{ symbol, quantity, avgCost, price, marketValue, pnl, pnlPct }] }
持仓趋势查询 | /api/portfolios/:pid/positions/history | GET | symbol, interval（day/week/month） | { data: [{ date, quantity, marketValue, costBaseline }] }


<h3>5.3 性能与优化</h3>
<ul>
<li>
<p><strong>缓存</strong>：对相同查询结果（5 分钟内）进行缓存</p>
</li>
<li>
<p><strong>分页</strong>：默认 <code inline="">pageSize = 20</code>，最大 <code inline="">pageSize = 100</code></p>
</li>
<li>
<p><strong>并发</strong>：批量获取价格时使用批量 API，避免 N+1 请求</p>
</li>
<li>
<p><strong>容错</strong>：价格获取失败时，<code inline="">price = null</code> 并记录 warning 日志</p>
</li>
</ul>
<h2>6. 验收标准</h2>
<ol>
<li>
<p><strong>数据准确性</strong>：与手动计算结果对比，<code inline="">quantity</code>、<code inline="">avgCost</code>、<code inline="">pnl</code> 等字段误差 &lt; 0.01</p>
</li>
<li>
<p><strong>性能指标</strong>：API 响应时间 &lt; 500ms（不含缓存），并发 20 QPS 无错误</p>
</li>
<li>
<p><strong>前端呈现</strong>：表格与图表正确渲染，交互流畅无卡顿</p>
</li>
<li>
<p><strong>测试覆盖</strong>：后端单元测试覆盖 ≥ 80%，前端关键组件单元测试 &amp; E2E 测试</p>
</li>
<li>
<p><strong>权限校验</strong>：仅组合所有者或管理员可访问相关接口与页面</p>
</li>
</ol>
<hr>
<pre><code>

