## 対象とする投稿

- 設定されたルールの正規表現パターンにマッチする本文を含む投稿。

## 機能

- 投稿本文が指定のパターンにマッチした場合、特定のハッシュタグを除去する。
- [[DictionaryTagHandler]]等で自動付与されたタグのうち、不要なものを条件付きで取り除くのに使用。

## アンダースコア名

`removal_rule_tag`

## 対象イベント

- [[イベント]] `pre_toot`
- [[イベント]] `pre_webhook`
- [[イベント]] `pre_draft`（Misskey）

## 設定例

```yaml
handler:
  removal_rule_tag:
    rules:
      - search: 'パターンの正規表現'
        removal_tags:
          - 除去するタグ名
```
