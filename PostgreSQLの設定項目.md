## 設定例

```yaml
postgres:
  dsn: postgres://misskey:password@127.0.0.1:5432/misskey
  query_log: false
  slow_query:
    seconds: 3
  pgroonga: true
  pgbouncer:
    enable: auto
    timeout: 2
  pool:
    size: 10
    timeout: 5
```

## 詳細

### /postgres/dsn

- PostgreSQLへの接続情報をDSN（`postgres://user:password@127.0.0.1:5432/dbname` 形式）で指定。

### /postgres/pgbouncer/enable

- `/mulukhiya/api/health` に pgbouncer の待ち行列を載せるかどうか（5.36.0〜）。デフォルトは `auto`。
- `auto` は **DSN のポートが 5432 以外なら pgbouncer が挟まっている**とみなす。`true` / `false` で固定もできる。
- ⚠ **素の PostgreSQL に対して `true` を固定しないこと。**pgbouncer の管理コンソールへ入りに行くため、認証失敗が `/health` を叩くたびに PostgreSQL のログへ溜まる。
- 管理コンソールへの接続に追加の資格情報は要らない（`auth_type = trust` / `admin_users = pgbouncer` の構成を前提）。

### /postgres/pgbouncer/timeout

- pgbouncer の管理コンソールに問い合わせるときの制限秒数。デフォルトは `2`。
- ⚠ **接続の確立だけでなく、問い合わせ全体に掛かる**（5.36.0 で是正）。pgbouncer が「TCP は受けるが応答しない」状態でも `/health` は必ずこの秒数で返る。
- 期限切れのときは `pgbouncer` が `{"error": "..."}` になるだけで、**`status` は動かない**（観測が取れないこと自体では health を落とさない）。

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

### pgbouncer の待ち行列（5.36.0〜）

`/postgres/pgbouncer/enable` が有効なとき、`postgres` の下に `pgbouncer` が付く。

```json
"postgres": {
  "status": "OK",
  "pool": {"max": 10, "allocated": 1, "waiting": 0},
  "pgbouncer": {
    "database": "mastodon",
    "cl_active": 12, "cl_waiting": 0,
    "sv_active": 0, "sv_idle": 2, "maxwait": 0,
    "clients_used": 13, "clients_max": 500,
    "total_wait_time_us": 1790024
  }
}
```

- ⚠ **`pool` はモロヘイヤ自身（`/health` を処理した puma プロセス）の Sequel プールしか見ていない。**実際に枯れるのは **Mastodon 本体・Sidekiq と共有する pgbouncer** のほうなので、両方を見ないと判断できない。
- **`cl_waiting`** = サーバー接続を待ってブロックしているクライアント数。0 を超えていればプールが要求に足りていない。
- **`clients_used` / `clients_max`** = 箱全体のクライアント数と上限（`max_client_conn`）。⚠ 過去の障害はプールごとの待ちではなく**こちらの枯渇**だった。
- ⚠⚠ **`cl_waiting` と `maxwait` は「いまキューに居る人」の値**で、キューが捌けば 0 に戻る。**スクレイプの合間に起きて終わった詰まりは `total_wait_time_us`（起動からの累計・マイクロ秒）にしか残らない。**差分を取って使う。⚠ pgbouncer を再起動すると 0 に戻るので、負の差分は「再起動した」と読む。
- ⚠ **`pgbouncer` は `status` を持たず、`/health` の OK / WARN / NG 判定には影響しない。**閾値による自動判定はまだ無いので、人が見る前提の指標。
- 該当プールがまだ作られていない（誰も繋いでいない）ときは、値の代わりに `"absent": true` が入る。**0 と「不明」は違う。**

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
