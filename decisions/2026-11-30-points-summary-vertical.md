# I4・I6・I13・I14 の金額・ポイントのまとめを、項目名の下に値を置く行にする(2026-11-30)

- 決定者: ユーザーの指示と判断(「I4・I6・I13・I14 の Item を D5-5 のスタイルに合わせる」)。合計の行の見せ方は Claude の判断にユーザーが同意(同日)
- 影響: [components/card-and-list.md](../components/card-and-list.md) 0-3、[patterns/points-and-receipts.md](../patterns/points-and-receipts.md)
- 関連: [D5-5 の項目名と値を H2 にそろえる](2026-11-30-d5-5-label-value.md)、[項目名と値の行は Item xs](2026-11-17-reservation-item-rows.md)

## 決めたこと

- 値が長くなりうる項目名と値の行は、左右に並べず、項目名の下に値を置く(D5-5・H2 と同じ組み方)。
- 合計の行(I4「お支払い金額」、I6「残高合計」)は、値だけ `text-sm/leading-normal/bold`。項目名はほかの行と同じ `text-xs`・muted。

## 理由

- 値の文字数が長くなる可能性がある行は、左右に並べると値が改行され、読みにくくなる(ユーザーの判断)。
- 合計の行: 縦並びでは行の間に Separator が入るので、項目名まで太字にしなくても見分けられる。項目名だけ見た目を変えると、ほかの行とそろわなくなる(Claude の判断。ユーザーが「このままでよい」と同意)。

## Figma で直したもの

- I4 購入 prepare・I6 購入完了・I13 サブスク申込・I14 サブスク再開の `Rows` の中の 14 行:
  - `Item` を `Size=xs` → `default` にした。上下の余白は D5-5 と同じ `spacing/3-5`(14)、左右は `spacing/0`。
  - 値を `ItemActions` から `ItemContent` に移し、項目名の下に置いた(間隔 4)。空になった `ItemActions` は消した。
  - 項目名 `text-sm`・muted → `text-xs/leading-normal/normal`・`base/muted-foreground`。値は `text-sm/leading-normal/normal`・`base/foreground`(合計の行は bold)。
  - 行の間に `Separator` を入れた(最後の行の下には入れない)。

## 気づいたこと(作業の手順)

- キットの `Item` の Size を変えると、スロットの中の枠が作り直されて ID が変わる。中の枠は Size を変えたあとに探し直す。
- `xs` のときの余白の変数(上下 4)は上書きとして残るので、Size を変えたあとに余白の変数をつなぎ直す。

## 残り

- [ ] I7'(発行対象)・I15(失効する内訳)は左右に並べる行のまま。値が長くなりうるなら、同じく縦並びにするかを決める。
