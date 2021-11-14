## 設定例

```yaml
mongodb:
  dsn: mongo://user:password@localhost:27017/misskey
  query_log: false
```

## 詳細

### /mongo/dsn

- MongoDBへの接続情報をDSN（`mongo://user:password@localhost:27017/dbname` 形式）で指定。

### /mongo/query_log

- syslogにクエリーログを出力する場合は `true` に。デフォルトは `false` 。
- `false` の場合でも、以下の場合はクエリーログが出力される。
  - [[development環境|基本的な設定項目#environment]]
  - [[タスク]] `rake test`を実行中
