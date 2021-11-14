## 対応API

- POST /api/v1/statuses
- POST /api/v1/statuses/:id/bookmark
- POST /api/v1/media
- POST /api/v1/pleroma/chats/:chat_id/messages

## ハンドラへの制約

以下の[[ハンドラ]]には対応していない。

- [[FilterCommandHandler]]
- [[ItunesImageHandler]]
- [[YouTubeImageHandler]]
- [[AmazonImageHandler]]
- [[SpotifyImageHandler]]

## イベントへの制約

以下の[[イベント]]には対応していない。

- `pre_thumbnail`
- `post_thumbnail`
- `post_fav`
- `post_boost`
- `post_search`
- `announce`
- `follow`

## その他の制約

- [[お知らせ]]には非対応。

## nginxの設定例

[標準の設定ファイル](https://git.pleroma.social/pleroma/pleroma/-/blob/develop/installation/pleroma.nginx)を使用し、
同一ホストにモロヘイヤを置く想定で。

```nginx
  location = /api/v1/statuses {
    if ($http_x_mulukhiya != '') {
      proxy_pass http://localhost:4000;
    }
    if ($http_x_mulukhiya = '') {
      proxy_pass http://localhost:3008;
    }
  }
  location = /api/v1/media {
    if ($http_x_mulukhiya != '') {
      proxy_pass http://localhost:4000;
    }
    if ($http_x_mulukhiya = '') {
      proxy_pass http://localhost:3008;
    }
  }
  location ~ ^/api/v1/statuses/[a-zA-Z0-9]+/bookmark$ {
    if ($http_x_mulukhiya != '') {
      proxy_pass http://localhost:4000;
    }
    if ($http_x_mulukhiya = '') {
      proxy_pass http://localhost:3008;
    }
  }
  location ~ ^/api/v1/pleroma/chats/[a-zA-Z0-9]+/messages$ {
    set $test "${request_method}${http_x_mulukhiya}";
    if ($test != 'POST') {
      proxy_pass http://localhost:4000;
    }
    if ($test = 'POST') {
      proxy_pass http://localhost:3008;
    }
  }
  location ^~ /mulukhiya {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $http_host;
    proxy_pass http://localhost:3008;
  }
```

## 設定ファイルのサンプル

- [[Pleromaの設定項目]]

```yaml
agent:
  info:
    token: your_token
  test:
    token: your_token
alert:
  hooks:
    - https://hooks.slack.com/services/xxxxx
    - https://discordapp.com/api/webhooks/xxxxx/slack
controller: pleroma
crypt:
  password: your_password
  salt: your_salt
environment: production
handler:
  default_tag:
    tags:
      - タグ1
      - タグ2
  dictionary_tag:
    dics: []
  hexo_announce:
    category: お知らせ
  image_resize:
    pixel: 1920
  itunes_image:
    disable: true
  spotify_image:
    disable: true
  you_tube_image:
    disable: true
pleroma:
  attachment:
    types:
      image: image/jpeg
  url: https://pleroma.example.com/
postgres:
  dsn: postgres://pleroma@localhost:5432/pleroma
sidekiq:
  auth:
    password: your_password
  redis:
    dsn: redis://localhost:6379/2
user_config:
  redis:
    dsn: redis://localhost:6379/1
```
