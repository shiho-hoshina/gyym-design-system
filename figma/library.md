# Figma ライブラリ(for GYYM_shadcn/ui kit)

GYYM の画面を Figma で作る・検討するときの部品集と、その運用ルール。

- **値の正は Figma**([`../decisions/2026-10-15-docs-reorganization.md`](../decisions/2026-10-15-docs-reorganization.md))。
  色などを変えるときは Figma を先に直し、`tokens/tokens.json` → 各実装の順に反映する。
- 移行元: `gyym-mockup/design-system/figma-library.md`、`rules.md` の G1・G2・G4(2026-10-15 時点の内容)

## 1. 方針

- **SHOULD**: 部品の見た目は shadcn/ui の形を基準に寄せる。
- 実アプリ(Flutter)は shadcn の Flutter 移植パッケージ(`shadcn_ui` 等)を採用せず、既存のウィジェットの形を寄せる。
  - 理由: Flutter は shadcn(Web / React)と 1 対 1 に対応しないため、見た目の型だけを揃える(2026-09-30 判断)。
- **MUST**: 画面を作るときは、shadcn に同じ役割の部品があればそれを使う。無いもの(ステータスバー、ナビゲーションバー、施設カードなど)は shadcn の部品を組み合わせた GYYM 部品(`GYYM/*`)として作り、画面に直接組み立てない。
  - 理由: 画面に 1 行ずつ組み立てると、修正のたびに全か所を直す必要が出るため(D4'' 改修で発生)。

## 2. ファイル

| ファイル | 役割 | URL |
|---|---|---|
| for GYYM_shadcn/ui kit for Figma - Vega - May 2026 | ライブラリ(shadcn キットの GYYM 用複製) | https://www.figma.com/design/6FYnmFDnypXZKUhiATwNB3 |
| APP_Claudeテスト | 画面を描くファイル | https://www.figma.com/design/4FMajNT5c3GvM7H8muWDGE |

APP_Claudeテスト のページ:
- **TOP**: C1 トップ(未ログイン)/ C2 トップ(ログイン後)。モックアップの画面を元に部品で構成。
- **検索一覧**: D 系 9 画面の取り込み(参照用・部品なし)と、部品で組み直した D4 / D4''(新 UI)。

## 3. 変数(色)

| コレクション | 内容 |
|---|---|
| `0. GYYM` | GYYM のカラーパレット全色(`Primary/50`〜`900`, `Secondary/*`, `grey/*`, `Error/*`, `Success/*`, `Warning/*`, `info/*`)、`brand/primary-dark`(`#022B2B`)、`overlay/badge-dark`(grey/900 74%) |
| `1. TailwindCSS` | キット既存の Tailwind プリミティブ(GYYM 用の色は置かない) |
| `2. Theme` | shadcn の意味色。ライトモードは `0. GYYM` を参照 |
| `3. Mode` | `base/*`(Light / Dark)。部品はここを使う |

用途ごとの割り当ては [`../foundations/color.md`](../foundations/color.md) の「2. 用途」。
primary-foreground は白(`grey/0`)で確定(2026-10-15)。`brand/primary-dark` の変数説明に残る「primary-foreground / on-primary」は古い記述。

## 4. フォント

- 日本語は **Noto Sans JP**、ブランドの欧文は **Lexend Deca**([`../foundations/typography.md`](../foundations/typography.md))。
- Figma(MCP 環境)では Hiragino Sans が使えない。キット由来の文字も含め Noto Sans JP にする。

## 5. GYYM 部品(ライブラリの「GYYM Components」ページ)

| 部品 | 中身 | 使用画面 |
|---|---|---|
| `GYYM/StatusBar`(Style=Light / Dark) | iOS ステータスバー(モック用) | 全画面 |
| `GYYM/AppTopBar` | ダークティール + ワードマーク(Lexend Deca)+ 右端アクション | C1 |
| `GYYM/NavBar` | ダークティール + 戻る + 中央タイトル + 右端テキストアクション | D4, D4'' |
| `GYYM/SectionHeader` | 見出し + 右端リンク | C1, C2 |
| `GYYM/FacilityCard` | 写真 16:9 + 距離ピル + お気に入り(shadcn Button)+ 施設名/アクティビティ/駅/ポイント | C1, C2 |
| `GYYM/CategoryTile` | 写真 + 暗幕(primary-dark 70%)+ 名称 | C1, C2 |
| `GYYM/TabItem`(State=Active / Inactive)/ `GYYM/TabBar` | ボトムタブ | C1, C2 |
| `GYYM/ActivityThumb`(State=Default / Selected / Partial) | shadcn Aspect Ratio を土台に Photo フレーム + 名称 + 枠線 + shadcn Checkbox の印 | D4'' |
| `GYYM/ActivityGroupRow`(Expanded × Selection=None/Partial/All) | shadcn Item + Checkbox + 開閉アイコン + 44×44 タップ領域 + Separator | D4'' |
| `GYYM/ActivityOptionRow` | shadcn Item + 字下げ Checkbox + Separator | D4'' |

shadcn の部品(Card, Button, Badge, Avatar, InputGroup, Select, Checkbox, Switch, Item, Separator, Aspect Ratio, Lucide アイコン)はキットのものをそのまま使う。

## 6. 部品を作る・使うときの注意

- **写真を差し替える部品**: 写真は「部品の中の別部品」ではなく、普通のフレームの塗りに入れる。Figma は variant を切り替えると、ネストしたインスタンスの塗りの上書きを引き継がないため(ActivityThumb で発生)。
- **variant 間で層の構成を揃える**: 表示 / 非表示の差だけにし、層の名前と順番を全 variant で同じにする。
- **透明度は変数の値に持たせる**: 塗りに変数を割り当てると塗りの不透明度が失われることがある。半透明が必要な色は `overlay/badge-dark` のように変数の値自体にアルファを持たせる。
- **shadcn Item を行に使うとき**: 背景が空だとライブラリ内で黒く描画されたため、`base/card` を明示する。
- **ラベルを持つ shadcn 部品を中に入れるとき**: 公開インスタンス(Expose)にして、配置した画面側からラベルとチェック状態を設定する。

## 7. 運用

- **公開と受け入れはデザイナーが手動で行う**(Plugin API では不可)。
- ライブラリの変更は**まとめてから**公開する。部品を 1 つ直すたびに公開しない。
- **何度も直しながら検討する画面**はライブラリのファイル内の専用ページで作り、固まったら公開して APP_Claudeテスト に置く。部品の差し替え程度の軽い作業は APP_Claudeテスト で行う。
- Figma を直接編集した場合、毎回の報告は不要(作業前に最新を読み直す)。ただし作業中の箇所・部品の削除や作り直し・リポジトリへの反映が必要な変更は伝える。
