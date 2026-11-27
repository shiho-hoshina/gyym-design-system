# 選んでいる部品の枠線を Primary/300 にする(2026-11-27)

- 決定者: ユーザー(ライブラリで変更・公開)
- 影響: [components/card-and-list.md](../components/card-and-list.md)「Field の選べるカード」、[components/badge-and-chip.md](../components/badge-and-chip.md) の Toggle、[figma/library.md](../figma/library.md) の `GYYM/PlanChoice`

## 決めたこと

選んでいる状態の枠線を、次の部品で `base/tooltip-border`(同日 `custom/primary-300 dark:primary-400` に改名。Light: Primary/300、Dark: Primary/400。太さ 1px)にした。

| 部品 | 変える前 |
|---|---|
| キットの `RadioButton` の `Type=Box`・`Active=On`(Default・Disabled・Focus、Start・End。Invalid は `base/destructive` のまま) | `base/border` |
| `GYYM/PlanChoice` の `Active=On` | `base/primary` 2px |
| キットの `Toggle` の `Outline`・`State=Pressed` | `base/primary`(2026-11-16〜) |

## 理由

- 選んでいる部品をもっと目立たせるため(Box の On は枠線が `base/border` のままで、選んだカードが分かりにくかった)。
- `base/primary`(primary/400)は濃すぎるので、1 段薄い色にした。

## 確認

- 2026-11-27、公開・更新のあとに画面ファイルの I・B・H・D を確認した。部品の元はすべて `base/tooltip-border`(今の `custom/primary-300 dark:primary-400`)になっていた(Box の On: I3-1・I3-2・I4・I13・I14・B2・B3-2・B3-4・H3、PlanChoice: I11、Toggle: I2・B2・D1・D6・D6-2・D6-6)。
- D5-3 の Toggle 1 個だけ、画面側で枠線が `base/primary` に上書きされていた。同日、部品と同じ変数につなぎ直した(ユーザーの指示)。

## 残り

- [x] D5-3 の Toggle の枠線の上書きを外す(2026-11-27)。
- [x] 変数の名前を `custom/primary-300 dark:primary-400` に変えた(2026-11-27、ユーザーの判断。下の「名前について」)。
- [x] ライブラリの公開(ユーザー)と、画面ファイルでの更新(2026-11-27)。画面ファイルの C・B・D・H・I で、選んでいる部品の枠線が新しい名前、TabBar の枠線が `custom/grey-100 dark:border` になっていることを確かめた。D5-3 の Toggle は、画面ファイルに読み込まれた古い名前の変数の写しにつながっていたので、部品の元と同じ変数につなぎ直した。
- [x] 前の Toggle Pressed 用の `custom/primary-400 dark:input` は削除せず残す(2026-11-27、ユーザーの判断)。2026-11-27 の確認では、ライブラリの Toggle・Toggle Group・GYYM ページの部品、ほかの変数の参照、画面ファイルの C・B・D・H・I のどこにも使われていなかった(ほかのページは未確認)。

## 名前について

- `base/tooltip-border`(コード `var(--tooltip-border)`)は shadcn の標準の変数ではない(shadcn の標準は `border`・`input`・`ring` など)。名前が Tooltip の役割を表すので、ラジオ・Toggle に使うと、開発で「Tooltip の色をなぜ使うのか」と迷わせる。
- 2026-10-18 の[変数の名前の決め方](2026-10-18-variable-naming-and-code-syntax.md)では、役割の名前を付けず `custom/<ライト> dark:<ダーク>` にする。この決め方に合わせるなら `custom/primary-300 dark:primary-400`(コード `primary-300 dark:primary-400`)になる。

### 変えたこと(2026-11-27、ユーザーの判断)

- 変数の名前を `base/tooltip-border` から `custom/primary-300 dark:primary-400` に変えた。コード用の設定は `var(--tooltip-border)` から `primary-300 dark:primary-400` に、説明は「用途：選んでいる部品の枠線(RadioButton Box の Active=On、GYYM/PlanChoice の Active=On、Toggle Outline の Pressed)、Tooltip の枠線」にした。
- 同じ変数の名前を変えただけなので、部品のつながり(Tooltip を含む)はそのまま。中身は `2. Theme` の `colors/tooltip-border-light`(Primary/300)・`colors/tooltip-border-dark`(Primary/400)を指したまま(内部用の色なので名前は変えていない)。
