- [[コマンドトゥート]]に記述されたトゥートやツイートを、[[GROWI]]に保存する。
- 事前に以下の様な[[コマンドトゥート]]を実行しておく必要あり。

```
command: user_config
growi:
  url: https://growi.example.com/
  token: aaaaaaa
```

## スーパークラス
[[CommandHandler]]

## アンダースコア名
`growi_clipping_command`

## 他のハンドラとの関係
- [[UserConfigCommandHandler]]

## クリップ時のコマンドトゥートの例
```
command: growi_clipping
url: https://mstdn.b-shock.org/web/statuses/101174949514000317
```
```
command: growi_clipping
url: https://twitter.com/pooza/status/1069433490884755459
```