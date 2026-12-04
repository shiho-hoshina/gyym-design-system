# GYYM Design System

GYYM専用のデザインシステム(Web版・ネイティブアプリ共通)。shadcn/ui をベースに構築する。

## 正(Source of Truth)

- Figma(アプリの画面用・現行): [for GYYM_shadcn/ui kit for Figma - Luma - May 2026](https://www.figma.com/design/ZTiuVUbqN6gMReSmKhSPjw)。2026-10-16 以降の変更はこちら([判断](decisions/2026-10-18-luma-color-and-component-updates.md))
- Figma(旧): [for GYYM_shadcn/ui kit for Figma - Vega - May 2026](https://www.figma.com/design/6FYnmFDnypXZKUhiATwNB3/for-GYYM_shadcn-ui-kit-for-Figma---Vega---May-2026?node-id=580-9181&t=ifstzoOdQxMcSbKJ-1)。旧画面(C1・C2 の参照画面、旧 D4 / D4''。D4 系は 2026-11-04 にドロワーにまとめた)が使用
- 値の正は Figma。このフォルダのファイルは Figma の内容をルール・実装向けに文章化/データ化したもの。
- 値の流れ: **Figma → `tokens/tokens.json` → 各実装**(gyym-mockup の tokens.json / style.css、Web、Flutter)。
  実装側で先に値を変えない。

## このリポジトリに置くもの・置かないもの

- **置く**: 「何を・なぜ」。Web / iOS / Android のどれで作り直しても通用するルール(見た目、体験、文言、アクセシビリティ、判断の理由)。
- **置かない**: 「このコードでどう書くか」。クラス名・ファイル名・CSS・JS・CI・デプロイ手順は各実装のリポジトリ(例: `gyym-mockup/docs/`)に置き、ここへリンクする。
- 迷ったら「モックアップの HTML を捨てて Flutter や Next.js で作り直しても、このルールは必要か?」で判断する。

## フォルダ構成

| フォルダ | 内容 |
|---|---|
| `foundations/` | 色・タイポグラフィ・スペーシング・角丸・影・アイコン・モーションなどの基本方針 |
| `tokens/` | デザイントークン。`tokens.json` を原本とし、`build/` に Web(CSS変数)・Flutter(Dart)用の書き出し物を置く |
| `components/` | コンポーネントごとの仕様(共通/Web/Native App の3節構成)。`_mapping.md` に shadcn ⇔ Flutter の対応表 |
| `patterns/` | 画面・フローの設計パターン(フォーム、一覧、ナビゲーション等) |
| `platform/web/` | Web版固有のルール(レスポンシブ、shadcn実装方針) |
| `platform/native-app/` | ネイティブアプリ(Flutter)固有のルール。`ios/`(HIG準拠)と `android/`(Material準拠)でUXを分ける |
| `figma/` | Figma ファイルの場所、ライブラリの構成、運用ルール |
| `decisions/` | デザイン判断の記録(日付・理由・決定者) |

## 運用メモ

- 判断を変えたときは `decisions/` に日付と理由を残す。
- 2026-10-15: `gyym-mockup/design-system/` のデザインに関わる内容をこのリポジトリへ移し、mockup 側からは削除した
  (計画: `decisions/2026-10-15-docs-reorganization.md`)。各文書の「移行元」に書いた mockup 側のファイルは、
  mockup リポジトリの git 履歴で参照できる。mockup の実装ルールは `gyym-mockup/docs/implementation-rules.md`。
- 方針: UIは極力揃える。UXは iOS / Android それぞれの固有挙動を尊重する。
- iOS HIG 指針は `platform/native-app/ios/` にある。
