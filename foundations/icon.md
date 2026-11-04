# アイコン(初稿・暫定)

- 正: Figma「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」
- 状態: **暫定**。色のルールだけ先に決めた(2026-10-29 [判断](../decisions/2026-10-29-icon-color.md))。形・サイズ・線の太さは未作成。

## 1. 色

### 基本: `base/muted-foreground`

アイコンの色は、特に決めがない限り `base/muted-foreground` にする。
補足の文字と同じ色にそろえて、アイコンが文字より目立たないようにする。

### 例外: `primary/400`(変数は `base/primary`)

次の部品のアイコンだけ `primary/400`(`#00CCA3`)にする。
Figma では `Primary/400` ではなく、Light / Dark のモードを持つ `base/primary` につなぐ(今はどちらのモードも Primary/400)。ダークで色を変えたくなったら `base/primary` 側で調整できるようにするため。

| 部品 | 対象 | 対象外 |
|---|---|---|
| Toggle | Default・Outline の全状態(Disabled を除く) | **Toggle Group** の中の Toggle は基本色のまま |
| Button | Outline・Ghost・Link のアイコン(Disabled を除く) | Default・Secondary・Destructive は、塗りの上の文字色(`primary-foreground` など)に合わせる。**お気に入りボタン(`GYYM/FavoriteButton`)は下の別ルール** |
| Tab bar(`GYYM/TabItem`) | 選択中のタブ(`State=Active`) | 選択していないタブは基本色 |
| `GYYM/SearchInput` | 先頭の検索アイコン | クリア(×)とチップの ⊗ は基本色 |
| キットの `Empty`(空状態) | `Empty Header` に入れるアイコン(2026-10-30) | — |

### お気に入りのハート(`GYYM/FavoriteButton`、2026-10-30)

| 状態 | アイコン | 色 |
|---|---|---|
| OFF(`Favorited=Off`) | 線のハート(HugeIcons `favourite`) | `base/muted-foreground` |
| ON(`Favorited=On`) | 塗りのハート(`GYYM/Icon/favourite-filled`、GYYM で作ったもの) | `base/primary`(線も塗りも) |

- Button Outline の中にあるが、Button の例外(primary)にはしない。OFF と ON の差をはっきりさせるため。

- この表は 2026-10-29 時点の想定。ほかの画面を作る中で増える見込み。増やすときはこの表と[判断の記録](../decisions/2026-10-29-icon-color.md)を更新する。
- アイコン専用の変数(例: `icon/default`、`icon/accent`)を作るかどうかは未決。今は既存の用途の変数(`base/muted-foreground`、`base/primary`)につなぐ。パレットの変数(`Primary/400` など)には直接つながない。

### ライト / ダーク

| | Light | Dark |
|---|---|---|
| 基本(`base/muted-foreground`) | grey/500 `#6B736F` | grey/400 `#9AA29E` |
| 例外(`base/primary`) | Primary/400 `#00CCA3` | Primary/400 `#00CCA3` |

- 例外の色はダーク背景(grey/900)でコントラスト約 9.0 で問題ない。
- 以前は Toggle がダークで別の色(`custom/primary-400 dark:input` など)だった。ダークでも primary/400 にそろえた。ダークの画面はまだないので、見た目は確認していない。

### このルールの外にあるもの

塗りの上や写真の上に載るアイコンは、上のルールではなく、その背景の上の文字色に合わせる。

- primary・secondary・destructive の塗りの上(Button Default など、Checkbox のチェック): 各 `*-foreground`
- ブランド色のヘッダー・ステータスバー: `custom/primary-foreground dark:foreground` など(2026-10-18 に `custom/header-brand-foreground` から改名)
- 写真の上に直接載るアイコン: 白系(施設カードの距離のバッジなど)。施設カードのお気に入りは白い丸ボタン(Button Outline)の中なので、上の「お気に入りのハート」のルール
- 状態を表すアイコン(Alert の destructive など): その状態の色
- ロゴ: [color.md](color.md) のロゴの色

## 2. 未決事項

- [ ] アイコン専用の変数を作るか(作る場合は Light / Dark で値を分けるか)
- [ ] `primary/400` を使う部品の追加(ほかの画面 UI を検討しながら決める)
- [ ] ダークの画面での見え方の確認
- [x] `primary/400` のアイコンの、白背景でのコントラスト(2.07)→ GYYM の基準 2.0:1 を満たす([2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))。小さいアイコンで見えにくくないかは、実機で確認する
- [ ] 形・サイズ・線の太さ・使うアイコンライブラリ
