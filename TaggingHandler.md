## 対象とする投稿
- 公開範囲が「公開」または「パブリック」である投稿。
- 事前に設定した宛先へのメンションは対象外。（後述）
- [[コマンドトゥート]]は対象外。

## 機能
- 投稿本文中に[[ハッシュタグ辞書]]に含まれたワードがあれば、本文末尾にそのタグを加える。  
  但し、アカウント名 `@pooza` 等は、タギングの対象に含まない。
- アンケートの選択肢、メディアファイルの注釈文もワード検索の対象とする。
- 他の[[ハンドラ]]からハッシュタグを受け取った場合は、それを加える。
- 画像を添付された投稿には[[/tagging/attachment_tags/image|タグ付けに関する設定項目#taggingattachment_tagsimage]]で設定したタグを加える。
- 動画を添付された投稿には[[/tagging/attachment_tags/video|タグ付けに関する設定項目#taggingattachment_tagsvideo]]で設定したタグを加える。
- 楽曲を添付された投稿には[[/tagging/attachment_tags/audio|タグ付けに関する設定項目#taggingattachment_tagsaudio]]で設定したタグを加える。
- [[/tagging/default_tags|タグ付けに関する設定項目#taggingdefault_tags]]が設定されていたら、[デフォルトハッシュタグ](https://ja.mstdn.wiki/%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%82%BF%E3%82%A4%E3%83%A0%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%92%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%82%BF%E3%82%B0%E3%82%BF%E3%82%A4%E3%83%A0%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AB%E7%BD%AE%E3%81%8D%E6%8F%9B%E3%81%88%E3%82%8B)として加える。
- [[ユーザー任意のタグ|TaggingHandler#ユーザー設定]]が設定されていたら、加える。
- 本文中に既にあるハッシュタグは追記しない。

## アンダースコア名
`tagging`

## 対象イベント
- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`

## ユーザー設定
- 各ユーザーは、以下の様な[[コマンドトゥート]]を実行しておくことで固定のタグを設定できる。（`#実況 #仮面ライダー` が全ての投稿に加わる）
```yaml
command: user_config
tags:
  - 実況
  - 仮面ライダー
```
- ユーザー任意の固定タグは、以下の[[コマンドトゥート]]でクリアできる。
```yaml
command: user_config
tags: null
```
- [[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`から、これらの操作を行うことも可能。

## 例外とする宛先
投稿がメンションである場合に、宛先がエージェントである場合はタギングを行うべきでないことがある。  
その様なエージェントを、[[/agent/accts|基本的な設定項目#agentaccts]]で事前に設定しておくことができる。デフォルトでは、以下の宛先が該当。

- `@relayctl@hashtag-relay.dtp-mstdn.jp`

## 他のハンドラとの関係
- 他の[[ハンドラ]]から、アーティスト名等のタグを受け取ることがある。

## 関連する設定項目
- [[/tagging/default_tags|タグ付けに関する設定項目#taggingdefault_tags]]
- [[/tagging/dictionaries/*/url|タグ付けに関する設定項目#taggingdictionariesurl]]
- [[/tagging/dictionaries/*/fields|タグ付けに関する設定項目#taggingdictionariesfields]]
- [[/tagging/word/minimum_length|タグ付けに関する設定項目#taggingwordminimum_length]]
- [[/tagging/attachment_tags/image|タグ付けに関する設定項目#taggingattachment_tagsimage]]
- [[/tagging/attachment_tags/video|タグ付けに関する設定項目#taggingattachment_tagsvideo]]
- [[/agent/accts|基本的な設定項目#agentaccts]]
