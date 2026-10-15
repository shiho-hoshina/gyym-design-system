# GYYM Design System

GYYM専用のデザインシステム(Web版・ネイティブアプリ共通)。shadcn/ui をベースに構築する。

## 正(Source of Truth)

- Figma: [for GYYM_shadcn/ui kit for Figma - Vega - May 2026](https://www.figma.com/design/6FYnmFDnypXZKUhiATwNB3/for-GYYM_shadcn-ui-kit-for-Figma---Vega---May-2026?node-id=580-9181&t=ifstzoOdQxMcSbKJ-1)
- 値の正は Figma。このフォルダのファイルは Figma の内容をルール・実装向けに文章化/データ化したもの。

## フォルダ構成

| フォルダ | 内容 |
|---|---|
| `foundations/` | 色・タイポグラフィ・スペーシング・角丸・影・アイコン・モーションなどの基本方針 |
| `tokens/` | デザイントークン。`tokens.json` を原本とし、`build/` に Web(CSS変数)・Flutter(Dart)用の書き出し物を置く |
| `components/` | コンポーネントごとの仕様(共通/Web/Native App の3節構成)。`_mapping.md` に shadcn ⇔ Flutter の対応表 |
| `patterns/` | 画面・フローの設計パターン(フォーム、一覧、ナビゲーション等) |
| `platform/web/` | Web版固有のルール(レスポンシブ、shadcn実装方針) |
| `platform/native-app/` | ネイティブアプリ(Flutter)固有のルール。`ios/`(HIG準拠)と `android/`(Material準拠)でUXを分ける |
| `decisions/` | デザイン判断の記録(日付・理由・決定者) |

## 運用メモ

- 判断を変えたときは `decisions/` に日付と理由を残す。
- 旧デザインシステム(MUI時代)は `../gyym-mockup/design-system/` に残っている。移行が終わるまで参照のみ。
- 方針: UIは極力揃える。UXは iOS / Android それぞれの固有挙動を尊重する。
- iOS HIG 指針は `platform/native-app/ios/` にある。
