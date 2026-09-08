## 対象とする投稿

- Misskeyのチャンネルへの投稿。
- 設定で指定されたチャンネルへの投稿のみが対象。

## 機能

- 特定のチャンネルに投稿があった際に、設定された管理者アカウントに通知を送る。
- コミュニティの運営や、重要なチャンネルの監視に便利。
- チャンネル機能を持つ[[コントローラー]]（[[MisskeyController]]等）でのみ有効。

## アンダースコア名

`channel_notification`

## 対象イベント

- [[イベント]] `post_toot`

## 関連する設定項目

- [[/handler/channel_notification/channels|Misskeyの設定項目#handlerchannel_notificationchannels]]

## 設定例

```yaml
handler:
  channel_notification:
    disable: false
    channels:
      - name: 絵文字提案所
        notify_to: '@admin'
      - name: 不具合報告
        notify_to: '@admin'
```
