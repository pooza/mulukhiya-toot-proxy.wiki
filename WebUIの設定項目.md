## 設定例
```yaml
webui:
  cache:
    ttl: 86400
  javascript:
    minimize: false
```

## 詳細

### /webui/javascript/minimize
- [[モロヘイヤHOME]]で使われるJSを最小化するか。実験的機能につき、デフォルトは`false`。

### /webui/cache/ttl
- キャッシュの期限を秒数指定で。デフォルトは`86400`。（1日）
