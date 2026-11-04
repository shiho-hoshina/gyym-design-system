# 分類と配下を選ぶ UI

- 決定: D4''(検索フィルタのアクティビティ選択)の改修で決定。移行元: `gyym-mockup/design-system/rules.md` の G3

## ルール

- **SHOULD**: 親(分類)のチェックボックスは **未選択 / 一部選択(−)/ 全選択(✓)の 3 状態**にする。
- 親を押すと、配下をすべて選択する。
- **開閉はチェックボックスと分け**、行の右端のアイコンに割り当てる。タップ領域は 44×44。

## 理由

- 閉じた状態でも、配下が選ばれているかどうかが分かるため。
- 分類名をタップしたときに誤って開閉するのを防ぐため。

## Figma の部品

- Luma 版(現行): `GYYM/NestedCheckbox`・`GYYM/NestedCheckbox/Parent`・`GYYM/NestedCheckbox/Child`。shadcn では Collapsible + Checkbox で組む(Accordion は使わない)。詳細は [2026-10-21 の判断](../decisions/2026-10-21-nested-checkbox-collapsible.md)
- Vega 版: `GYYM/ActivityGroupRow`(開閉 × 選択状態)、`GYYM/ActivityOptionRow`、`GYYM/ActivityThumb`([`../figma/library.md`](../figma/library.md))
