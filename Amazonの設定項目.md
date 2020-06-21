## 設定例
```
amazon:
  associate_tag: hoge-22
  access_key: fugafuga
  secret_key: piyopiyo
  affiliate: true
```
## 詳細
### /amazon/associate_tag

- Amazonのアソシエイトタグを指定。  

### /amazon/access_key

- Amazonアソシエイトのアクセスキーを指定。  

### /amazon/secret_key

- Amazonアソシエイトのシークレットキーを指定。  

### /amazon/affiliate

- Amazonのアフィリエイトを使用する場合は `true` を指定。  
- デフォルトは`false`、アフィリエイトを使用しない場合は指定不要。
- URLの末尾に `/amazon/associate_tag` で設定したタグが、 `?tag=hogefuga` 形式で追加される。  
