# Item・Card の中のタイトルのスタイルを決める(2026-11-27)

- 決定者: ユーザー(Claude の定義案に、3 点の指示を足して「この案で進めて」)
- 影響: [foundations/typography.md](../foundations/typography.md) 4-4、[figma/library.md](../figma/library.md)
- 関連: [見出しとラベル](2026-11-27-heading-styles.md)

## 決めたこと

- 1 件に主役のタイトルは 1 つ、ほかは補足(text-xs・muted)。段は「タイトル(大)text-base bold / タイトル text-sm bold / メニューの行 text-sm normal / 補足 text-xs normal muted / 数字の強調 text-lg bold」。詳しくは typography.md 4-4。
- タイトル(大)は「写真付きで画面幅いっぱいのカード・行」。E7 の予約一覧も当てはまる(ユーザーの確認)。
- H1 のユーザー名は、マイページの見出しの役割として h1(`text-xl/leading-normal/bold`)にする(ユーザーの指示)。
- D6-6 の時刻・価格が小さかったのは理由がないので、定義に合わせる(ユーザーの指示)。

## 理由

- 施設名が text-sm / text-base、プログラム名が text-base bold / text-sm bold / text-sm normal / text-xs と、同じ役割の文字がばらついていた。E の予約内容は施設名とプログラム名の両方が太字で、主役が分からなかった。

## Figma で直したもの(2026-11-27)

- ライブラリ: `GYYM/FacilityCard`(Activity・LastVisit・StationText・PointsText)、`GYYM/ShopCard`(ReviewCount・AccessText)、`GYYM/PlanItem`(Meta・Remaining)の補足を `leading-none` → `leading-normal`(PlanItem の Meta は text-sm のまま)。`GYYM/PlanChoice` のプラン名を text-lg → text-base bold。FacilityCard は高さ 254 → 262、PlanItem(Ticket)は 182 → 188、PlanChoice は 118 → 114 になった。**公開と画面での更新はユーザーが行う**。
- E1-1〜E1-4・E3・E4-1〜E4-3・E5-1〜E5-5 の予約内容の施設名(と講師): text-sm bold → text-xs normal・`base/muted-foreground`。
- E7-1・E7-2 の行のプログラム名(12 行): text-sm bold → text-base bold。
- G1・G2・G3・G4-2 のレビュー対象のプログラム名: text-sm normal → text-base bold。
- J1・J3・J4 の端末名: text-sm normal → text-sm bold。
- H1 のユーザー名: text-lg bold → text-xl bold。
- D6-6 のスケジュールの時刻・価格: text-sm bold → text-lg bold。

## 残り

- [x] ユーザーがライブラリを公開し、画面ファイルで部品を更新した。C1〜C2-3 の FacilityCard、D1 の ShopCard、I11・I11' の PlanChoice が新しいスタイルになっていることを確かめた(2026-11-27)。
- [x] 集計の行数の上限で見えなかった画面を確かめた(2026-11-27)。
  - F1 お気に入りの一覧: 写真付き・幅いっぱいで、施設名はもともと text-base bold。そのまま。
  - L1・L2 ランキング(写真付き・幅いっぱい): タイトル text-sm normal → text-base bold。
  - L3 ランキング(頭文字のアバター、写真なし): タイトル text-sm normal → text-sm bold。頭文字のアバターは「写真」に数えない。
