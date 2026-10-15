# アクティビティ選択の新 UI(D4'')(2026-10-01)

- 決定者: 記載なし
- 移行元: `gyym-mockup/docs/ios-review-updates.md` 1338〜1408 行目。モックアップの rules.md G3・B9
- 影響: [patterns/search-filter.md](../patterns/search-filter.md)、[components/selection.md](../components/selection.md)、[components/card-and-list.md](../components/card-and-list.md)

## 決めたこと

- 分類のチェックは 3 状態(未選択 / 一部選択 / 全選択)。親を押すと配下を全選択。開閉は右端の矢印(44×44)に分ける。
- 人気のアクティビティを 8 つ、タイルで上に並べる。下の一覧と連動する。
- 区切り線のリストは、最後の行の下に線を引かない(B9、2026-10-02)。
- アクティビティ名の変更: 「ダンス・バレエ」→「ダンス」、「サイクリング」→「バイクエクササイズ」、「EMS」→「EMS・加圧トレーニング」。「その他」は削除(22 項目)。

## 理由

- 閉じた状態でも配下の選択の有無が分かり、名前のタップでの誤開閉を防ぐため。
- 選択時のチェック印を白にするとコントラスト 2.07 で不足するため、ダーク色の印にした。
