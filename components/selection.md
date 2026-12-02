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

## Drawer の閉じ方(2026-12-02)

- **MUST**: `GYYM/Drawer` は、暗い背景を押す・上部(ハンドル・見出し)を下へスワイプする、のどちらでも閉じられる。スワイプはシートが指についてきて、高さの 1/4 以上か速く引いたときに閉じ、足りなければ元に戻る(しきい値はモックの判断。[判断](../decisions/2026-12-02-mock-review-a-to-d.md))。

## Drawer の高さ(2026-11-25)

- **MUST**: `GYYM/Drawer` の高さは使い方で 2 種類にする([判断](../decisions/2026-11-25-drawer-height.md))。
  - 検索条件の Drawer(D4): 画面の上から 24px まで。中身の量で変えない。
  - 1 つを選ぶ Drawer(B3 の国籍・都道府県、E4-2 の日時): 中身の量に合わせる。上端は画面の上から 120px より下(高さ 812 の画面で 692px まで)。
- **MUST**: 上限で止めたときは、上の部分(ハンドル・タイトル・検索欄・日付の行)を止めておき、その下の一覧だけを Drawer の中でスクロールする。
- 検索欄のある Drawer(B3 の国籍・都道府県)は、開いたときの高さ(上限)のまま、検索で一覧が短くなっても・0 件になっても高さを変えない(Figma の B3-6・B3-7 がこの形。打つたびに上端が動かないようにするため)。2026-12-01、HTML モックへの反映で Figma に合わせて書き足した。
