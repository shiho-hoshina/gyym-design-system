# 部品の名前を Figma と HTML の全画面で揃える(2026-11-06)

- 決定者: shiho-hoshina(方針)。対応表の中身は Claude
- 影響: [figma/library.md](../figma/library.md)「画面に置いた部品のレイヤー名」、`gyym-mockup/docs/css-components.md` の対応表、`gyym-mockup/docs/implementation-rules.md` C0

## 決めたこと

- **Figma**: 画面に置いた部品のレイヤー名は、部品名そのまま(Figma の初期値。`GYYM/TabBar`、`Button` など)。用途や役割の名前は付けない。
- **HTML**: 同じ部品は全画面で同じ class 名にする。名前は shadcn/ui の部品名(GYYM 独自の部品は `GYYM/` を外した部品名)を kebab-case にしたもの。種類・大きさは shadcn の variant / size と同じ名前の修飾 class で書く(例: `btn outline icon sm`)。
- 開発側が分かりやすいことを優先する。今後のアップデートは shadcn の部品を基準にトークンで管理する。

## 理由

- 同じ部品が画面ごとに別の名前(例: ボタンが `.btn` `.icon-btn` `.top-btn` `.d1-iconbtn` など 6 種類、Figma でも `Button` `button` `BackButton` `Button / 戻る`)になっていて、どれが同じ部品か分からなかったため。

## 実施したこと(2026-11-06)

- Figma(Native APP ‐ Renewal): 全ページで 532 個のレイヤー名を部品名にした。TOP の旧 `GYYM/Header`(ライブラリの古い版)は最新の `GYYM/AppBar` に差し替えた。
- HTML(gyym-mockup): 全 85 画面の class 名を対応表どおりに変えた。旧画面は名前だけ変え、見た目は変えていない(変更前後を機械的に比べて確認)。リニューアル済みの画面(C1・C2・D1・D4)は `.renewal` の下に Figma の見た目を書いた。
- 見た目が変わったのは D1 のお気に入りの色だけ(Figma の `GYYM/FavoriteButton` Off に合わせて primary → muted-foreground)。
