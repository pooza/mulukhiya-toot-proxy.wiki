## 設定例

[キュアスタ！](https://precure.ml)で実際に設定している、[mulukhiya-rubicure](https://github.com/pooza/mulukhiya-rubicure)を使用した例。

```yaml
api:
  custom:
    - command:
        - bin/cure.rb
        - series
      description: プリキュア全シリーズの情報を返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/series
    - command:
        - bin/cure.rb
        - series
        - index
      description: プリキュア全シリーズの名前を返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/series/index
    - command:
        - bin/cure.rb
        - series
        - :name
      choices:
        name: /mulukhiya/api/rubicure/series/index
      description: プリキュアの1シリーズ分の情報を返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/series/:name
    - command:
        - bin/cure.rb
        - girls
      description: プリキュア全員の情報を返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/girls
    - command:
        - bin/cure.rb
        - girls
        - index
      description: プリキュア全員の名前を返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/girls/index
    - command:
        - bin/cure.rb
        - girls
        - :name
      choices:
        name: /mulukhiya/api/rubicure/girls/index
      description: プリキュアひとり分の情報を返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/girls/:name
    - command:
        - bin/cure.rb
        - girls
        - calendar
      description: プリキュアの誕生日をiCalendarで全て返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/girls/calendar
    - command:
        - bin/cure.rb
        - cast
        - calendar
      description: プリキュア声優の誕生日をiCalendarで全て返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/cast/calendar
    - command:
        - bin/cure.rb
        - livecure
      description: 実況日程を返します。
      dir: /home/pooza/repos/mulukhiya-rubicure
      path: rubicure/livecure
```

- `path`はURLの作成に使われる。上の例、先頭のエントリでは `https://precure.ml/mulukhiya/api/rubicure/series` になる。
- `command`は、コマンドラインを配列で。標準出力に結果を出力するコマンドを事前に用意する。（後述）
- `description`は[[モロヘイヤHOME]]での説明文に使われる。
- [動作例](https://precure.ml/mulukhiya/app/api)

## コマンド

- 通常は、JSONを標準出力に出力する。
- JSON以外を返すAPIでは以下のフォーマットで。（CGIと同じ）
  - 1行目 Content-Typeヘッダ（`Content-Type: application/pdf` 等）
  - 2行目 空行
  - 3行目以降 本文
- エラー時は0以外のエラーレベルを返す。

## キャッシュ

- 実行結果はデフォルトで、24時間キャッシュされる。
- `rake mulukhiya:api:cache:clean` を実行すればクリア。
