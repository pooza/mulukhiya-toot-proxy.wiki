## 対象とする投稿

- [[コマンドトゥート]]を対象とする。

## 機能

- フィルタの登録/削除を行う。
- 設定したフィルタは300分後に解除される。

## コントローラーによる制約

- [[MisskeyController]]対応は未実装
- [[PleromaController]]対応は未実装
- [[MeisskeyController]]対応は未実装

## アンダースコア名

`filter_command`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `post_toot`

## コマンドトゥートの例

- 実況の表示/非表示に特化した「[実況隠すやつ](https://gist.github.com/pooza/4851a1226146508a83e9c1235de5af8a)」の利用も可。

### 実況を隠す

```yaml
command: filter
tag: 実況
```

### 実況を表示

```yaml
command: filter
tag: 実況
action: unregister
```
