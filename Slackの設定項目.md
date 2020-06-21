## 設定例
```
slack:
  hooks:
    - https://hooks.slack.com/services/xxxxx
    - https://discordapp.com/api/webhooks/xxxxx/slack
```
## 詳細
### /slack/hooks/*
- 例外発生時の通知先。Slackのwebhookと互換性のあるURLを列挙。  
- 任意項目だが、設定を強く推奨。  
  - モロヘイヤの誤動作は最悪のケースでは「トゥートが行えない」ことにつながり、インスタンスの
    メンバーが異常をトゥートで報告することすらできなくなると考えられる。
    アラートを受け取る手段は極力確保しておくべき。  
- モロヘイヤ自身のwebhookを設定することも可能だが、無意味と思われるw
- Discordの指定も可。
  - 末尾に `/slack` を加えることをお忘れなく。
