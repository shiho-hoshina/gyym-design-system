# 変数の名前の付け方とコード用の設定(2026-10-18)

- 決定者: shiho-hoshina
- 影響: [figma/library.md](../figma/library.md)、[foundations/color.md](../foundations/color.md)
- 対象: Figma ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」の色の変数

## 背景

2026-10-16〜18 に、ライト／ダークで値が変わる変数を `custom/header`、`custom/toggle-hover` のように**役割の名前**で作っていた。
shadcn で開発するときに、名前から Tailwind のクラスに直せず、変数の中身を一つずつ確認する手間が出るため、付け方を見直した。

## 決めたこと

### 1. ライト／ダークで値が変わる変数は Luma のルールで名前を付ける

- 形: `custom/<ライトの値> dark:<ダークの値>`。キット既存の `custom/background dark:transparent` と同じ。
- 例: `custom/primary dark:black`、`custom/primary-500 dark:foreground`、`custom/grey-200 dark:grey-800`
- 表記
  - `base/*` の意味色は名前だけ(`primary`、`foreground`、`muted-foreground`)
  - パレットの段階はハイフン(`primary-500`、`grey-200`、`amber-900`)
  - 不透明度はバックスラッシュ(`input\50` = 50%)
- **役割の名前(`custom/header` など)は付けない。** 用途は変数の説明欄に「用途：〜」と書く。
- ライトとダークの両方で値が同じ変数は **1つにまとめる**。まとめるときは部品をつなぎ直し、前後でライト／ダークの見た目を確認する。

### 2. 色の変数にはコード用の設定(Code syntax の Web)を付ける

shadcn(Tailwind v4)の標準的な書き方にする。

| 種類 | 書き方 | 例 |
|---|---|---|
| `3. Mode` の `base/*` | shadcn の CSS 変数 | `base/primary` → `var(--primary)` |
| `0. GYYM` のパレット | Tailwind v4 の色の変数 | `Primary/500` → `var(--color-primary-500)` |
| `1. TailwindCSS` の色 | 同上 | `slate/950` → `var(--color-slate-950)`、`base/black` → `var(--color-black)` |
| `3. Mode` の `custom/*` | ライトとダークの色の組み合わせ(`bg-` などの頭は付けない) | `muted dark:input/50`、`primary dark:black` |

- `custom/*` は背景・文字・枠線のどれに使うかが変数では決まらないため、頭(`bg-` `text-` `border-`)を付けない。開発者は使う場所に応じて `bg-primary dark:bg-black` のように付ける。
- `2. Theme` の内部用の色(`colors/primary-light` など)には付けない。部品から直接使わないため。
- **値を変えたら、名前とコード用の設定も一緒に直す。** 名前・コード用の設定・実際の値が食い違わないようにする。

### 3. 部品のバリアントに変数のモードを固定しない

- 部品(バリアント)に Light / Dark のモードを固定すると、画面をダークにしても切り替わらない(GYYM/StatusBar で発生)。
- ライト／ダークの見た目を並べて見せたいときは、部品の外にプレビュー用のフレームを作り、そのフレームにモードを設定する。

## 理由

- 名前を見ればクラスに直せ、Dev Mode ではコード用の設定がそのまま表示されるため、開発に渡しやすい。
- 名前の変更だけなら、部品とのつながり(変数の ID)とライト／ダークの値はそのまま残る。モードの切り替えに影響しない。

## 2026-10-18 に変えた名前

| 変更前 | 変更後 | 用途 |
|---|---|---|
| custom/disabled | custom/grey-200 dark:grey-800 | Button 無効状態の背景 |
| custom/disabled-foreground | custom/grey-400 dark:grey-500 | Button 無効状態の文字・アイコン |
| custom/header | custom/card dark:black | GYYM/Header(Scrolled)・GYYM/StatusBar(Default)の背景 |
| custom/header-brand | custom/primary dark:black | GYYM/Header(Top)・GYYM/StatusBar(Brand)・TOP 画面の背景 |
| custom/header-brand-foreground | custom/primary-foreground dark:foreground | ブランド背景のヘッダー・ステータスバーの文字・アイコン |
| custom/logo | custom/primary-400 dark:logo-on-dark | GYYM/Logo(Default) |
| custom/logo-on-brand | custom/primary-foreground dark:logo-on-dark | GYYM/Logo(OnBrand) |
| custom/tab-active-foreground | custom/primary-500 dark:foreground | Tabs 選択中の文字、Toggle Pressed の文字・アイコン |
| custom/toggle-pressed-foreground | (上に統合して削除) | — |
| custom/toggle-pressed-border | custom/primary-400 dark:input | Toggle Outline Pressed の枠線 |
| custom/toggle-pressed-border dark:transparent | custom/primary-400 dark:transparent | Toggle Default Pressed の枠線 |
| custom/toggle-hover | custom/accent dark:muted | Toggle Hover の背景 |
| custom/toggle-hover-foreground | custom/foreground dark:muted-foreground | Toggle Default Hover の文字・アイコン |
| custom/toggle-outline-hover-foreground | custom/foreground dark:accent-foreground | Toggle Outline Hover の文字・アイコン |

## 残ること

- [ ] コード用の設定の書き方を、開発チームの Tailwind の設定・色の名前に合わせて見直す(今は shadcn の標準的な書き方)。
- [ ] キット既存の同じ組み合わせの変数(`custom/accent dark:input\50` と `custom/accent dark:calendar\50`、`custom/ring dark:input-dark` の3つ)は、キットの構成のため統合していない。
- [ ] 文字サイズ・余白などの数値の変数(FLOAT)には、コード用の設定をまだ付けていない。
