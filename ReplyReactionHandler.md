## 対象とする投稿

- リアクション非対応インスタンス。現状はMastodonのみ該当。

## 機能

- リアクション（絵文字）を本文とする投稿を返信する。
- ⚠ **デフォルトで有効。**`/handler/reply_reaction` に `disable` キーは無く、`Config#disable?` は `== true` でしか止めないため。
- ⚠ 実際に動くかは `ReplyReactionHandler#disable?` が見る `controller_class.reaction?` 次第で、**リアクションを持つ SNS（Misskey 系）でのみ動作する**。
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
