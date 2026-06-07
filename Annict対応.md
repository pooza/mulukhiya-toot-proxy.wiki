## 機能

アニメ視聴記録サービス[Annict](https://annict.com)との連動が出来る。

- Annictで行った、アニメの視聴記録のまとめが、インスタンスに投稿される。
  - [サンプル](https://precure.ml/@pooza/104678450014333562)
- 5.22.0〜: クライアント（capsicum 等）から `POST /mulukhiya/api/annict/record` を経由して、視聴記録（感想付き）を投稿できる。
- 5.25.0〜: クライアントから `POST /mulukhiya/api/annict/review` を経由して、作品全体の感想（review）を投稿できる（エピソード単位の記録とは別に、作品まるごとへの感想）。

## 設定

- Annictに対し、[アプリケーション登録](https://annict.com/oauth/applications)を行う。
  - リダイレクトURIは、今のところ `urn:ietf:wg:oauth:2.0:oob` で。
- [[Annictの設定項目]]に対し、設定を行う。
- ユーザー側も、[[モロヘイヤHOME]]内のページ`/mulukhiya/app/config`にて設定が必要。

## 5.22.0 以降の OAuth スコープ拡張と再認可

5.22.0 で `POST /annict/record`（視聴記録の投稿）を追加した関係で、要求 OAuth スコープを `[read]` から `[read, write]` に拡張した。

- 5.21.x までに Annict 連携を行ったユーザーは、視聴記録投稿（クライアント側 UI を含む）を利用するには **再認可が必要**。
- 既存のスコープ `read` のままでも、視聴記録の取得・ポーリング・サーバーからの投稿まとめは引き続き動作する。記録の **新規投稿のみ** が再認可必須。
- capsicum 側は v1.26 で再認可フローを案内する想定。
