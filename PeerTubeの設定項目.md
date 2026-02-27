## 設定例

```yaml
service:
  peer_tube:
    hosts:
      - fedimovie.com
      - framatube.org
      - peertube.example.com
```

> **Note:** 5.0で `peer_tube:` から `service/peer_tube` 配下に移動しました。

## 詳細

### /service/peer_tube/hosts

- 対象インスタンスを配列で指定。デフォルトでは `fedimovie.com` のみ対象。
