## 対象メディアファイル
- メディアタイプが`image`で始まる。
- 長辺が[[/handler/image_resize/pixel|メディアファイルに関する設定項目#handlerimageresizepixel]]で指定したピクセル（デフォルトは`1280`）より長い。
- [[MastodonController]]では、動画のサムネイルも対象に含まれる。

## 機能
- 長辺が[[/handler/image_resize/pixel|メディアファイルに関する設定項目#handlerimageresizepixel]]で指定したピクセル（デフォルトは`1280`）になる様に縮小。
- [[MastodonController]]では、`1280`より大きな値にする為には[本体改造](https://github.com/pooza/mulukhiya-toot-proxy/wiki/%E8%A8%AD%E7%BD%AE%E3%81%AE%E6%89%8B%E9%A0%86#%E6%9C%AC%E4%BD%93%E6%94%B9%E9%80%A0)も必要。

## アンダースコア名
`image_resize`

## 対象イベント
- [[イベント]] `pre_upload`
- [[イベント]] `pre_thumbnail`

## 関連する設定項目
- [[/handler/image_resize/pixel|メディアファイルに関する設定項目#handlerimageresizepixel]]
