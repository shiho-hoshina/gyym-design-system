# TOP(C2)の予約なしの Empty は簡単な形のままにする(2026-12-01)

- 決定者: ユーザー
- 画面: Figma「C. TOP」の `C2-2`(予約なし)

## 決めたこと

- TOP の予約中の空状態は、キットの `Empty` の `Empty / Media`(薄い緑の背景)を使わず、`Empty Header` にアイコン(HugeIcons `calendar-remove-02`、32px、`base/primary`)と説明文だけを置く今の形のままにする。
- お気に入り(F1-2・F2-2)など、画面の主役が空状態になる画面の `Empty`(`Empty / Media` + 見出し + ボタン)とは、そろえない。

## 理由

- TOP はほかに出す要素が多いので、空状態は目立たせず簡単に見せる。画面の目的を優先し、部品の見た目はそろえない。

## 影響する文書

- [patterns/home.md](../patterns/home.md)(空状態)
- [2026-11-30-favorites-empty.md](2026-11-30-favorites-empty.md)(未決を閉じた)
