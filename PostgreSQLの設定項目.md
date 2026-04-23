## 設定例

```yaml
postgres:
  dsn: postgres://misskey:password@localhost:5432/misskey
  query_log: false
  slow_query:
    seconds: 3
  pgroonga: true
  pool:
    size: 10
    timeout: 5
```

## 詳細

### /postgres/dsn

- PostgreSQLへの接続情報をDSN（`postgres://user:password@localhost:5432/dbname` 形式）で指定。

### /postgres/pool/size

- Sequel コネクションプールの最大接続数（`max_connections`）。デフォルトは `10`（5.18.0 で 4 → 10 に変更）。範囲は 1〜64。
- Sidekiq ワーカーや puma スレッドがプールから同時に接続を取得するため、繁忙時に `Sequel::PoolTimeout` が発生する場合は増やす。
- 目安: Sidekiq の concurrency（デフォルト 5）や puma の threads 数以上の余裕を持たせる。大規模サーバーでは `16` 以上が妥当（5.17.0〜）。

### /postgres/pool/timeout

- Sequel コネクションプールの待機タイムアウト秒数。デフォルトは `5`。範囲は 1〜60。
- プールからコネクションが取得できないまま指定秒数が経過すると `Sequel::PoolTimeout` が発生する（5.17.0〜）。

## ヘルスチェック

`GET /mulukhiya/api/health` の PostgreSQL 判定は `SELECT 1` で接続可否を確認する。5.18.0 以降、結果を以下 3 段階に分類する。

| status | 判定 | 条件 |
| --- | --- | --- |
| `OK` | 正常 | `SELECT 1` 成功 |
| `WARN` | 警告 | `Sequel::PoolTimeout`（プール枯渇）— 接続自体は維持されている想定 |
| `NG` | 異常 | その他の例外（`PG::ConnectionBad` 等） |

- 管理者への状態変化通知 (`StartupNotificationWorker`) にはヒステリシスを設けており、`NG` が **2 回連続**で観測されたときのみ通知する。`WARN` はカウント対象外（プール一時枯渇による単発誤報を抑制するため）。
- `/postgres/pool/size` を増やすと `WARN` の頻度を減らせる。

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

- `true`を設定すると、一部のSQLが[PGroonga](https://pgroonga.github.io/ja/)対応になる。[[MastodonController]]のみ
- 以下の手順で、事前にインデックスを作成する必要あり。

```sql
CREATE INDEX pgroonga_statuses_text_index ON statuses USING pgroonga (text);
CREATE INDEX pgroonga_media_attachments_description_index ON media_attachments USING pgroonga (description);
```
