---
name: find-materials
description: ApparelX 国内版(www.apparelx.jp)で、生地・裏地・芯地・ボタン・ファスナー・テープなどの資材を、用途・服の種類・混率・目付・幅・風合い・色・サイズから探し、比べ、代わりを見つける時に使う。Use when searching the ApparelX Japan catalog for apparel fabrics and trims by use, composition, weight, width, hand feel, color or size, comparing items, or finding alternatives.
---

# 資材の探し方(ApparelX 国内版)

ApparelX の資材カタログの道具で探す。探す・比べるのはログインなしでできる。価格・在庫の数・出荷の目安は、ApparelX の会員がログインした後だけ。

道具の既定の言葉は英語なので、日本語で答える時は各道具に `language: "ja"` を付ける。

## 0. 品番・品名の一覧がある時、使い方を聞かれた時

- 品番や品名がもう分かっている行(仕様書・注文書・メール)は、1 行ずつ探さず、`catalog_match_lines` に 20 行ずつ渡す。結果が `matched` の行はそのまま使い、`several`・`candidates` の行は本人に選んでもらう。`discontinued`・`notSoldInCountry`・`notListed` は、わけを伝えて代わりを探す。
- 送料・返品・支払い・サンプル・会員登録などの使い方の問いは `catalog_search_guides` で記事を引き、`url` を付けて答える。`weak` が true の時は記事が無いと伝え、`contactUrl` を案内する。

## 1. 分類を決める

- 用途と服の種類から分類(`category`)を決める。例: 表地は `FABRIC`、裏地は `LINING`、芯地は `INTERLINING`、ボタンは `BUTTONS`、ファスナーは `FASTNERS`、リボン・テープ・コードは `TAPECORD`、ゴムは `GOMME`、ホックは `HOOKS`、袋布(スレキ)は `SLEEK`、伸止テープは `STAYTAPE`。
- 分類・小分類・素材・スタイル・コレクション・メーカー・繊維・風合い・色・ショップのタグの語は、`catalog_describe` で引いてから使う(topic は categories・subcategories・materials・styles・collections・makers・fibers・handFeel・colors・tags)。推測した語で絞らない。

## 2. 条件は 1 つずつ足す

`catalog_search_materials` に、次の順で条件を足していく。最初から全部を入れない。

1. 混率 `fibers`: 例 綿 95% 以上は `{"fiber": "COTTON", "minPercent": 95}`(2 つまで)。
2. 目付 `weightGsm`(g/㎡): oz/yd² は 33.906 を掛け、匁(もんめ)は 4.3056 を掛けて g/㎡ に直す。1 つの数を言われたら前後 10〜15% の幅にする。
3. 幅 `widthCm`(生地の全幅)。
4. 風合い `handFeel`: ストレッチ・ハリと落ち感・光沢・透け・厚みなどの段階。段階の番号は `catalog_describe`(topic は handFeel)で見る。
5. 機能(撥水・UV カット・吸水速乾など): `query` の言葉で探し、`catalog_get_material` の説明・仕様・タグで根拠を確かめる。根拠が説明の文だけの時は、そう伝える。
6. 色 `colors`(white・black など)か `hexColors`(近い色)。ボタン・ファスナーは `size`(例 `15MM`・`80CM`)。

- 結果の `ignoredFilters` に出た条件は効いていない。言い換えるか外して探し直す。
- 並びは既定(relevance)のほか、`recommended`・`popular`(先月よく売れた順)・`newest` がある。売れ筋や新着を聞かれた時は、条件なしで `sort` だけを渡せる。
- 廃番予定の物を避ける時は `plannedDiscontinuation: false`。

## 3. 0 件・少ない時

- 条件を 1 つずつゆるめる: 目付の幅を広げる → 風合いを外す → 色を外す → 混率の下限を下げる → `query` を短い言葉にする。
- どの条件をゆるめたかを、必ず答えに書く。
- 0 件の結果の `codeMatches` は、品番ごとのわけ(ほかの条件で外れた・掲載が終わった・その国では売らない・載っていない)。`relaxed` は、外すと当たる条件と件数。

## 4. 比べる・代わりを探す

- 詳しい中身は `catalog_get_material` に `itemIds` で 10 品まで渡して読む(`remainingItemIds` があれば続きを読む)。
- 2〜5 点は `catalog_compare_materials` で並べ、混率・目付・幅・風合い・単位・注文の決まり・在庫の目安の違いを表にする。
- 廃番予定(`plannedDiscontinuation` が true)・在庫なし・販売の終わった物は、そのことを先に伝え、`catalog_find_similar`(basis は photo・handFeel・related)で代わりを出す。

## 5. 答え方

- 商品ごとに、名前・品番(`code`)・混率・目付・幅と、結果の `url`(ApparelX の商品ページ)を付ける。ApparelX の名を出し、カタログや写真をまとめて写さない。
- 価格・在庫の数は推測で書かない。ログインしていない時は「ApparelX にログインしてつなぐと、御社の単価と在庫が見られます」と伝える。
- ログインしている時は、`catalog_search_as_member`(御社の単価の範囲・買った物で絞れる)・`catalog_get_my_prices`・`catalog_get_availability` を使う。出荷の目安は確定の日ではない。
- お気に入り・買った物・最近見た物・おすすめから探す時は `catalog_get_my_lists`。
- 見本(サンプル帳・サンプルの依頼)が要る時は `catalog_request_samples` で下書きを作り、ApparelX の画面で本人が確定する(この道具だけでは何も送られない)。
- 人の名前・住所・電話番号を検索の言葉に入れない。
