# アイコン・ステータスバー・タブを全画面でそろえる(2026-11-10)

- 決定者: shiho-hoshina。意味ごとにどの HugeIcons を当てるかと、お気に入りの直し方は Claude が提案
- 影響: [foundations/icon.md](../foundations/icon.md)、[patterns/navigation.md](../patterns/navigation.md)、[figma/library.md](../figma/library.md)、[platform/native-app/ios/native-feel-checklist.md](../platform/native-app/ios/native-feel-checklist.md)(C-1・C-7)、[patterns/home.md](../patterns/home.md)
- 覆す判断: [2026-06-29 の判断](2026-06-29-ios-native-feel.md)の「画面内の切り替えは iOS のセグメントコントロールにする」
- 対象: 画面ファイル「Native APP ‐ Renewal」の A〜N(TOP・検索は先に対応済み)、ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」

## 決めたこと

1. **アイコンは HugeIcons に統一する。** 同じ意味には同じアイコンを使う。対応表は [icon.md](../foundations/icon.md) 2 章。HugeIcons にない形だけ `GYYM/Icon/*` を作る。
2. **ステータスバーは全画面で Brand。** スクロールしてヘッダーが白背景(`GYYM/AppBar` の `Scroll=Scrolled`)になったときだけ `Background=Default` にする。
3. **ボトムタブの選択中のタブは、アイコンとラベルの両方を `base/primary` にする。**
4. **画面内タブは `Tabs` の `Variant=Line`。左右の余白は 0 で、画面の幅いっぱいに置く。** 今のところ例外はない。
5. **お気に入りはどの画面でも `GYYM/FavoriteButton` を置く。** ハートのアイコンを直接置かない(TOP にそろえる)。

## 理由

- HTML モックから Figma に取り込んだ画面に、手描きの SVG アイコン、白いステータスバー、グレーのタブのアイコン、角丸の囲みのタブ、ピンクのハートなど、TOP と違う見た目が残っていた。新しい画面を作るときの基準をはっきりさせ、誰が作っても同じ画面になるようにする([部品にするルール](2026-10-29-componentize-all-ui.md)と同じ考え方)。
- 画面内タブは TOP・検索で使っている Line にそろえる(ユーザーの判断)。iOS の HIG(セグメントコントロール)からは外れる。

## Figma で直したところ

- アイコン: 手描きの SVG 100 個(31 種類)を HugeIcons に差し替えた。色は元の変数のまま。
  - 枠に対して絵が小さかったものは、絵の大きさに合わせてサイズを直した(B1 の砂時計 80px など)。
  - N4 の退会前の注意(赤い丸に白いチェック)は、赤い線の `checkmark-circle-02` にした。
- ステータスバー: 64 画面すべて Brand(白だったのは H1・I6)。スクロール時の仕様は `GYYM/StatusBar` の説明欄にも書いた。
- ボトムタブ: E3・E7・F1・F2・H1 で、選択中のタブのアイコンの色の上書きを外した。
- 画面内タブ: E7・F1・F2・I1・I2・L1・L3・D5・D6 を `Tabs` Line・全幅にした。D6 は本文の枠をタブの前後に分けた。
- お気に入り: F1 のピンクのハート 5 つを `GYYM/FavoriteButton`(Favorited=On)に差し替えた。
- TOP(C2 予約なし)の空の状態: Lucide の CalendarX2 を `calendar-remove-02` に差し替えた(同日、ユーザーの依頼)。History は今の画面になかった。
- ライブラリ: `GYYM/StatusBar` と `GYYM/AppBar` の中の Lucide を HugeIcons に差し替え、公開して画面ファイルに反映した。

## 残っていること

- HTML モック(`gyym-mockup`)には反映していない。
