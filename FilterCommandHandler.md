## 対象とする投稿
- [[コマンドトゥート]]を対象とする。

## 機能
- フィルタの登録/削除を行う。

## コントローラーによる制約
- [[MisskeyController]]対応は未実装
- [[DolphinController]]対応は未実装
- [[PleromaController]]対応は未実装

## スーパークラス
[[CommandHandler]]

## アンダースコア名
`filter_command`

## 対象イベント
- `pre_toot`
- `post_toot`

## コマンドトゥートの例
- 実況の表示/非表示に特化した「[実況隠すやつ](https://gist.github.com/pooza/4851a1226146508a83e9c1235de5af8a)」の利用も可。
### 実況を隠す
```
command: filter
tag: 実況
```
### 実況を表示
```
command: filter
tag: 実況
action: unregister
```