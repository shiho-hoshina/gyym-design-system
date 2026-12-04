# Components(部品)

部品ごとの「どう見せるか・いつ使うか」。実装のクラス名や属性は書かない(モックアップでの書き方は `gyym-mockup` 側の文書)。

- **MUST(全体のルール)**: **同じ役割の部品は、全画面を通して同じスタイルにする**(2026-11-16、ユーザーの判断)。ある画面だけ見た目を変えたくなったら、その画面で作り変えず、ほかの画面とそろえるか、部品そのものを変えて全画面に当てる。
- **MUST**: キットの `Empty` は**本当に中身がない状態**(0 件・未投稿など)だけに使う。完了・結果・確認・案内の見出しは `Empty` を使わず、本文の先頭に大見出し(`text-xl/leading-normal/bold`)と説明文(`text-sm/leading-normal/normal`・`base/muted-foreground`)を `Stack`(間 8)で左揃えに置く。アイコンは出さない。ただし認証の結果・案内の画面(A2・A6・B4)は、見出しの上にキットの `Empty / Media` のアイコンを置き、中央揃えにする([判断](../decisions/2026-11-25-result-actions-near-text.md))(2026-11-25、ユーザーの判断。[判断](../decisions/2026-11-25-empty-only-for-empty-state.md))。
  - **揃え方**: 画面のほかの中身が左揃えなら、結果の見出しも左揃え(E3・E5・M6)。見出し・説明文・ボタンだけの画面は中央揃え(A2・A6・B4)。ほかの中身に倣うほうが読みやすいため(2026-11-25、ユーザーの判断。[判断](../decisions/2026-11-25-result-actions-near-text.md))。
  - 画面ごとに違う見た目を足すと、アプリ全体がごちゃごちゃして見えるため。
  - 例: カルーセルの位置の印は、D1 の店舗カードと D5 の詳細画面で同じ点(`GYYM/CarouselIndicator`)。
- 見た目は shadcn/ui の形を基準にする([`../figma/library.md`](../figma/library.md))。
- Flutter での対応は [_mapping.md](_mapping.md)。

| ファイル | 内容 | 状態 |
|---|---|---|
| [button.md](button.md) | ボタンの種類と使い分け | 初稿(モックで運用済み) |
| [card-and-list.md](card-and-list.md) | Item・Card・Field の使い分けとスタイル、区切り線。**部品に迷ったら 0-1 の「2 つの問い」**(押すと何が起きるか → 部品、情報の多さ → 中の組み方) | 2026-11-16 に使い分けとスタイルを決めた。2026-11-18 に 2 つの問いを足した |
| [badge-and-chip.md](badge-and-chip.md) | バッジ、チップ | 初稿(モックで運用済み) |
| [selection.md](selection.md) | 分類と配下を選ぶチェックボックス | 初稿(D4'' で決定) |

移行元: `gyym-mockup/design-system/components.md`、`rules.md` の B8・B9・C 章・G3
