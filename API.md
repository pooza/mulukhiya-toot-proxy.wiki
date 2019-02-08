## POST /api/v1/statuses

POSTされた内容（トゥート）に対して[[ハンドラ]]を順次実行する。  
その結果によって改変されたトゥートをMastodon本体にPOST、Mastodon本体からの
レスポンスをユーザーに返す。  
ユーザーに返すレスポンスは、通常のトゥートのものと互換性あり。  

但し、レスポンスヘッダ `X-Mulukhiya` を加えて返す形に拡張されている。
ヘッダの内容は、各ハンドラが置き換えを行った回数。

また、設定ファイルにて[[/nowplaying/hashtag|設定ファイル#nowplayinghashtag]]が
`true` に設定されている場合は、レスポンスからtags配列の破棄を行う。

## POST /mulukhiya/webhook/フックID

application/json形式でPOSTすると、対象サーバー（インスタンス）へのトゥートを行う[[Webhook]]。  
JSONのフォーマットは、SlackやDiscordと互換性あり。（Slackを優先）  
実在しないフックIDには404を、JSONに適切なトゥート本文が含まれていない場合は400を返す。

以下、実行例。
```
curl -H 'Content-Type: application/json' -X POST -d '{"text":"敵が増えてきた時に仕掛けてくるフラッシュ攻撃には気をつけろ！"}' https://mstdn.example.com/webhook/v1.0/toot/xxxx
```

フックのURLは、事前に以下のコマンドトゥートにて確認しておくこと。
```
command: webhook_url
```

## GET /mulukhiya/webhook/フックID

フックと同じURLをGETすると、実在するフックには200を、実在しないフックには404を返す。  
フックURLの妥当性の監視に使用することを想定。

## GET /about

[[設置の手順]]ページの設置例ではこのエンドポイントにリバースプロキシを設定していない為、
一般ユーザーには公開されないが、直接開くと簡単なJSON文書を出力する。

設置先サーバにcurlがインストールされているなら、以下実行。

```
curl -i http://localhost:3008/about
```

以下、レスポンス例。

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=UTF-8
Content-Length: 93
X-Content-Type-Options: nosniff
Connection: keep-alive
Server: thin

{"request":{"path":"/about","params":{}},"response":{"message":"mulukhiya-toot-proxy 1.0.0"}}
```

監視用途を想定。 `200`を返すことを監視するとよいと思う。