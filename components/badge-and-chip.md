# Badge・Chip

## Badge

- 種類: primary / bronze / silver / gold / warning(+ 状態表示の success、中立色)
- **MUST**: 小さなラベルの UI はバッジを使う。似た部品を画面ごとに作らない。
- 例: 「SILVER PASS」、評価「★ 4.5」、定期購入の「利用中」「停止中」

## Chip

- フィルターの候補を並べる部品。未選択 / 選択中の 2 状態。
- 選び方は場面で変える(詳細は [`../patterns/search-filter.md`](../patterns/search-filter.md)):
  - 複数選べる条件 → 押すたびに選択 / 解除
  - 1 つだけ選ぶもの(日付など)→ 単一選択
