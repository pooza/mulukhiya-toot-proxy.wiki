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

## ユーザー設定
- 各ユーザーは事前に、以下の様な[[コマンドトゥート]]を実行しておく必要あり。
```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```
