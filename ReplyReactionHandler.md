## 対象とする投稿

- リアクション非対応インスタンス。現状はMastodonのみ該当。

## 機能

- リアクション（絵文字）を本文とする投稿を返信する。
- デフォルトでは無効。有効にするには、[[設定ファイル]]に以下を記述。

```yaml
handler:
  reply_reaction:
    disable: false
```

## アンダースコア名

`reply_reaction`

## 対象イベント

- [[イベント]] `post_reaction`
