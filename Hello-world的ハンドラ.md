## ハンドラを置く場所

`lib/mulukhiya_toot_proxy/handler` ディレクトリに。

## ハンドラの名前

Pascalケースで命名。末尾に `Handler` 。（例えば `HelloWorldHandler`）  
それをアンダースコア化したのが「アンダースコア名」。（例えば `hello_world`）  
アンダースコア名の末尾に拡張子`.rb`を加え、`handler`ディレクトリ内に配置。

## 実装例
以下、全てのトゥートの末尾に、モロヘイヤのバージョンを書き加えるハンドラのサンプル。
```
module MulukhiyaTootProxy
  class HelloWorldHandler < Handler
    def exec(body, headers = {})
      body['status'] += Package.version
      increment!
      return body
    end
  end
end
```
- [ginseng-core](https://github.com/pooza/ginseng-core)、[ginseng-postgres](https://github.com/pooza/ginseng-postgres)等の野良gemを`require`している。これらは、拙作ツールで使用している共通メソッドをgem化したもの。
- モロヘイヤ固有、[ginseng-core](https://github.com/pooza/ginseng-core)、[ginseng-postgres](https://github.com/pooza/ginseng-postgres)内のクラスは`require`する必要なし。オートロードされる為。
- [[基底ハンドラ]]ごとにいくつか、実装しなければいけないインターフェースメソッドあり。[[Handler]]（最基底のハンドラ）では、唯一`exec`メソッドがそれ。

## 設定ファイル
[[/handlers|設定ファイル#handlers]]の適当な場所に、アンダースコア名`hello_world`を追記。  
この様な単純なハンドラでは考慮する必要がないが、[[/handlers|設定ファイル#handlers]]内での順位に注意。
前提となるハンドラが全て実行されたあとに記述すること。

## 面白いハンドラを書いたら
みんなが使えそうなものなら、Issue起票、プルリクなどで教えてください。  
検討の上、次のバージョンに加えるかも知れません。  
[[開発者連絡先]]までご一報頂くのでもよいです。