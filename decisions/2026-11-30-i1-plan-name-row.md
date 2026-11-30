# I1'・I1'' のプランの行を「プラン名」の項目名と値の行にする(2026-11-30)

- 決定者: ユーザーの指示(左のラベルを「プラン名」にしてラベルの色・サイズを当てる、右の値を Badge + プランの名前にする)。Badge とプラン名の間 8・上下中央は Claude の判断
- 影響: [patterns/points-and-receipts.md](../patterns/points-and-receipts.md)「定期購入」

## 決めたこと

- 定期購入のまとまりの 1 行目を、ほかの行(毎月付与・次回決済日・停止日)と同じ「項目名と値を左右に並べる行」にする。
  - 項目名: 「プラン名」。`text-sm/leading-normal/normal`・`base/muted-foreground`。
  - 値: 状態の Badge(利用中は `Default`、停止中は `Outline`)の右にプランの名前(`text-sm/leading-normal/normal`・`base/foreground`)。間 8(`spacing/2`)、上下中央。

## 理由

- これまでは 1 行目だけ、プランの名前をタイトル(`text-sm` bold)にして左に置き、状態の Badge を右端に置いていた。下の行は項目名と値の行なので、1 行目だけ組み方と文字の強さが違っていた。

## Figma で直したもの

- I1' ポイントダッシュボード(契約中)・I1'' ポイントダッシュボード(停止中)の `Rows` の 1 行目(`Item` `xs`):
  - `ItemContent` の文字を「ライトプラン」(bold・foreground)→「プラン名」(normal・muted)。
  - `ItemActions` に、Badge の右にプランの名前の文字を足した。間を 4 → `spacing/2`(8)、上下中央にした。
