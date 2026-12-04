# レビューの評価の行を Item で組み、年代・日付を右揃えにする(2026-11-25)

- 決定者: ユーザー
- 対象: Figma「Native APP ‐ Renewal」の G2 レビュー詳細_v2、G2 施設レビュー一覧_v2

## 決めたこと

1. **G2 レビュー詳細の評価の行(総合評価・プログラム内容など 5 行)を、キットの `Item`(`Variant=Default`・`Size=default`)にする**(ユーザーの指示)。それまでは GYYM 独自の枠 `Rating Row`(左右 16px の余白付き)だった。
   - 行の中は、コードの部品に合わせて **左の `ItemContent` に項目名、右の `ItemActions` に星と点数**(`<Item><ItemContent>項目名</ItemContent><ItemActions>星・点数</ItemActions></Item>`)。
   - キットの `Item / Actions` はボタンか文字だけを入れる部品で星を入れられないため、`ItemActions` は Item のスロットの中に置く普通の枠(横並び・間 8px `spacing/2`・上下中央)にした(Claude の判断)。
   - [card-and-list.md](../components/card-and-list.md) の「項目名と値を左右に並べる行」(`xs`・区切り線なし・項目名は muted)には**合わせない**。値が星なので、E1 の講師・残席などの情報の行とは別の役割と見る(ユーザーの判断)。見た目(行の高さ 48、行の間の Separator、項目名の色 `base/foreground`)はそのまま。合わせたのは組み方(`ItemContent` / `ItemActions`)だけ。
   - 行の左右の余白は 0(画面の端からの 16px は `Main` が持つ。[layout.md](../foundations/layout.md) 3-3)。行と Separator を包む枠は `List`。
2. **G2 施設レビュー一覧の各レビューの年代・日付(「30代後半・2026/07/06」)を右揃えにする**(ユーザーの指示)。星・点数の行(`Meta`)の中で、文字を幅いっぱい(Fill)にして右揃えにした。星と点数は左のまま。

## レイヤーの枠について

- `ItemContent` は中身が文字 1 つだが、コードの `<ItemContent>` に当たる部品の中の役割の枠なので残す([library.md](../figma/library.md) 8 章の「文字を包むだけの枠は作らない」の例外)。

## 理由

- ユーザーの指示(2026-11-25)。同じ役割の行はキットの Item でそろえ、コードの部品と対応させるため。

## 影響する文書

- [components/card-and-list.md](../components/card-and-list.md)
- [figma/library.md](../figma/library.md) 8 章
