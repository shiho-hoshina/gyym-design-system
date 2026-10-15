# Figma 色変数の整理(2026-10-06)

対象: Figma「for GYYM_shadcn/ui kit」

1. `2. Theme` / `3. Mode` の色を Tailwind 参照から GYYM(`0. GYYM`)参照に置換(81箇所)。変更前の値は `2026-10-06-figma-color-remap-before.md`。
2. 見本ページ(Academy / Pro Blocks / Documentation / Blocks ほか12ページ)の Tailwind パレット色を GYYM の色に差し替え。
   対応: neutral・zinc・slate→grey(950は900)、green・lime→Success、red・pink→Error、blue・sky・cyan・purple・violet→info、yellow→Secondary、orange→Warning。
3. Button Group の色見本を12色から重複を除いた8色に整理(4列×2行)。
4. `1. TailwindCSS` コレクションの Tailwind パレット色変数 286個を削除。`base/white`・`base/black`・`base/transparent`(中核コンポーネントが使用)と、色以外の変数(スペーシング等 207個)は残した。

## 注意
- chart-1〜5 は Primary の明暗(Light: 800/600/400/300/200、Dark: 200/300/400/500/600)。
- Dark 用の GYYM 色は未定義のため、grey を一段暗い側にずらして割り当てた(background-dark=grey/900 ほか)。見た目は要確認。
- `0. GYYM` の変数説明に旧名「MUI for Figma」が残っている。
