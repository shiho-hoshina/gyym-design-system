# Decisions(デザイン判断の記録)

判断を変えたとき・新しく決めたときに 1 件 1 ファイルで残す。

- ファイル名: `YYYY-MM-DD-短い名前.md`
- 書くこと: 決めたこと / 理由 / 決定者 / 影響する文書
- 過去の判断を覆すときは古いファイルを消さず、新しいファイルから参照する

## 一覧(新しい順)

| 日付 | 判断 |
|---|---|
| 2026-12-02 | [モックの E〜M の確認で出た指摘への対応(E4 の押せる範囲、Toggle の下の余白、スクロール中のタブの下線、K2 の本文、M3 の招待コードなど)](2026-12-02-mock-review-e-to-m.md) |
| 2026-12-02 | [モックの A〜D の確認で出た指摘への対応(A3 の同意で「登録する」を有効に・Drawer のスワイプで閉じる・C のバナーを出さない・入場チケットのプランを時間の枠で出す・D5 の日付を今日から)](2026-12-02-mock-review-a-to-d.md) |
| 2026-12-01 | [HTML モックへ Figma のリニューアルを全ページ反映したときの判断と確認事項](2026-12-01-mock-renewal-reflection.md) |
| 2026-12-01 | [TOP(C2)の予約なしの `Empty` は Media なしの簡単な形のままにする(お気に入りの Empty とはそろえない)](2026-12-01-top-empty-simple.md) |
| 2026-11-30 | [お気に入り(F1・F2)の登録がない状態の画面(キットの Empty + 「施設を探す」)](2026-11-30-favorites-empty.md) |
| 2026-11-30 | [I1'・I1'' のプランの行を「プラン名」の項目名と値の行にする(値は Badge + プランの名前)](2026-11-30-i1-plan-name-row.md) |
| 2026-11-30 | [I3・I4 にセクション見出しを足す(「ポイント選択」「購入内容」)](2026-11-30-i3-i4-section-headings.md) |
| 2026-11-30 | [I4・I6・I13・I14 の金額・ポイントのまとめを、項目名の下に値を置く行にする(値が長くなりうる行は縦並び)](2026-11-30-points-summary-vertical.md) |
| 2026-11-30 | [D5-5 の項目名と値を H2 の組み方にそろえる(項目名 text-xs muted、値 text-sm foreground)](2026-11-30-d5-5-label-value.md) |
| 2026-11-30 | [画面内タブの置き方と、タブの下の余白(Item の一覧は見た目 24、それ以外は 16)](2026-11-30-tabs-placement-check.md) |
| 2026-11-27 | [読み物の行間を文字サイズの 180% にする(leading-reading)](2026-11-27-reading-line-height.md) |
| 2026-11-27 | [Item・Card の中のタイトルのスタイルを決める](2026-11-27-item-card-title.md) |
| 2026-11-27 | [見出しとラベルのスタイルを役割で決め、大見出しを GYYM/PageHeading にする](2026-11-27-heading-styles.md) |
| 2026-11-27 | [選んでいる部品の枠線を Primary/300 にする](2026-11-27-radio-box-active-border.md) |
| 2026-11-27 | [GYYM/TabBar の枠線を grey/100 にする](2026-11-27-tabbar-border-grey-100.md) |
| 2026-11-26 | [フォームの見出し(Field / Legend)を Field のラベルにそろえる](2026-11-26-field-legend-label.md) |
| 2026-11-25 | [GYYM/NestedCheckbox の左右の余白を 0 にする(画面の端からの 16 は画面側の一覧の枠)](2026-11-25-nested-checkbox-padding.md) |
| 2026-11-25 | [中身の少ない結果・案内の画面では、ボタンを文章のすぐ下に置く(A2・A6)](2026-11-25-result-actions-near-text.md) |
| 2026-11-25 | [レビューの評価の行を Item(ItemContent / ItemActions)で組み、年代・日付を右揃えにする](2026-11-25-review-rating-rows.md) |
| 2026-11-25 | [Empty は本当の空の状態だけに使い、結果・案内の見出しは大見出し + 説明文にする](2026-11-25-empty-only-for-empty-state.md) |
| 2026-11-25 | [Drawer の高さを 2 種類に分け、選ぶ Drawer に上限(上から 120px)を付ける](2026-11-25-drawer-height.md) |
| 2026-11-24 | [予約リクエスト作成(E4)を初期・日時を選択(Drawer)・入力済みの 3 枚にする](2026-11-24-e4-states-and-schedule-drawer.md) |
| 2026-11-24 | [「仮予約」をやめて「リクエスト」に統一する(実アプリの文言も変更。開発への申し送りあり)](2026-11-24-term-request.md) |
| 2026-11-24 | [予約の結果の見出し(E3・E5)を Empty から大見出し + 説明文にする(アイコンなし)](2026-11-24-result-heading-text.md) |
| 2026-11-24 | [予約の確定・詳細(E1)の上部を写真 + 施設名 + プログラム名の横並びにし、キャンセル期限の Alert を「※」の注記に替える](2026-11-24-e1-reservation-detail-layout.md) |
| 2026-11-24 | [画面のレイヤーを HTML の構造として簡潔にする(1 子だけの枠・余白だけの枠・文字を包む枠を外し、枠は役割の名前に)](2026-11-24-layer-structure.md) |
| 2026-11-20 | [角丸を役割で決める(触れる部品はピル型、面は 18、画面の大きな面は 26、読むだけの部品は 8)](2026-11-20-radius-by-role.md) |
| 2026-11-20 | [TOP の画面のフレームの塗りをヘッダーと同じ変数にする(ダークで角丸の外側を黒に)](2026-11-20-top-frame-fill-dark.md) |
| 2026-11-20 | [タブバーを浮いた角丸の形にし、選択中のタブに背景を敷く(色は accent-foreground)](2026-11-20-floating-tabbar.md) |
| 2026-11-20 | [メール認証の確認ボタンをやめ、完了の画面(A6-3)を足す](2026-11-20-email-verification.md) |
| 2026-11-20 | [フォーカスの輪(`focus/default`)の色を Primary/50 にする](2026-11-20-focus-ring-primary-50.md) |
| 2026-11-20 | [B3 プロフィール登録に初期の状態(プレースホルダー表示)を足す(プレースホルダーは「例：」+ 見本の値、任意の項目に「(任意)」、生年月日は 8 桁を直接打たせて「/」で自動区切り)](2026-11-20-b3-initial-state.md) |
| 2026-11-19 | [入力欄・メニューの行・Button の高さを見直す(入力欄と Button の default を 44px に)](2026-11-19-input-height-44.md) |
| 2026-11-18 | [設定(N)の画面を部品・余白・文字スタイルにつなぎ直す(行は Item、退会・ログアウトは赤くしない、N4 は I15 の形、N5 とアラートの画面を足す)](2026-11-18-settings-components.md) |
| 2026-11-18 | [部品は「押すと何が起きるか」で選び、情報の多さは部品の中で受け止める(I11 のプランを GYYM/PlanChoice に)](2026-11-18-choose-component-by-interaction.md) |
| 2026-11-18 | [ポイント・決済(I)の画面を部品・余白・文字スタイルにつなぎ直す(ヒーローを 1 つの形に、内訳は Item default、GYYM/CardBrand、I3 を 2 枚に)](2026-11-18-points-payment-components.md) |
| 2026-11-17 | [マイページ(H)の画面を部品・余白・文字スタイルにつなぎ直す(ヘッダーは AppBar、ベルは外す、保存は下の帯、設定の行は Switch)](2026-11-17-mypage-components.md) |
| 2026-11-17 | [予約一覧(E7)のバッジをステータス名にし、ステータスのグループで色を決める](2026-11-17-reservation-status-badge.md) |
| 2026-11-17 | [予約(E)の画面を部品・余白・文字スタイルにつなぎ直す(Separator を出す基準、項目名と値の行は Item xs、画面の下端の余白 32px)](2026-11-17-reservation-item-rows.md) |
| 2026-11-16 | [スケジュールの日付の切り替えを Button から Toggle Group にする](2026-11-16-date-toggle-group.md) |
| 2026-11-16 | [Item・Card・Field の使い分けとスタイルをそろえる(角丸 + 枠線の「触れるサイン」はやめる)](2026-11-16-item-card-field.md) |
| 2026-11-16 | [タップ領域は Android も 44dp で iOS とそろえる](2026-11-16-tap-area-android.md) |
| 2026-11-16 | [詳細画面の写真の切り抜き・ボタン・カルーセル・写真なしの表示(施設名の大きさ、文字は Luma のスタイルだけを使うことも)](2026-11-16-detail-hero-photo.md) |
| 2026-11-13 | [バッジの色をアクティビティの分類で使い分ける](2026-11-13-badge-colors.md) |
| 2026-11-13 | [画面内タブは横スクロールにし、タブごとの左右の余白を守る](2026-11-13-tabs-scrollable.md) |
| 2026-11-13 | [施設詳細(D5)のスケジュール・レビュー・基本情報タブの中身](2026-11-13-facility-detail-tabs.md) |
| 2026-11-13 | [施設詳細の上部を写真全面にし、スクロールで白いヘッダーとタブを固定する](2026-11-13-detail-hero-and-scroll-header.md) |
| 2026-11-13 | [お気に入りボタンは GYYM 独自の部品をやめ、キットの Button を使う](2026-11-13-favorite-button-to-kit-button.md) |
| 2026-11-11 | [色はデザインシステム(Luma)で定義したものだけを使う](2026-11-11-design-system-colors-only.md) |
| 2026-11-11 | [表示パターンは別のアートボードに分け、画面の背景は白にする](2026-11-11-screen-patterns-and-background.md) |
| 2026-11-10 | [アイコン・ステータスバー・タブを全画面でそろえる](2026-11-10-icon-statusbar-tabs-unification.md) |
| 2026-11-06 | [部品の名前を Figma と HTML の全画面で揃える](2026-11-06-component-naming.md) |
| 2026-11-06 | [検索結果一覧(D1)を店舗カード + プラン一覧に作り直す](2026-11-06-search-results-renewal.md) |
| 2026-11-04 | [コントラストの基準を 2.0:1 にする](2026-11-04-contrast-minimum.md) |
| 2026-11-04 | [検索条件を 1 つのドロワーにまとめ、UI 部品は Figma に合わせる](2026-11-04-search-drawer.md) |
| 2026-10-30 | [ログイン前もタブバーを出し、探す以外のタブはアラートで止める](2026-10-30-tabbar-before-login.md) |
| 2026-10-29 | [ライブラリにない UI はすべて部品にする](2026-10-29-componentize-all-ui.md) |
| 2026-10-29 | [アイコンの色は muted-foreground を基本にし、一部の部品だけ primary/400](2026-10-29-icon-color.md) |
| 2026-10-21 | [チェックボックス兼アコーディオンは Collapsible で組む](2026-10-21-nested-checkbox-collapsible.md) |
| 2026-10-18 | [変数の名前の付け方とコード用の設定](2026-10-18-variable-naming-and-code-syntax.md) |
| 2026-10-18 | [Luma ライブラリでの色と部品の変更(10/16〜18)](2026-10-18-luma-color-and-component-updates.md) |
| 2026-10-15 | [primary の上の文字色と角丸の段階を Figma の値に揃える](2026-10-15-primary-foreground-and-radius.md) |
| 2026-10-15 | [ドキュメント整理: デザインと開発を分ける](2026-10-15-docs-reorganization.md) |
| 2026-10-06 | [Figma 色変数の整理](2026-10-06-figma-color-cleanup.md)([変更前の値](2026-10-06-figma-color-remap-before.md)) |
| 2026-10-01 | [アクティビティ選択の新 UI(D4'')](2026-10-01-activity-selection.md) |
| 2026-09-30 | [部品の見た目は shadcn に寄せる](2026-09-30-shadcn-direction.md) |
| 2026-09-30 | [色の基準を shadcn デザインシステムのパレットに統一](2026-09-30-color-palette.md) |
| 2026-07-10 | [会員の要件と多要素認証](2026-07-10-membership-and-mfa.md) |
| 2026-07-09 | [角丸 + 枠線は「触れる」サイン](2026-07-09-tappable-card-signal.md) |
| 2026-07-06 | [予約の流れの整理](2026-07-06-reservation-flow.md) |
| 2026-07-03 | [ホームは C1 / C2、D1 は検索結果一覧](2026-07-03-home-is-c1-c2.md) |
| 2026-06-29 | [iOS ネイティブ感の方針](2026-06-29-ios-native-feel.md) |

2026-06〜10 の判断は、モックアップの変更履歴(`gyym-mockup/docs/CHANGELOG.md`)から 2026-10-15 に抜き出したもの。
細かい判断は各 patterns / components の文書に直接書いている。
