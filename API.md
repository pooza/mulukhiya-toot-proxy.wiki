## POST /api/v1/statuses

POSTされた内容（トゥート）に対して[[ハンドラ]]を順次実行する。  
その結果によって改変されたトゥートをMastodon本体にPOST、Mastodon本体からの
レスポンスをユーザーに返す。

ユーザーに返すレスポンスは、通常のトゥートのものと互換性あり。  
但し、レスポンスヘッダ `X-Mulukhiya` を加えて返す形に拡張されている。
今のところは、各ハンドラが置き換えを行った回数を記録し、返している。

## GET /about

[[設置の手順]]ページの設置例ではこのエンドポイントにリバースプロキシを設定していない為、
一般ユーザーには公開されないが、現状はプログラム名とバージョン情報だけを含んだ、簡単なJSON文書を出力する。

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

200が返されることを、監視に利用することを想定。