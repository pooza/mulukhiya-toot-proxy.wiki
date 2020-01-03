### ハンドラへの制約
以下の[[ハンドラ]]は実行できない。

- イベントが `pre_toot` `post_toot` `pre_upload` `post_upload` `post_bookmark` 以外であるハンドラ。
- [[ImageHandler]]をスーパークラスとするハンドラ。
- [[ResultNotificationHandler]]以外の、通知に関連したハンドラ。
- [[FilterCommandHandler]]（Dolphinにフィルタ機能が存在しない為）

## その他の制約
- [[webhook]]対応は未実装。