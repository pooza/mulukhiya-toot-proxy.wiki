### ハンドラへの制約
以下の[[ハンドラ]]は実行できない。

- イベントが `pre_toot` `post_toot` `pre_upload` `post_upload` `post_bookmark` 以外であるハンドラ。
- [[ImageHandler]]をスーパークラスとするハンドラ。
- [[ResultNotificationHandler]]以外の、通知に関連したハンドラ。
- [[FilterCommandHandler]]（Dolphinにフィルタ機能が存在しない為）

## その他の制約
- [[webhook]]対応は未実装。

## nginxの設定
[Misskey公式の設定例](https://github.com/syuilo/misskey/blob/develop/docs/examples/misskey.nginx)を使用し、
同一ホストにモロヘイヤを置く想定で。
```
    location = /api/notes/create {
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto https;
      proxy_http_version 1.1;
      proxy_redirect off;

      if ($http_x_mulukhiya != '') {
        proxy_pass http://localhost:3000;
      }
      if ($http_x_mulukhiya = '') {
        proxy_pass http://localhost:3008;
      }
    }
    location = /api/drive/files/create {
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto https;
      proxy_http_version 1.1;
      proxy_redirect off;
      if ($http_x_mulukhiya != '') {
        proxy_pass http://localhost:3000;
      }
      if ($http_x_mulukhiya = '') {
        proxy_pass http://localhost:3008;
      }
    }
    location = /api/notes/favorites/create {
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto https;
      proxy_http_version 1.1;
      proxy_redirect off;
      if ($http_x_mulukhiya != '') {
        proxy_pass http://dev7.b-shock.local:3000;
      }
      if ($http_x_mulukhiya = '') {
        proxy_pass http://dev7.b-shock.local:3008;
      }
    }
    location ^~ /mulukhiya {
      proxy_pass http://localhost:3008;
    }
```
