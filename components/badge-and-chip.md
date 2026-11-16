# Badge・Chip

## Badge

- 種類: primary / bronze / silver / gold / warning(+ 状態表示の success、中立色)
- **MUST**: 小さなラベルの UI はバッジを使う。似た部品を画面ごとに作らない。
- 例: 「SILVER PASS」、評価「★ 4.5」、定期購入の「利用中」「停止中」

### 色の使い分け(2026-11-13 [判断](../decisions/2026-11-13-badge-colors.md))

キットの `Badge` の `Variant` を、バッジが表すものによって選ぶ。

| 表すもの | Variant | 背景 | 文字・アイコン | 例 |
|---|---|---|---|---|
| **フィットネス**のアクティビティ | `Fitness` | `custom/primary-50 dark:input\50`(Primary/50) | `custom/primary-500 dark:foreground`(Primary/500) | マシンジム、ヨガ、ピラティス、スイミング、ダンス、バレエ |
| **ウェルネス**のアクティビティ | `Wellness` | `custom/secondary-100 dark:input\50`(Secondary/100) | `custom/secondary-700 dark:foreground`(Secondary/700) | サウナ、ストレッチ |
| **アクティビティ以外**の属性 | `Outline` | `base/background` + 枠線 `base/border` | 文字 `custom/grey-600 dark:grey-300`(grey/600)、アイコン `base/muted-foreground` | レベル、時間(80 分)、女性専用 |

- **MUST**: フィットネス / ウェルネスの分け方は、検索条件のマスタ(D4 の「フィットネス」「ウェルネス」の一覧)に従う。見た目の印象で決めない(ヨガ・ピラティスはフィットネス、ストレッチはウェルネス)。
- **MUST**: マスタにないもの・どちらにも入らないもの(「その他」、新しく足されたアクティビティなど)は、分類が決まるまで `Outline` にする。
- **MUST: バッジを横に並べるときは、左から次の順にする**(2026-11-15 [判断](../decisions/2026-11-13-badge-colors.md))。
  1. フィットネスのアクティビティ(`Fitness`)
  2. ウェルネスのアクティビティ(`Wellness`)
  3. 分類が決まっていないアクティビティ(「その他」など。`Outline`)
  4. 専用プログラム(「女性専用」など。`Outline`)
  5. 運動レベル(「レベル ③」など。`Outline`)
  6. 時間(「80 分」など。`Outline`)
  - 1・2・4・5 はユーザーの決定。3 と 6 は Claude が提案し、ユーザーが確認した(2026-11-15)。
  - 同じグループの中の順番は、データの順(マスタの順)のまま。
  - 例: D5「ヨガ / ピラティス / ダンス・バレエ / ストレッチ / その他」、D6「ダンス・バレエ / 女性専用 / レベル ③ / 80 分」。
- このルールの対象外(それぞれの決まりのまま):
  - 状態を表すバッジ(「満員」「利用中」「停止中」など)
  - 写真の上に載せる距離のバッジ(`GYYM/FacilityCard`。濃い半透明)
  - 会員ランク(SILVER PASS など)
- ダークモードでは、`Fitness` と `Wellness` は同じ見た目(薄い白の背景・明るい文字)になり、色で分類が分からなくなる(未決。判断記録を参照)。
- 以前(2026-11-09〜11-13)は、検索結果一覧(D1)のプランのバッジだけ、フィットネスを `Default`(緑の塗り・白文字)、ウェルネスを `Secondary`(黄色の塗り)にしていた。主ボタンと同じ緑で目立ちすぎるため、薄い色に変えた。

## Chip

- フィルターの候補を並べる部品。未選択 / 選択中の 2 状態。
- 選び方は場面で変える(詳細は [`../patterns/search-filter.md`](../patterns/search-filter.md)):
  - 複数選べる条件 → 押すたびに選択 / 解除
  - 1 つだけ選ぶもの(日付など)→ 単一選択
- **MUST**: 1 つだけ選んで一覧を絞り込むチップ(D5・D6 のスケジュールの日付など)は、キットの **`Toggle Group`**(`Type=With Spacing`、横並び)に **`Toggle`**(`Variant=Outline`・`Size=sm`、アイコンなし)を並べて作る。選んでいるものは `State=Pressed`(背景 `base/accent`・枠線 `base/primary`・文字とアイコン `base/accent-foreground`。2026-11-16、ユーザーの判断。[判断](../decisions/2026-11-16-date-toggle-group.md))。
  - `Button` は使わない。Button は操作を実行する部品で、選んでいる状態を持たない。選んでいるものを `Default`(緑の塗り)にすると、主ボタン(「予約」など)と見分けがつかなくなる。
