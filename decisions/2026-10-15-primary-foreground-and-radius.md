# primary の上の文字色と角丸の段階を Figma の値に揃える(2026-10-15)

- 決定者: shiho-hoshina
- 影響: [foundations/color.md](../foundations/color.md)、[foundations/accessibility.md](../foundations/accessibility.md)、[foundations/shape-and-elevation.md](../foundations/shape-and-elevation.md)
- 覆す判断: [2026-09-30 色の基準](2026-09-30-color-palette.md) の「primary の上は `#022B2B`」、[2026-09-30 shadcn に寄せる](2026-09-30-shadcn-direction.md) の「角丸は 4 / 8 / 16 / 100」

## 背景

フェーズ2の移行で、文書ごとに値が食い違っていることが分かった。2026-10-15 に Figma の現在の値を読み取って確認した。

| 項目 | Figma の現在の値 | それ以外の文書 |
|---|---|---|
| primary の上の文字色 | 白 `#FFFFFF`(`3. Mode/base/primary-foreground` → `0. GYYM/grey/0`) | モックの rules.md A7・style.css・figma-library.md は `#022B2B`、DESIGN.md は `#005C4D` |
| 角丸 | xs 2 / sm 6 / md 8 / lg 10 / xl 14 / 2xl 18 / 3xl 22 / 4xl 26 / full 9999(shadcn キットの標準) | rules.md G4・DESIGN.md は 0 / 4 / 8 / 16 / 100、モックの style.css は 2 / 4 / 8 / 12 / 16 / 24 / 9999 |

## 決めたこと

1. **primary の上の文字・アイコンは白**(Figma の現在の値)。
   - コントラストは 2.07 で、WCAG AA(本文 4.5、大きい文字・UI 部品 3)を満たさない。**アクセシビリティの基準の例外**として扱う([accessibility.md](../foundations/accessibility.md))。
2. **角丸は Figma の値(shadcn キットの標準)を正**とする。4 / 8 / 16 / 100 の決定は取り消す。

## 理由

- 正は Figma と決めたため(2026-10-15 の整理方針)。

## 残ること

- [ ] モックアップの `#022B2B`(on-primary)と角丸の値を Figma に合わせる(フェーズ3・4)。
- [ ] Figma の変数 `0. GYYM/brand/primary-dark` の説明に「primary-foreground / on-primary(コントラスト 7.35)」と古い用途が残っている。説明を直す。
- [ ] 白文字の例外を、どの場面まで許すか(例: ボタンのラベルだけにするか)。
