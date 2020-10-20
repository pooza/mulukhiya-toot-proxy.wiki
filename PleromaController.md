## 対応API
- POST /api/v1/statuses
- POST /api/v1/statuses/:id/bookmark
- POST /api/v1/media
- POST /api/v1/pleroma/chats/:chat_id/messages

## ハンドラへの制約
以下の[[ハンドラ]]は実行できない。

- イベントが以下のもの __以外__ である[[ハンドラ]]。
  - `pre_toot`
  - `post_toot`
  - `pre_upload`
  - `post_upload`
  - `pre_thumbnail`
  - `pre_thumbnail`
- [[FilterCommandHandler]]

## その他の制約
- [[お知らせ]]対応は未実装。
- [[タグフィード]]対応は未実装。
- [[メディアカタログ]]対応は未実装。

## nginxの設定例
[標準の設定ファイル](https://git.pleroma.social/pleroma/pleroma/-/blob/develop/installation/pleroma.nginx)を使用し、
同一ホストにモロヘイヤを置く想定で。
```
  location = /api/v1/statuses {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $http_host;
    if ($http_x_mulukhiya != '') {
      proxy_pass http://localhost:4000;
    }
    if ($http_x_mulukhiya = '') {
      proxy_pass http://localhost:3008;
    }
  }
  location = /api/v1/media {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $http_host;
    if ($http_x_mulukhiya != '') {
      proxy_pass http://localhost:4000;
    }
    if ($http_x_mulukhiya = '') {
      proxy_pass http://localhost:3008;
    }
  }
  location ~ ^/api/v1/statuses/[a-zA-Z0-9]+/bookmark$ {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $http_host;
    if ($http_x_mulukhiya != '') {
      proxy_pass http://localhost:4000;
    }
    if ($http_x_mulukhiya = '') {
      proxy_pass http://localhost:3008;
    }
  }
  location ~ ^/api/v1/pleroma/chats/[a-zA-Z0-9]+/messages$ {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $http_host;
    set $test "${request_method}${http_x_mulukhiya}";
    if ($test = 'POST') {
      proxy_pass http://localhost:3008;
    }
    if ($test != 'POST') {
      proxy_pass http://localhost:4000;
    }
  }
  location ^~ /mulukhiya {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $http_host;
    proxy_pass http://localhost:3008;
  }
  location ^~ /auth/twitter {
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    proxy_redirect off;
    proxy_pass http://localhost:3008;
  }
```

## 設定ファイルのサンプル
- [[Pleromaの設定項目]]
```
environment: production
controller: pleroma
pleroma:
  url: https://pleroma.example.com/
handler:
  tweet:
    disable: false
agent:
  test:
    token: hogehoge
  info:
    token: fugafuga
postgres:
  dsn: postgres://pleroma@localhost:5432/pleroma
user_config:
  redis:
    dsn: redis://localhost:6379/1
sidekiq:
  redis:
    dsn: redis://localhost:6379/2
  auth:
    password: your_password
slack:
  hooks:
    - https://hooks.slack.com/services/xxxxx
    - https://discordapp.com/api/webhooks/xxxxx/slack
amazon:
  associate_tag: hoge
  access_key: fuga
  secret_key: piyo
  affiliate: true
spotify:
  client:
    id: hoge
    secret: fuga
google:
  api:
    key: xxxxx
twitter:
  consumer:
    key: xxxxx
    secret: xxxxx
  status:
    tags:
      - タグ1
      - タグ2
tagging:
  default_tags:
    - デフォルトタグ1
    - デフォルトタグ2
  dictionaries:
    - url: https://mstdn.example.com/dictionaries/dic1
      fields:
        - cure_name
        - human_name
        - cv
    - url: https://mstdn.example.com/dictionaries/dic2
      fields:
        - field1
        - field2
    - url: https://mstdn.example.com/dictionaries/dic3
      type: relative
    - url: https://mstdn.example.com/dictionaries/dic4
      type: mecab
crypt：
  salt: your_salt
  password: your_password
```
