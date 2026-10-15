# Patterns(画面・フローの設計パターン)

画面やフローの「何を・なぜ」を書く場所。実装の書き方(クラス名・ファイル名)は書かない。
モックアップでの実装方法は `gyym-mockup/docs/` 側に置き、ここへリンクする。
画面 ID(C1、D4 など)はモックアップの画面一覧の ID。

| ファイル | 内容 | 状態 |
|---|---|---|
| [navigation.md](navigation.md) | タブ構成、ホームの定義、画面上部の型、戻る / 閉じる | 移行済み |
| [home.md](home.md) | ホーム(C1 / C2)のセクション構成、カルーセル、予約中の施設 | 移行済み |
| [search-filter.md](search-filter.md) | 検索、フィルタ(D4 / D4'')、検索結果(D1)、位置情報 | 移行済み |
| [reservation.md](reservation.md) | 予約の流れ、予約確認(E1)、リクエスト(E4 / E5)、予約一覧(E7) | 移行済み |
| [auth.md](auth.md) | 会員でできること、新規登録、多要素認証 | 移行済み |
| [points-and-receipts.md](points-and-receipts.md) | ポイント画面の定期購入の状態、領収書の発行 | 移行済み |
| [card-actions.md](card-actions.md) | 三点リーダーメニュー、カード内のボタン | 移行済み |
| [feedback.md](feedback.md) | トースト不使用、アラート / アクションシート、お気に入り | 移行済み |
| [states.md](states.md) | ローディング・空状態・エラー | 未確立 |

移行元: `gyym-mockup/design-system/patterns.md`、`rules.md` の D 章、`docs/ios-review-updates.md`(2026-10-15 時点)
