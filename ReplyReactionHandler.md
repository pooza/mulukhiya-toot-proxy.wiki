## 対象とする投稿

- リアクション非対応のサーバー。現状はMastodonのみ該当（5.46.0 から Akkoma は対応側。Akkoma の利用者へは返信しない）。

## 機能

- リアクション（絵文字）を本文とする投稿を返信する。
- ⚠ **デフォルトで有効。**`/handler/reply_reaction` に `disable` キーは無く、`Config#disable?` は `== true` でしか止めないため。
- ⚠ 実際に動くかは `ReplyReactionHandler#disable?` が見る `controller_class.reaction?` 次第で、**リアクションを持つ SNS（Misskey 系、5.46.0 からは Pleroma 系＝Akkoma も）でのみ動作する**。
- 止めたい場合だけ [[設定ファイル]]に以下を記述。

```yaml
handler:
  reply_reaction:
    disable: true
```

## アンダースコア名

`reply_reaction`

## 対象イベント

- [[イベント]] `post_reaction`
