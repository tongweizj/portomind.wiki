## API
### 创建异常
1. 如果 symbol 重复：
```
{
  "success": false,
  "error": "DuplicateKey",
  "message": "Asset already exists with the same unique key.",
  "keyValue": {
    "symbol": "AAPL"
  }
}
```
2. 如果字段验证失败：
```
{
  "success": false,
  "error": "ValidationError",
  "message": "Asset validation failed: name: Path `name` is required.",
  "details": {
    "name": {
      "message": "Path `name` is required.",
      "name": "ValidatorError",
      ...
    }
  }
}
```
