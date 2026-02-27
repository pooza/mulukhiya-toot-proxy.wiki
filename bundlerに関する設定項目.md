## 設定例

```yaml
ruby:
  bundler:
    install: false
  did_you_mean: false
```

> **Note:** 5.0で `bundler:` から `ruby:` 配下に移動しました。

## 詳細

### /ruby/bundler/install

- `false`を指定すると、起動時の`bundle install`動作を行わない。デフォルトは`true`。

### /ruby/did_you_mean

- `false`を指定すると、Rubyを`--disable-did_you_mean`オプションを加えて起動する。デフォルトは`true`。
