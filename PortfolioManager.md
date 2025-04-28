<html><head></head><body><p><strong>PortfolioManager 模块产品分析与功能规划</strong></p>
<hr>
<h2>1. 模块概述</h2>
<p><strong>PortfolioManager</strong> 是用户对“投资组合”进行创建、配置与管理的核心入口，负责组合的生命周期管理及基础策略设置。</p>
<ul>
<li>
<p><strong>价值</strong>：</p>
<ul>
<li>
<p>让用户轻松定义与维护多个投资组合</p>
</li>
<li>
<p>一次性配置目标资产分配与阈值，后续可自动监控偏离</p>
</li>
<li>
<p>为再平衡、盈亏分析等下游模块提供坚实数据基础</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>2. 目标用户与使用场景</h2>

用户角色 | 需求场景
-- | --
新手投资者 | 想把资产分桶管理，快速初始化“股票/债券/现金”配置
稳健型家庭理财者 | 希望给每组资产设定目标比例与偏离阈值，保证不超出风险范围
高级用户/顾问 | 管理多套组合，批量导入/导出配置，复用历史优秀策略


### 3. 核心功能
3.1 投资组合 CRUD
列表视图：显示所有组合的名称、最近更新时间、总市值、偏离报警状态

新建：填写组合名称、描述、标签；可选择导入模板或从空白开始

编辑：修改名称／描述／标签

删除：软删除，保留历史记录 \

3.2 目标资产配置
支持按“资产类别”（股票/债券/现金）和“具体标的”（AAPL、VTI）两种视图

对每个子项输入目标比例（％），系统自动校验比例之和＝100％

模板库：提供几套常见资产配置（保守型、平衡型、激进型），一键应用

3.3 再平衡阈值设置
四种阈值输入框：绝对偏离（％）、相对偏离（％）、绝对价值（CAD）、时间间隔（天）

每种阈值旁展示示例说明，帮助用户理解触发场景

支持启用/禁用单个阈值

3.4 批量操作
支持CSV/JSON导入：批量创建组合、批量更新目标配置

支持导出当前组合定义与阈值设置

### 4. 用户流程
创建新组合

进入“组合列表” → 点击“新建组合” → 填写名称/描述 → 选择“空白”或“模板” → 保存

配置目标分配

在“组合详情” → 切换到“目标配置”标签 → 选择“类别”或“标的”视图 → 输入比例 → 保存

设置阈值

同一页面下方“阈值设置”区域 → 填写所需阈值 → 保存

查看配置

返回“组合列表” → 查看颜色标记（若当前偏离阈值未触发则正常，触发则高亮红点）

<h2 data-start="3193" data-end="3205" class="">6. 接受准则</h2>
<ol data-start="3207" data-end="3358">
<li data-start="3207" data-end="3248" class="">
<p data-start="3210" data-end="3248" class=""><strong data-start="3210" data-end="3218">功能完整</strong>：组合增删改查、目标配置、阈值设置及模板应用均能正常使用</p>
</li>
<li data-start="3249" data-end="3286" class="">
<p data-start="3252" data-end="3286" class=""><strong data-start="3252" data-end="3260">数据准确</strong>：输入校验通过（比例之和＝100、数值范围合理）</p>
</li>
<li data-start="3287" data-end="3317" class="">
<p data-start="3290" data-end="3317" class=""><strong data-start="3290" data-end="3298">界面友好</strong>：适配主流浏览器，移动端可简洁访问</p>
</li>
<li data-start="3318" data-end="3358" class="">
<p data-start="3321" data-end="3358" class=""><strong data-start="3321" data-end="3329">接口规范</strong>：满足前端调用需求，API 文档更新至 Swagger</p>
</li>
</ol>
<hr data-start="3360" data-end="3363" class="">
<h2 data-start="3365" data-end="3380" class="">7. 路线图与优先级</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
阶段 | 任务 | 优先级
-- | -- | --
MVP | 组合 CRUD + 目标分配配置 | ★★★★★
v1.0 | 阈值设置 + 模板库 + 导出/导入 | ★★★★
v1.1 | 组合标签管理 + 批量操作优化 | ★★★
v2.0 | 模板市场 + 策略分享 + 权限细分 | ★★

</div></div>

<hr>
<h2>8. 成功指标</h2>
<ul>
<li>
<p><strong>配置完成率</strong>：80% 注册用户在 1 周内完成至少一个组合的目标分配配置</p>
</li>
<li>
<p><strong>重复使用率</strong>：50% 用户使用模板或导入功能加速配置</p>
</li>
<li>
<p><strong>使用流畅度</strong>：从“新建组合”到“保存并查看详情”全流程 ≤ 5 步骤</p>
</li>
</ul>
<hr>
<p>以上即 <strong>PortfolioManager</strong> 模块的详细产品分析与功能规划，涵盖用户价值、核心功能、流程、数据/API 定义、验收准则与路线图。如有补充或调整需求，欢迎讨论！</p></body></html>