---
name: reorder-and-status
description: ApparelX 国内版で、自分の注文の状況・出荷・追跡の番号・書類の場所を確かめる時や、前の注文と同じ資材を再注文する時に使う。Use when an ApparelX Japan member asks about their own orders, shipments, tracking numbers or order documents, or wants to reorder materials from a past order.
---

# 再注文と状況(ApparelX 国内版)

注文の履歴の道具は、つなぐ時の同意の画面で「注文の履歴と状況(出荷・追跡・書類の場所)も読む」のチェックを残した会員だけ使える。断られた時(注文の履歴の範囲が無い)は、AI のアプリから ApparelX につなぎ直し、同意の画面でそのチェックを残すよう案内する。日本語で答える時は `language: "ja"` を付ける。

## 状況を見る

- `order_list`: 自分の注文を新しい順に。`status` は open(まだ出荷が済んでいない)・shipped(出荷済み・一部出荷)・all。注文日の範囲と言葉(品番・ブランド名・商品のコードや名前)で絞れる。
- `order_get`: 1 つの注文の状態・金額・支払い方法・明細・出荷(運送会社・追跡の番号・追跡のページ)と、書類(注文の明細・納品書や請求書・領収書)を印刷する ApparelX のページ。
- `order_changes`: ある時刻(`since`)の後に変わった注文だけ(新しい注文・状況・出荷予定日・出荷・追跡の番号・取り消し)。毎日の確かめや「何か変わった?」に使い、次は前の結果の `nextSince` から聞く。変化が無ければ、無いと短く伝える。
- 出荷の目安は確定の日ではないと書き添える。
- 会社のほかの人の注文・届け先の住所・電話番号・メールアドレスは返らない。聞かれたら、そう伝える。

## 再注文する

1. `order_list` と `order_get` で、どの注文のどの明細かを本人と決める(`detailId`)。
2. `cart_add_from_order` で、全部か選んだ明細を AI のバッグに入れる。単価・在庫は今日のもので確かめ直される(前の単価のままではない)。
3. 後は「バッグから注文まで」と同じ: `cart_get_bag` で中身を見せ、`cart_estimate_total` で合計、`order_prepare` で確定の画面の URL を渡す。

## よく買う物・最近見た物

- `catalog_get_my_lists` の purchased(買った物)・recent(最近見た物)・favorites(お気に入り)・recommended(おすすめ)。
