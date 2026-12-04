# Luma ライブラリでの色と部品の変更(2026-10-16〜18)

- 決定者: shiho-hoshina
- 影響: [figma/library.md](../figma/library.md)、[foundations/color.md](../foundations/color.md)、[foundations/typography.md](../foundations/typography.md)
- 覆す判断: [foundations/color.md](../foundations/color.md) の「background(Light)= grey/50」「primary(Dark)= grey/200」「link(Dark)= grey/300」、使い方の原則 7「ステータスバー・ブランドバーは `brand/primary-dark`」
- 関連: [変数の名前の付け方とコード用の設定](2026-10-18-variable-naming-and-code-syntax.md)

## 背景

アプリの画面(APP_Claudeテスト の TOP・検索一覧の Luma 版)を、Luma 版のライブラリ
「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」で作り直す中で、色と部品の見直しが続いた。
**変更はすべてライブラリ側(変数・部品)で行い、画面側で色を上書きしない**方針で進めた。

## 決めたこと

### 色(`3. Mode`)

| 項目 | Light | Dark | 備考 |
|---|---|---|---|
| background(画面の背景) | **grey/0(#FFFFFF)** | grey/900(変更なし) | 旧 grey/50(#FAFBFA)。カードは枠線と影で背景と区別する |
| primary | Primary/400(変更なし) | **Primary/400(緑)** | 旧 grey/200。Dark の primary-foreground は grey/800 のまま |
| link(Link ボタン・リンク文字) | Primary/500 | **Primary/500** | Dark は旧 grey/300。白地では 2.61。当時の基準(WCAG AA)には届かないことを承知のうえで確定した。2026-11-04 の基準 2.0:1 では基準内 |
| ヘッダー・ステータスバーの背景 | ブランド: base/primary / 白系: base/card | **black** | `custom/primary dark:black`、`custom/card dark:black` |
| ロゴ | Primary/400(白系の背景)/ 白(ブランド背景) | **#00F8C6** | `0. GYYM/brand/logo-on-dark`。黒背景のときにロゴにだけ使うガイドライン定義色。ロゴ以外に使わない |

### 部品

| 部品 | 変更 |
|---|---|
| Button / Outline | 背景を白(`custom/card dark:transparent`)。Hover の背景は Primary/50(`custom/primary-50 dark:input\50`)。Dark は変更なし |
| Button / Default・Secondary・Destructive の Disabled | 半透明 50% をやめ、グレーにする。背景 grey/200(Dark grey/800)、文字 grey/400(Dark grey/500)。Dark を grey/700 にしなかったのは、有効な Secondary の背景とほぼ同じ色になるため |
| Tabs / Trigger(Active=On) | 文字を Primary/500。Dark は base/foreground のまま。Disabled は base/foreground のまま |
| Toggle(Default・Outline) | Pressed: 文字・アイコン Primary/500、枠線 Primary/400。Hover: 背景 base/accent、文字・アイコン base/foreground。Dark はすべて変更なし。Light では Hover と Pressed の背景が同じ色になる(違いは枠線と文字色) |
| GYYM/Header | 新規。State=LoggedOut / LoggedIn × Scroll=Top(ブランド背景・下線なし)/ Scrolled(白背景・下線あり)。保有ポイントの「保有ポイント」の文言はコインのアイコンに置き換え。右側はアイコンボタン(icon 36px) |
| GYYM/Logo | 新規。Color=Default / OnBrand。ライト／ダークは変数で自動で切り替わる(ダーク用のバリアントは作らない) |
| GYYM/StatusBar | 新規(Luma 版)。Background=Default / Brand。画面のライト／ダークに自動で追従する。開発時にバーの背景色を伝えるためのイメージ |
| GYYM/FacilityCard | 新規(Luma 版)。幅 256px = 施設名が全角 16 文字(…を含む)まで 1 行。写真は 16:9。Name / Activity / Station / Points をプロパティで変更 |
| GYYM/TabItem・TabBar | ラベルを `text-2xs`(10px・行間 100%)に |

### 文字

- 最小サイズ `text-2xs` を追加(10px)。変数 `text/2xs/font-size` = 10、`text/2xs/line-height` = 12、`6. Platform/font/style-medium`。
- スタイル: `text-2xs/leading-none/bold・medium`(行間 100%。ボトムナビのラベル)、`text-2xs/leading-normal/bold・medium`(行間 120% = 12px)。

### 画面のレイアウト(TOP)

- 上部は Trip.com のような重ねる形: 画面の背景 `custom/primary dark:black` → ステータスバー(Brand)→ ヘッダー(Scroll=Top)→ 角丸 24 の白いエリア(Body)。
- スクロール後はヘッダーを Scroll=Scrolled、ステータスバーを Default にする(画面例: `GYYM_TOP_App_Luma_C1_Scrolled`)。

## 理由

- 画面ごとに色を上書きすると、ライブラリの変更が届かず、ダークモードにも追従しないため。
- 上記の値は、ユーザー(shiho-hoshina)がその都度確認して決めた。

## 残ること

- [ ] `tokens/tokens.json` と各実装に、上記の値を反映する(値の流れ: Figma → tokens.json → 実装)。
- [x] 白文字 / Primary/400(2.07)、Primary/500 / 白(2.61)のコントラスト未達の扱い → 基準を 2.0:1 にしたので、どちらも基準内([2026-11-04 の決定](2026-11-04-contrast-minimum.md))。
- [ ] 画面上で組んだまま部品化していない UI を、見た目が固まったら Luma の部品にする。キットの部品で組めるなら GYYM 部品は作らない([2026-10-29 の判断](2026-10-29-componentize-all-ui.md) の 10-30 の追記)。
  - 済み: お知らせ枠(`GYYM/InfoBanner`)、よく行く施設のカード(`GYYM/FacilityCard`)。空きのある施設のカードは、2026-10-30 に場面ごとなくした。
  - 残り: 保有ポイントのカード、予約カード(操作ボタンを含む)。
