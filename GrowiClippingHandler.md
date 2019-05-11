## 対象トゥート
- 本文中に `#growi` を含んだトゥート。

## 機能
- 本文中を[[GROWI]]に保存する。

## スーパークラス
[[Handler]]

## アンダースコア名
`growi_clipping`

## 対象イベント
- `pre_toot`
- `pre_webhook`

## 他のハンドラとの関係
- [[UserConfigCommandHandler]]を有効にし、各ユーザーが事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```
