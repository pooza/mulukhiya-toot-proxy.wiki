## 設定例
```
spotify:
  client_id: hoge
  client_secret: fuga
  language: ja,en-US;q=0.9,en;q=0.8
```
## 詳細
### /spotify/client_id

- SpotifyのClient IDを指定。  

### /spotify/client_secret

- SpotifyのClient Secretを指定。  

### /spotify/language

- SpotifyのAPIにリクエストヘッダ `Accept-Language` として送信される値。
- デフォルトは`ja,en-US;q=0.9,en;q=0.8`。日本国内の通常の用途では指定不要。
