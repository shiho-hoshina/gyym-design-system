# iOS ネイティブ感チェックリスト

- 目的: iOS ユーザーが「Web っぽい / Android っぽい」と違和感を覚える箇所を洗い出し、どの実装(Flutter、モックアップ)でも同じ基準で判断できるようにする。
- 参照: Apple [Human Interface Guidelines](https://developer.apple.com/jp/design/human-interface-guidelines/)。考え方の全体は [gyym_ios_hig_design_guidelines.md](gyym_ios_hig_design_guidelines.md)。
- App Store の**審査を通すための基準とは別物**。審査は通るが「iOS らしくない」体験の質を扱う。
- 移行元: `gyym-mockup/docs/hig-native-checklist.md`。モックアップでの対応状況(「モックの現状」列)は `gyym-mockup` 側に残す。

## 違和感度

- **High**: iOS ユーザーがすぐ「Web / 別 OS のアプリだ」と気づく
- **Med**: 注意深いユーザー・アクセシビリティ利用者が違和感を覚える
- **Low**: 細部。ブランド表現として許容できる範囲

## A. ナビゲーション

| ID | 観点 | iOS の期待 | 違和感度 | GYYM の方針 |
|---|---|---|---|---|
| N-1 | 画面遷移のアニメーション | push / pop の横スライド | High | 従う |
| N-2 | 戻るジェスチャー | 左端スワイプで戻る | High | 従う |
| N-3 | 戻るボタン | `‹ 前の画面名` のラベル付き | Med | 未決 |
| N-4 | タブのトップのタイトル | Large Title(大見出し) | Med | 未決 |
| N-5 | 上部バーの性格 | システムのナビゲーションバー | Med | ホームはブランドバー(primary-dark + ワードマーク)を許容。詳細画面はナビゲーションバー |
| N-6 | 上部バーのタイトルの位置 | 中央(標準のナビゲーションバー)。左揃えは Large Title のときだけ | Med | **従わない**: 全画面で左揃え(2026-11-13 [判断](../../../decisions/2026-11-13-detail-hero-and-scroll-header.md))。Android(Material の Top app bar)は左揃えが標準なので、両 OS で同じ見た目にそろう |

## B. モーダル・フィードバック

| ID | 観点 | iOS の期待 | 違和感度 | GYYM の方針 |
|---|---|---|---|---|
| F-1 | 操作後のフィードバック | トーストは無い。控えめな状態の反映 | Med | **トーストを使わない**([feedback.md](../../../patterns/feedback.md)) |
| F-2 | 確認ダイアログ | 中央のアラート / アクションシート | Med | 従う |
| F-3 | 破壊的操作の選択肢 | アクションシート。破壊的は赤、キャンセルは太字 | Low | 従う |
| F-4 | ボトムシート | グラバー付きのシート + 背景を暗く | Low | 従う |
| F-5 | ハプティクス | 成功・警告・選択で触覚フィードバック | Med | 従う(ネイティブ実装で付ける) |

## C. コントロール

| ID | 観点 | iOS の期待 | 違和感度 | GYYM の方針 |
|---|---|---|---|---|
| C-1 | 画面内の切り替え | Segmented Control(角丸の囲み) | Med | ~~セグメントコントロールに統一~~ → **Tabs の Line(下線)**に変更(2026-11-10 [判断](../../../decisions/2026-11-10-icon-statusbar-tabs-unification.md))。タブは中身の幅で、入りきらないときは横スクロール(2026-11-13 [判断](../../../decisions/2026-11-13-tabs-scrollable.md))。HIG からは外れる |
| C-2 | 入力欄のフォーカス | フォーカスリングは出ない | Med | 従う(枠線の色が変わるだけにする) |
| C-3 | 日時の選択 | UIDatePicker(ホイール / カレンダー) | Low | ハーフモーダルのチップ + リストから選ぶ形を採用。日時の自由入力はしない |
| C-4 | スイッチ | ON は system green | Low | ブランドの色を許容(2026-06-29。ブランド都合で HIG から外す例) |
| C-5 | スライダー | UISlider | Low | 未決 |
| C-6 | ボタンの字間 | 字間なし | Low | 従う |
| C-7 | アイコン | SF Symbols(太さが本文と調和) | Low–Med | ブランドのアイコンを許容(2026-06-29)。2026-11-10 に HugeIcons に統一([foundations/icon.md](../../../foundations/icon.md) 2 章) |

## D. タイポグラフィ・レイアウト

| ID | 観点 | iOS の期待 | 違和感度 | GYYM の方針 |
|---|---|---|---|---|
| T-1 | 日本語フォント | Hiragino Sans(システム) | — | iOS は Hiragino Sans([typography.md](../../../foundations/typography.md)) |
| T-2 | Dynamic Type | 文字サイズの設定に追従 | Med | 未決([accessibility.md](../../../foundations/accessibility.md)) |
| T-3 | セーフエリア | ノッチ・Dynamic Island・ホームバーを避ける | — | 従う |
| T-4 | タブバーの高さ | 約 49pt + セーフエリア | Low | 従う |
| T-5 | 通知バッジ | 赤丸 + 件数 | Low | ブランド表現を許容(2026-06-29) |

## E. ジェスチャー・動き

| ID | 観点 | iOS の期待 | 違和感度 | GYYM の方針 |
|---|---|---|---|---|
| G-1 | 引っ張って更新 | 一覧・フィードで標準 | Med | 従う |
| G-2 | スクロールの慣性・バウンス | ネイティブの弾み | Low | 従う |
| G-3 | タップの即時反応 | ハイライト / 押した状態 | Low | 従う |

## 運用

- 判断の記録: [2026-06-29 iOS ネイティブ感の方針](../../../decisions/2026-06-29-ios-native-feel.md)
- 新しい画面・修正のときは、この表の ID を満たすか確認する。
- ブランドの都合で HIG から外す場合は、「GYYM の方針」列と [`decisions/`](../../../decisions/) に理由を残す(例: C-4)。
- 「審査に必須」と「ネイティブ感」を混同しない。
