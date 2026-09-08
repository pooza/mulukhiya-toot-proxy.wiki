## 対象とする投稿

- 公開範囲が「公開」または「パブリック」である投稿。
- [[コマンドトゥート]]は対象外。

## 機能

- 投稿内容にPieFedコミュニティのアカウントへのメンションが含まれている場合、そのコミュニティに関連付けられたハッシュタグを自動的に追加する。
- コミュニティとハッシュタグの対応は、PieFedの[community-hashtag-map](https://github.com/karasugawasu/pyfedi/tree/main/app/plugins/community_hashtag_injector)プラグインから取得し、Redisにキャッシュする。

## アンダースコア名

`group_tag`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`

## 関連する設定項目

- `/handler/group_tag/sources` — community-hashtag-map JSONのURL（配列）
- `/handler/group_tag/cache_ttl` — キャッシュの有効期間（秒、既定値3600）
