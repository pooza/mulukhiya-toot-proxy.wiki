## POST /api/v1/statuses

POSTされた内容（トゥート）に対して[[ハンドラ]]を順次実行する。  
その結果によって改変されたトゥートをMastodon本体にPOST、Mastodon本体からの
レスポンスをユーザーに返す。  
ユーザーに返すレスポンスは、通常のトゥートのものと互換性あり。  

但し、レスポンスヘッダ `X-Mulukhiya` を加えて返す形に拡張されている。
ヘッダの内容は、各ハンドラが置き換えを行った回数。

また、設定ファイルにて[[/nowplaying/hashtag|設定ファイル#nowplayinghashtag]]が
`true` に設定されている場合は、レスポンスからtags配列の破棄を行う。

## POST /mulukhiya/webhook/ダイジェスト

## GET /mulukhiya/webhook/ダイジェスト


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