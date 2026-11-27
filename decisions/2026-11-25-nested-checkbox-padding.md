# GYYM/NestedCheckbox の左右の余白を 0 にする(2026-11-25)

- 決定者: ユーザー
- 対象: ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」の `GYYM/NestedCheckbox/Parent`(7 種類)・`GYYM/NestedCheckbox/Child`(3 種類)。画面は D4 エリア検索・D4-2 アクティビティ検索・D4-6・D4-8

## 決めたこと

- キットの `Item` の左右の余白を 0 にした(2026-11-24)のに合わせて、`GYYM/NestedCheckbox` の行の左右の余白も 0 にする。画面の端からの 16px は、画面側の一覧を入れる枠(`Main` と同じ役割)が持つ([layout.md](../foundations/layout.md) 3-3)。
  - `Parent`: 左 16・右 2 → 左右 0。開閉の矢印の枠(幅 44 のタップ領域)の中で矢印を右寄せにし、矢印の右端を行の右端にそろえた(Claude の判断。それまでは右の余白 2 + 枠の中の中央寄せで、画面の右端から 16 に見せていた)。
  - `Child`: 左 32・右 16 → 左 16(`spacing/4`。親のチェックからの字下げ)・右 0。
  - 行の下の Separator は部品の幅いっぱいのまま。画面で左右 16 の内側に置くので、16〜359px になる。
- 画面側: D4 エリア検索などの `Checkbox Group`(一覧)に左右 16 を持たせる。Tabs は画面幅いっぱいのまま([library.md](../figma/library.md) 8 章の Tabs の例外)。ライブラリを公開して画面ファイルで更新を受け入れたあとに当てる(先に当てると 16 + 16 になる)。

## 理由

- ユーザーの指示。D4 エリア検索の一覧の区切り線と矢印が画面の端まで来ていて、ほかの画面(左右 16)とそろっていなかったため。部品の余白を画面で上書きしないルールのため、部品を直す。

## 影響する文書

- [figma/library.md](../figma/library.md)(GYYM 部品の表)
- [components/selection.md](../components/selection.md)
