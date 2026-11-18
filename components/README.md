# Components(部品)

部品ごとの「どう見せるか・いつ使うか」。実装のクラス名や属性は書かない(モックアップでの書き方は `gyym-mockup` 側の文書)。

- **MUST(全体のルール)**: **同じ役割の部品は、全画面を通して同じスタイルにする**(2026-11-16、ユーザーの判断)。ある画面だけ見た目を変えたくなったら、その画面で作り変えず、ほかの画面とそろえるか、部品そのものを変えて全画面に当てる。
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
