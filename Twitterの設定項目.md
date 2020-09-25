## 設定例
```
twitter:
  consumer:
    key: xxxxx
    secret: xxxxx
  status:
    default_tags:
      - タグ1
      - タグ2
```
## 詳細
### /twitter/consumer/key

- コンシューマキーを指定。

### /twitter/consumer/secret

- コンシューマシークレットを指定。

### /twitter/status/default_tags

- [[TweetHandler]]使用時、ツイート時に付加するハッシュタグを配列で。

### /twitter/status/appendable_tags

- 配列で指定。
- デフォルトは `実況` のみ。もし、ユーザーの固定タグに `#実況` タグが含まれていたら、ツイート末尾に `#実況タグ`を含める。
