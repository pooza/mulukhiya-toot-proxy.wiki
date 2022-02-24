## 設定例

```yaml
bundler:
  install: false
  did_you_mean: false
```

## 詳細

### /bundler/install

- `false`を指定すると、起動時の`bundle install`動作を行わない。デフォルトは`false`。

### /bundler/did_you_mean

- `false`を指定すると、Rubyを`--disable-did_you_mean`オプションを加えて起動する。デフォルトは`true`。
