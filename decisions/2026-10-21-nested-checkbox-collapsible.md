# チェックボックス兼アコーディオンは Collapsible で組む(2026-10-21)

- 決定者: shiho-hoshina(依頼)。部品の組み方は Claude が提案
- 影響: [components/selection.md](../components/selection.md)、[figma/library.md](../figma/library.md)
- 対象: Figma ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」の Checkbox と GYYM ページ

## 背景

アクティビティ選択(D4'')のような「分類にチェックを付けられ、開くと配下の項目が出る」行を Luma 版で使う必要が出た。
Luma のキットには、この形の部品も、Checkbox の一部選択(−)の状態もなかった。

## 決めたこと

### 1. Checkbox に `Checked=Indeterminate` を足す

- Luma の `Checkbox` の `Checked` を `No / Yes / Indeterminate` にした(20 バリアント追加)。
- 見た目は `Checked=Yes` と同じで、印だけ minus(Lucide `Minus` など 5 種類のアイコンライブラリそれぞれ)。
- shadcn の `<Checkbox checked="indeterminate">` に当たる。

### 2. 行は Accordion ではなく Collapsible で組む

| Figma | shadcn |
|---|---|
| `GYYM/NestedCheckbox`(Open=No / Yes、`Items` スロット) | `<Collapsible open>` 1 つ |
| `GYYM/NestedCheckbox/Parent`(Checked=No / Indeterminate / Yes × Open=No / Yes) | `<Checkbox>` + `<Label>` + `<CollapsibleTrigger asChild><Button variant="ghost" size="icon"><ChevronDown /></Button></CollapsibleTrigger>` |
| `GYYM/NestedCheckbox/Child`(Checked=No / Yes) | `<CollapsibleContent>` の中の `<Checkbox>` + `<Label>` |

- テキストのプロパティ: `Label`(分類名)、`Count`(「(174)」の形の施設数)、`Show Count`
- 寸法: 親の行 48px(右端の開閉ボタン 44×44)、子の行 44px で 16px 字下げ。
- 区切り線: 各行の下端に Luma の `Separator`(shadcn の `<Separator />`)を置き、`Show Separator` で表示を切り替える。リストの最後の行は `Show Separator` をオフにする(B9: 最後の行の下に線を引かない)。2026-10-21 に、行の枠線から変更。`GYYM/NestedCheckbox` では中の `Parent` を表に出しているので、まとめた部品の上からも切り替えられる。
- 選べない行: `State=Disabled`(Parent は `Checked=No, Open=No` のみ、Child は `Checked=No` のみ)。Checkbox の Disabled + Label の不透明度 50%(shadcn の `disabled` と `peer-disabled:opacity-50`)。親の開閉ボタンは出さない(行の高さは 48px のまま)。施設 0 件の都道府県などに使う(GYYM-263 のエリア検索案で、0 件はグレーで選べない)。2026-10-21 に追加。
- 開くと矢印を 180° 回す(Luma の Accordion と同じ。`rotate-180`)
- 色・余白・文字は既存の変数とテキストスタイル(`spacing/*`、`base/foreground`、`text-sm/leading-normal/normal`)だけを使う。新しい変数は作っていない。

## 理由

- **Accordion は使えない。** shadcn の `AccordionTrigger` は行全体が 1 つのボタンで、中にチェックボックス(これもボタン)を入れると HTML として不正になり、タップの取り合いも起きる。開閉ボタンを分けられる Collapsible なら、[selection.md](../components/selection.md) の「開閉はチェックボックスと分ける」を shadcn の部品のまま実現できる。
- Figma のプロパティ名を shadcn の props(`checked`、`open`)に合わせると、開発に渡すときに読み替えが要らない。
- 一部選択は shadcn の Checkbox が標準で持つ状態なので、GYYM 部品の中で独自に作らず Checkbox 自体に足した。

## 開発への注意

- shadcn の標準の `checkbox.tsx` は、一部選択のときも ✓ の印を出す。`data-[state=indeterminate]` のときに `MinusIcon` を出すよう、部品の側を直す必要がある(予測: 追加する shadcn のバージョンによって書き方が違う可能性がある)。
- 親の `checked` は子の状態から計算する(全部 = `true` / 一部 = `"indeterminate"` / なし = `false`)。親を押すと配下をすべて選択・解除する。
