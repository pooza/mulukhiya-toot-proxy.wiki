## ハンドラを置く場所

`lib/mulukhiya_toot_proxy/handler` ディレクトリに。

## ハンドラの名前

Pascalケースで命名。末尾に `Handler` 。（例えば `HelloWorldHandler`）  
それをアンダースコア化したのが「アンダースコア名」。（例えば `hello_world`）
末尾に拡張子`.rb`を加え、`handler`ディレクトリ内に配置。

## 実装例
全てのトゥートの末尾に、モロヘイヤのバージョンを書き加えるハンドラです。
```
module MulukhiyaTootProxy
  class HelloWorldHandler < Handler
    def exec(body, headers = {})
      body['status'] += Package.version
      return body
    end
  end
end
```
[[基底ハンドラ]]ごとにいくつか、実装しなければいけないインターフェースメソッドがあります。  
[[Handler]]（最基底のハンドラ）では、唯一`exec`メソッドがそれ。