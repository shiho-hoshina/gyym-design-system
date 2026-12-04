# 色はデザインシステム(Luma)で定義したものだけを使う(2026-11-11)

- 決定者: shiho-hoshina。個々の色をどの変数に置き換えるかは Claude が提案
- 影響: [foundations/color.md](../foundations/color.md)(使い方の原則 1)、[figma/library.md](../figma/library.md)(確認リスト)
- 対象: 画面ファイル「Native APP ‐ Renewal」の全ページ(old / ぼつ / 検討 のセクションを除く)、ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」の GYYM 部品

## 決めたこと

- 画面で使う色は、すべて Luma ライブラリの変数(またはエフェクトスタイル)につなぐ。変数につながっていない色、グラデーション、ほかのライブラリの変数は使わない。
- 必要な色がないときは、ライブラリに変数を足してから使う。

## 理由

- HTML モックから取り込んだ画面に、HTML の値がそのまま残った色(旧ブランドのグラデーション、amber などの Tailwind の色、カードブランドの色)があった。トークンにつながっていないと、ライトとダークの切り替えやブランド色の変更が画面に反映されない。

## 洗い出しの結果と置き換え

全ページを調べた結果、変数につながっていない色は約 110 か所。ほかのライブラリ(Vega など)の変数は見つからなかった。

| 見つかった色 | 場所の例 | 置き換え先 |
|---|---|---|
| 文字 `#0f1413` / `#6b736f` | 一部だけ色を変えた文字(B4、I3、E5 など) | `base/foreground` / `base/muted-foreground` |
| 文字 `#022b2b`(旧 brand/primary-dark) | 強調した数字(E5「5,500 P」、A) | `custom/primary-500 dark:foreground` |
| 文字 `#ffffff` | ポイントカードの残高(I1) | `custom/primary-foreground dark:foreground` |
| グラデーション `#022b2b → #b8e62e`(旧ブランド) | ポイントカード(I1 系・I12)、マイページ(H1)、M | `custom/primary dark:black`(ヘッダーと同じブランド色) |
| グラデーション(薄い緑) | 写真の仮置き(E1、L1・L2)、B1 の円 | `base/accent` |
| グラデーション(背景) | B1 ウェルカム、I6 購入完了 | `base/background` |
| グラデーション(ピンク・紫・黄など) | アバター・サムネイルの仮置き(H4、L2・L3) | `base/muted` |
| グラデーション(青・赤) | カードブランドのロゴの仮置き(VISA・MC) | `info/700`・`Error/700` |
| グラデーション(青〜紫) | キャンペーンの画像(M1) | `base/accent` |
| `#d97706`(amber) | 評価の星(G2)、ランキング 1 位(L) | `Secondary/500`。黄色の上の数字は `base/secondary-foreground`、白の上の数字は `Secondary/700` |
| `#92400e` | ランキング 3 位(L) | `Warning/800` |
| `#fafafa` | 3DS の画面の枠(I5) | `grey/50` |
| `#000000` 20% | ボトムシートの幕(J4) | `tailwind colors/base/black`(不透明度 20%) |
| `#ffffff` / `#d9d9d9` / `#00cca3` / 白 80% | 旧 TOP のバナー・カード(C) | `base/card` / `base/muted` / `base/primary` / `alpha/20` |
| 影(2 段、カード) | E3・E5・I・L のカード | エフェクトスタイル `shadow/md` |
| 影(1 段) | タブバー、ボトムシート、G2 のボタン | 影の色を `shadow/xs/color`・`shadow/sm/1/color`・`drop-shadow/md/color` につないだ(形はそのまま) |

- 置き換えに合わせて、B1 の砂時計のアイコンを `base/primary` にした(薄い緑の上で白だと見えないため)。
- ライブラリ: `GYYM/TabBar` の影の色と、`GYYM/Drawer` の仮置き(Placeholder)の線・文字を変数につないだ。同日に公開し、画面ファイルで更新を受け入れた(`GYYM/TabBar` 16 個、`GYYM/Drawer` 11 個)。受け入れ後の再検査で、変数につながっていない色は 0 件。
- 部品セットの紫の破線(Figma が部品セットに付ける枠)と、ページを整理するセクションの背景は、画面に出ないので対象外にした。

## 残っていること

- グラデーションをやめたことで、ポイントカード・マイページ上部は単色になった。グラデーションで見せたい場合は、ライブラリに変数を足す方法を相談する。
- HTML モック(`gyym-mockup`)には反映していない。
