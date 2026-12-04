# お気に入りボタンは GYYM 独自の部品をやめ、キットの Button を使う(2026-11-13)

- 決定者: shiho-hoshina
- 影響: [foundations/icon.md](../foundations/icon.md)(お気に入りのハート)、[figma/library.md](../figma/library.md)、[patterns/feedback.md](../patterns/feedback.md)、[patterns/search-filter.md](../patterns/search-filter.md)
- 対象: Figma ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」、画面ファイル「Native APP ‐ Renewal」

## 決めたこと

1. `GYYM/FavoriteButton` を廃止する。お気に入りボタンは、キットの Button(`Variant=Outline`・`Size=icon-sm`)の中のアイコンを差し替えて作る。
2. GYYM 独自の部品として残すのは、塗りのハートのアイコン `GYYM/Icon/favourite-filled` だけ。
3. 色は今までと同じ。OFF は線のハート `favourite` を `base/muted-foreground`、ON は `GYYM/Icon/favourite-filled` を `base/primary`。
   - Button Outline のアイコンは初めから `base/primary` なので、OFF のときは色を上書きする。「画面で部品のアイコンの色を上書きしない」の例外にした。

## 理由

- `GYYM/FavoriteButton` と Button の違いはアイコンだけで、部品が重なっていた。部品をできるだけ減らすため。

## Figma で直したところ

- ライブラリ: `GYYM/FacilityCard`・`GYYM/ShopCard` の中の `GYYM/FavoriteButton` を、同じ見た目の Button(Outline・icon-sm)に置き換えた。`GYYM/FacilityCard` の `Show Favorite` は新しい Button の表示につなぎ直した。`GYYM/FavoriteButton` は削除し、見本は「お気に入りボタン 見本（Luma Button）」に名前を変えた。**公開(Publish)はまだ**。
- 画面ファイル: 画面に直接置いていた 6 個(D5 施設詳細 1、F1 お気に入り施設 5)を Button に置き換えた。
- カードの中のもの(C ページの `GYYM/FacilityCard`・`GYYM/ShopCard`)は、ライブラリを公開して画面ファイルで更新すると置き換わる。そのとき ON にしていた 4 枚(TOP の C2_予約あり_v2・C2_予約なし_v2 の「ティップネス駒沢大学24hours」「ホットヨガスタジオ LAVA 銀座本店」)は OFF に戻るので、ON に付け直す。
