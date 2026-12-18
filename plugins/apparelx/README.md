# ApparelX(国内版)

![ApparelX](assets/logo.png)

ApparelX(www.apparelx.jp)の資材カタログを、Claude・ChatGPT・Codex などの AI のアプリから使うためのプラグインです。生地・裏地・芯地・ボタン・ファスナー・テープなど約 2 万 5 千点の資材を会話で探して比べられます。会員の方はログインすると、御社の単価・在庫・出荷の目安を確かめ、本人だけの「AI のバッグ」にまとめ、注文の下書きを作れます。注文は、いつも会員が ApparelX の画面で確定します。

日本国外の会社の方は [ApparelX Global](../apparelx-global/)(www.apparel-x.com)をお使いください。

## English

This plugin connects your AI app to the ApparelX Materials Catalog for the ApparelX Japan store (www.apparelx.jp, prices in Japanese yen). ApparelX is a B2B marketplace for apparel materials such as fabrics, linings, interlinings, buttons, zippers and tapes. Anyone can search and compare materials without signing in. ApparelX members sign in on the ApparelX website to check their company's prices, stock and estimated shipping dates, add materials to a private AI bag and prepare orders. Orders are always confirmed by the member on ApparelX. The skills in this plugin are written in Japanese. Companies outside Japan should use the ApparelX Global plugin instead.

## 入っている物

- ApparelX の資材カタログへの接続(MCP サーバー、HTTPS): `https://www.apparelx.jp/catalog_mcp.php`
  - ログインなしで使える道具: 探す・詳しく見る・比べる・似た物・語の一覧・「バッグに入れる」リンクを作る
  - 会員がログインして使う道具: 御社の単価・在庫と出荷の目安・会員の検索・お気に入りや買った物の一覧・買い方・見本の依頼の下書き・AI のバッグ(見る・入れる・数量・消す・前の注文から入れる)・合計・注文の下書き・注文の履歴と状況
- スキル 4 つ
  - `find-materials` 資材の探し方(分類・混率・目付・幅・風合い・色の順に絞る、0 件の時のゆるめ方、比べる、代わり)
  - `bag-to-order` バッグから注文まで(買い方 → 単価と在庫 → AI のバッグ → 合計 → 確定の画面)
  - `reorder-and-status` 再注文と状況(出荷・追跡・書類、前の注文から再注文)
  - `source-from-spec` 仕様書から資材をそろえる(部位ごとに候補を出し、量を出して 1 つのバッグに)

## 入れ方

- Claude(claude.ai・Claude Desktop・Cowork・Claude Code): Claude のディレクトリから入れます。Claude Code では次の 1 行でも入れられます。

```
/plugin install apparelx --marketplace apparelx/ai-plugins
```

- ChatGPT・Codex: プラグインのディレクトリから入れます。

## 使うには

- 探す・比べるのはログインが要りません。
- 価格・在庫・バッグ・注文は、ApparelX の会員(法人)のアカウントが要ります。ApparelX の画面でログイン(パスワード・Google・Apple・Microsoft・パスキー)し、二段階目の確認のあと、AI のアプリとのつながりを許可します。
- Claude Code では `/mcp` で `apparelx` を選んでログインします。

## データの扱い

- このプラグインは、お使いのコンピューターでプログラムを動かしません。AI のアプリが ApparelX の MCP サーバーへ道具の呼び出し(検索の条件・商品の番号・数量など)を送り、結果を受け取るだけです。会話の全文は ApparelX に送られません。
- パスワードは AI のアプリに渡りません。AI が読めるのは、あなたが ApparelX で見られる情報だけです。
- AI が書けるのは、本人だけが見られる「AI のバッグ」だけです。注文と支払いは、ApparelX の画面で確定するまで行われません。AI は注文の承認もできません。
- ApparelX は道具の呼び出しを記録します(道具の名前・結果・時刻。引数の文は 90 日で消します)。会社の管理者は「AI とのつながり」で会社の接続を見て止められます。
- 詳しくは [個人情報保護方針](https://www.apparelx.jp/guide/privacypolicy)・[利用規約](https://www.apparelx.jp/guide/termsandconditions)・[AI のアプリから ApparelX を使う](https://www.apparelx.jp/ai_guide.php) をご覧ください。

## サポート

[ApparelX のサポート](https://www.apparelx.jp/support.php) へお問い合わせください。注文やアカウントの情報を公開の場に書かないでください。

## ライセンス

[Apache License 2.0](LICENSE)。ApparelX の名前とロゴはこのライセンスの対象外です([NOTICE](NOTICE))。
