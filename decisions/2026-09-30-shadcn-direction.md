# 部品の見た目は shadcn に寄せる(2026-09-30)

- 決定者: 記載なし
- 移行元: モックアップの rules.md G1・G2・G4、ios-review-updates.md 1410〜1420 行目
- 影響: [figma/library.md](../figma/library.md)、[foundations/typography.md](../foundations/typography.md)、[foundations/shape-and-elevation.md](../foundations/shape-and-elevation.md)

## 決めたこと

- 部品の見た目は shadcn/ui の形を基準にする。実アプリ(Flutter)は shadcn の移植パッケージを使わず、既存のウィジェットの形を寄せる。
- shadcn にない部品は、shadcn を組み合わせた GYYM 部品として作る。画面に直接組み立てない。
- フォントは Noto Sans JP(ブランドの欧文は Lexend Deca)。角丸は 4 / 8 / 16 / 100(→ 2026-10-15 に取り消し)。
- 既存の部品はそのまま残し、shadcn に寄せるのは新しく作る部品から。

## 理由

- Flutter は shadcn(Web / React)と 1 対 1 に対応しないため、見た目の型だけを揃える。
- 画面に 1 行ずつ組み立てると、修正のたびに全か所を直す必要が出るため(D4'' 改修で発生)。

## その後の変更

- 角丸 4 / 8 / 16 / 100 は 2026-10-15 に取り消し、Figma の値(shadcn キットの標準)を正とした([2026-10-15](2026-10-15-primary-foreground-and-radius.md))。
