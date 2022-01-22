## 設定例

```yaml
postgres:
  dsn: postgres://misskey:passowrd@localhost:5432/misskey
  query_log: false
  slow_query:
    seconds: 3
  pgroonga: true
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

### /postgres/pgroonga

- `true`を設定すると、一部のSQLが[PGroonga](https://pgroonga.github.io/ja/)対応になる。[[MastodonControllerのみ]]
- 以下の手順で、事前にインデックスを作成する必要あり。

```sql
CREATE INDEX pgroonga_statuses_text_index ON statuses USING pgroonga (text);
CREATE INDEX pgroonga_media_attachments_description_index ON media_attachments USING pgroonga (description);
```
