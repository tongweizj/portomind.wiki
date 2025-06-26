# 全资产价格功能说明

## 📘 接口文档：资产价格查询 API

该模块用于查询资产在某一日期的价格信息，支持获取今天或任意指定日期的全部资产价格。

### ✅ 接口说明

- **URL**: `/api/prices`
- **Method**: `GET`
- **说明**: 获取指定日期（或默认当天）的全部资产价格数据。


### 📥 请求参数

| 参数名 | 类型   | 是否必填 | 示例值       | 说明                                       |
|--------|--------|----------|------------|--------------------------------------------|
| date   | string | 否       | `2025-06-24` | 可选，格式为 `YYYY-MM-DD`。若不传，则返回今日价格数据。|



### 📤 响应参数

```json
{
  "success": true,
  "date": "2025-06-24",
  "data": [
    {
      "symbol": "110020",
      "price": 1.5320,
      "currency": "CNY",
      "market": "CN-FUND",
      "timestamp": "2025-06-24T19:00:00.000Z"
    },
    {
      "symbol": "016630",
      "price": 0.8715,
      "currency": "CNY",
      "market": "CN-FUND",
      "timestamp": "2025-06-24T19:00:00.000Z"
    }
  ]
}
```
### 🧾 字段说明

字段名 | 类型 | 说明
-- | -- | --
success | boolean | 请求是否成功
date | string | 实际返回的数据日期（YYYY-MM-DD）
data | array | 符合日期条件的资产价格数据列表
┗ symbol | string | 资产代码
┗ price | number | 该资产在该日的价格
┗ currency | string | 价格货币单位，例如：CNY、CAD 等
┗ market | string | 市场代码，例如：CN-FUND、US 等
┗ timestamp | string | 该价格记录的时间戳（ISO 格式）



### ❌ 错误响应示例
#### 错误日期格式
```
{
  "success": false,
  "message": "Invalid date format. Use YYYY-MM-DD."
}
```

### ✅ 示例调用
#### 1. 获取今天的价格
```
GET /api/prices
```

#### 2. 获取指定日期（2025-06-24）的价格

```
GET /api/prices?date=2025-06-24
```

### 📌 补充说明

- 该接口返回所有活跃资产在指定日期的价格数据
- 后续可以扩展支持更多筛选条件（如 <code>symbol</code>、<code>market</code>、<code>currency</code> 等）。


### ✅ 测试用例建议

    /api/prices → 获取今天的数据

    /api/prices?date=2025-06-26 → 获取指定日数据

    /api/prices?date=2025/06/26 → 应返回格式错误

    /api/prices?date=2100-01-01 → 应返回空数组（无数据）
