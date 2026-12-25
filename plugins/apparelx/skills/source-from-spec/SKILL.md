---
name: source-from-spec
description: 服の仕様書・指示書・用尺表(文・表・画像)から、表地・裏地・芯地・ボタン・ファスナー・テープなど部位ごとの資材を ApparelX 国内版で探し、比べ、必要な量を出して 1 つの AI のバッグかリンクにまとめる時に使う。Use when turning a garment spec sheet or tech pack into a list of materials sourced from ApparelX Japan, part by part, with quantities, collected into one AI bag or an add-to-bag link.
---

# 仕様書から資材をそろえる(ApparelX 国内版)

本人が渡した仕様書(文・表・画像)から、部位ごとに ApparelX の資材を選んでまとめる。探し方は「資材の探し方」、バッグと注文は「バッグから注文まで」に従う。日本語で答える時は `language: "ja"` を付ける。

## 1. 部位の一覧を作る

- 仕様書から部位を抜き出す: 表地・裏地・芯地・袋布・ボタン・ファスナー・ホック・スナップ・テープ・ゴム・糸・肩パッドなど。
- 部位ごとに、書いてある条件(混率・目付・幅・色・サイズ・数・用尺)を表にする。書いていない条件は空のままにし、推測で埋めない。足りない所は本人に聞く。

## 2. 部位ごとに候補を出す

- 仕様書に品番か品名が書いてある行は、先に `catalog_match_lines` に 20 行ずつ渡す(`ref` に仕様書の行の番号を入れる)。1 つに決まらない行は候補を見せて本人に選んでもらい、掲載が終わった物は代わりを出す。品番の無い部位だけを、下のように探す。
- 部位を分類に当てる(表地 `FABRIC`・裏地 `LINING`・芯地 `INTERLINING`・袋布 `SLEEK`・ボタン `BUTTONS`・ファスナー `FASTNERS`・テープ `TAPECORD`・ゴム `GOMME`・ホック `HOOKS`・糸 `SEWINGTHREADS`・肩パッド `SHOULDERPADS` など)。
- `catalog_search_materials` で 2〜3 点ずつ候補を出し、`catalog_compare_materials` で比べる。廃番予定の物は避けるか、そう書く。
- 色を合わせる時は、表地の色に近い `hexColors` で裏地・ファスナー・糸を探す。

## 3. 量を出す

- 必要な量 = 1 着の用尺 × 枚数 × (1 + ロスの割合)。ロスの割合は本人に聞く(決まっていなければ聞いてから入れる)。
- `catalog_get_buying_options` の数量の決まり(単位・最小・刻み・上限)に合わせて切り上げ、切り上げた分を書く。`items` で 10 行までまとめて確かめられる。

## 4. まとめる

- 部位・品名・品番・色・数量・単位・商品ページの URL(会員なら単価と小計)を 1 つの表にする。
- 会員がつないでいる時は、本人が確かめた後に `cart_add_items` で 1 つの AI のバッグに入れ(`newBag: true` で仕様書ごとのバッグにできる)、`order_prepare` で確定の画面の URL を渡す。
- つないでいない時は `cart_make_link` で、まとめて入れるリンクを作る(20 行まで)。
- 見本で確かめたい部位は `catalog_request_samples` で見本の依頼の下書きにする。
