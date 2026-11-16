# スケジュールの日付の切り替えを Button から Toggle Group にする(2026-11-16)

- 決定者: shiho-hoshina(「機能は絞り込みに近いので、Button は正しい部品か」という問いに、Claude が Toggle Group を提案し、ユーザーが決めた)
- 影響: [components/badge-and-chip.md](../components/badge-and-chip.md) の Chip、[patterns/reservation.md](../patterns/reservation.md) 2 章
- 対象: D5-3、D6、D6-2、D6-6 のスケジュールの日付の行(`Dates`)

## 決めたこと

- 日付の切り替えは、キットの `Toggle Group`(`Type=With Spacing`)に `Toggle`(`Outline`・`sm`、アイコンなし)を並べる。選んでいる日は `State=Pressed`。
- 以前は `Button`(選んでいる日は `Default` の緑の塗り、ほかは `Outline`)だった。
- 日付の行(`Dates`)は今までどおり横にはみ出したら隠れる(横スクロール)。Toggle Group はその中に置く。

## 理由

- Button は操作を実行する部品で、「選んでいる」状態を持たない。日付は 1 つを選んで同じ一覧を絞り込むもので、選んだ状態が残る。
- 選んでいる日を緑の塗りにすると、同じ画面の「予約」ボタン(主ボタン)と強さが同じになり、押すべきところがぼやける。
- Tabs は中身の画面を切り替える部品で、D5・D6 では画面内のタブに使っている。日付は同じ一覧を絞り込むだけなので Toggle Group にした。

## 残っていること

- [x] キットの `Toggle` の `Pressed` は、薄いグレーの背景・グレーの文字で、選んでいる日が分かりにくかった(D5-3 のスクリーンショットで確認)→ 同日、ユーザーの判断で強めた。ライブラリの `Toggle` の `State=Pressed`(Default / Outline × 3 サイズの 6 つ)を、背景 `base/accent`、枠線 `base/primary`、文字とアイコン `base/accent-foreground` にした(色の組み合わせは Claude が決めた)。
  - Light は薄い緑の背景・緑の枠・緑の文字、Dark は grey/600 の背景・緑の枠・白に近い文字。どちらもライブラリで並べて確認した。
  - アイコンは、塗りの上なので文字と同じ色(`base/accent-foreground`)にした([icon.md](../foundations/icon.md))。
  - Toggle を使う全画面がこの見た目になる。
  - [x] ライブラリを公開し、画面(D5-3・D6・D6-2・D6-6)の日付が新しい見た目になったことを確認した(同日)。「すべて更新」で反映され、差し替えは不要だった。
- [ ] Toggle の文字は 12px で、以前の Button(sm)より小さい。
- [ ] 元の `D5 施設詳細`・`D6 プログラム詳細`(以前の版のアートボード)は変えていない。
- [ ] HTML モックには反映していない。
