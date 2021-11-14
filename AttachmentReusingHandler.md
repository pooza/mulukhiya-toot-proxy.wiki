## 対象とする投稿

- 添付ファイルを含む投稿。

## 機能

- 添付ファイルの中に、md5が一致するファイルが既に存在したら、そのファイルの添付に置き換える。
- デフォルトでは無効。有効にするには、\[[設定ファイル]]に以下を記述。

```yaml
handler:
  attachment_reusing:
    disable: false
```

## コントローラーによる制約

- [[MastodonController]]対応は未実装
- [[MeisskeyController]]対応は未実装
- [[PleromaController]]対応は未実装

## アンダースコア名

`attachment_reusing`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_chat`
