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

## チェックボックスを縦に並べる選択肢(2026-11-18)

- **MUST**: 1 行ずつ選ぶチェックボックスは、行の高さを 44px 以上にする(タップ領域。[accessibility.md](../foundations/accessibility.md))。Figma ではキットの `Checkbox`(`Type=Default`・`Control Placement=Start`)を枠で包み、上下の余白を `spacing/3-5`(14px)、行の間を 0 にする。
- 問いの見出しは `Field / Legend`(`Variant=Legend`)、補足は Legend の説明(`Show Description`)に入れて見出しの近くに置く。同じ画面のほかの問い(コメント欄など)も Legend にそろえる。
- 適用: N3 退会理由([判断](../decisions/2026-11-18-settings-components.md))。

## 選択肢が多いときの選び方(2026-11-20)

- **SHOULD**: 選択肢が多い一覧(国籍・都道府県など)から 1 つを選ぶ欄は、押すと**検索付きの `GYYM/Drawer`** を開く。キットの `Select / Menu`(欄の下に出るメニュー)は、選択肢が少ないとき(時間の 10 分刻みなど)に使う。
- 同じ画面の選ぶ欄は、押したときの動きをそろえる(B3 では国籍と都道府県のどちらも Drawer)。
- 中身と動きは [auth.md](../patterns/auth.md) 4 章「国籍・都道府県の選び方」。
