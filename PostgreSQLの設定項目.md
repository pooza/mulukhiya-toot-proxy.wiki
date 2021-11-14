## 設定例

```yaml
postgres:
  dsn: postgres://misskey:passowrd@localhost:5432/misskey
  query_log: false
  slow_query:
    seconds: 3
```

## 詳細

### /postgres/dsn

- PostgreSQLへの接続情報をDSN（`postgres://user:password@localhost:5432/dbname` 形式）で指定。

### /postgres/query_log

- syslogにクエリーログを出力する場合は `true` に。デフォルトは `false` 。
- `false` の場合でも、以下の場合はクエリーログが出力される。
  - [[development環境|基本的な設定項目#environment]]
  - [[タスク]] `rake test`を実行中
  - スロークエリ（通常3秒）

### /postgres/slow_query/seconds

- スロークエリーと判定される秒数を指定。デフォルトは `3` 。
- 今のところはクエリーログに影響するのみ。
