> **⚠ 5.14.0で `/ruby/jit` および `/ruby/bundler` は廃止されました。**
> YJIT はランタイム判定に変更され、bundler 自動実行はカスタム API 分離により不要になりました。
> これらの設定キーが残っていても無視されますが、[[設定監査|公開API]]で不要キーとして検出されます。

## 設定例

```yaml
ruby:
  did_you_mean: false
```

## 詳細

### ~~/ruby/bundler/install~~ （5.14.0で廃止）

- ~~`false`を指定すると、起動時の`bundle install`動作を行わない。デフォルトは`true`。~~

### ~~/ruby/jit~~ （5.14.0で廃止）

- ~~YJIT の有効/無効を指定。ランタイム判定に移行したため不要。~~

### /ruby/did_you_mean

- `false`を指定すると、Rubyを`--disable-did_you_mean`オプションを加えて起動する。デフォルトは`true`。
