# アイコンの色は muted-foreground を基本にし、一部の部品だけ primary/400 にする(2026-10-29)

- 決定者: shiho-hoshina。対象外の範囲(塗りの上のアイコンなど)と、部品の中のどのアイコンを対象にするかは Claude が提案
- 影響: [foundations/icon.md](../foundations/icon.md)(新規)、[foundations/color.md](../foundations/color.md)
- 対象: Figma ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」、画面ファイル「APP_Claudeテスト」の「TOP・検索」ページ

## 決めたこと

1. アイコンの色は `base/muted-foreground` を基本にする。
2. 次の部品だけ、例外として `primary/400` にする(2026-10-29 時点の想定。今後増える見込み)。
   - Toggle(Toggle Group は除く)
   - Button のアイコン
   - Tab bar の選択中のタブ
   - `GYYM/SearchInput`
3. アイコン専用の変数を作るかどうかは決めていない。今は既存の用途の変数につなぐ。例外の色は `Primary/400` ではなく `base/primary`(Light / Dark とも Primary/400)につなぐ(同日に変更。最初は `Primary/400` に直接つないでいたが、ダークの色を後から変えられるようにするため)。

## 部品ごとの決め方(Claude の提案)

| 部品 | primary/400 にしたもの | そのままにしたもの |
|---|---|---|
| Button | Outline・Ghost・Link(Disabled 以外)のアイコンとローディング | Default・Secondary・Destructive(塗りの上なので、文字と同じ色) |
| Toggle | Default・Outline の全状態(Disabled 以外)。Pressed は primary/500 から変更 | Disabled |
| `GYYM/TabItem` | `State=Active` | `State=Inactive` |
| `GYYM/SearchInput` | 先頭の検索アイコン | クリア(×)、チップの ⊗(基本色に変更) |

- 塗りの上や写真の上に載るアイコン(ステータスバー、ブランド色のヘッダー、Checkbox のチェック、施設カードの写真の上など)は、このルールの対象外にした。背景の上の文字色に合わせる。
- [2026-10-18 の判断](2026-10-18-luma-color-and-component-updates.md)で決めた「Toggle Pressed の文字・アイコンは Primary/500」のうち、**アイコンだけ**を primary/400 に変えた。文字の色は変えていない。

## Figma で直したところ

- ライブラリ: Button(Outline・Ghost・Link の 58 バリアント)、Toggle(Disabled 以外の 24 か所)、`GYYM/TabItem` と `GYYM/TabBar` の選択中のタブ、`GYYM/SearchInput` のクリア(×)
- 画面ファイル(TOP・検索ページの TOP / 検索UI / 検索結果一覧 / キーワード検索(サジェスト)):
  - primary/400 にした: Button のアイコン(戻る、もっと見る など)、Toggle、選択中のタブ、SearchInput の検索アイコン
  - muted-foreground にした: 人気アクティビティのタイル、Item・Empty のアイコン(これまで foreground か primary/400 だった)
- TOP の検索バー(部品になっていない手作りのもの)と、検索結果一覧の検索欄の検索アイコンは、SearchInput と同じ扱いで primary/400 のまま残した。

## 理由

- アイコンが文字より目立つと画面がにぎやかになるので、基本は補足の文字と同じ色にそろえる。
- 押せる部品(ボタン・トグル)と、いまいる場所(タブ)、検索の入り口だけをブランド色にすると、目立たせたいところが絞られる。

## 開発への注意

- shadcn の Button(`outline`、`ghost`、`link`)はアイコンが文字と同じ色(`currentColor`)になる。アイコンだけ primary にするには、`[&_svg]:text-primary` のような指定が要る(予測: 実装の書き方はチームで決める)。

## 追記: お気に入りのハート(2026-10-30)

- 決定者: shiho-hoshina
- 施設カードのお気に入りボタンは、Button Outline の中でも例外(primary)にしない。OFF は線のハートを `base/muted-foreground`、ON は塗りのハートを `base/primary` にする。
- 塗りのハートはアイコンライブラリにないので、`GYYM/Icon/favourite-filled` として作った。部品は `GYYM/FavoriteButton`(Favorited=Off / On)。

## 追記: 空状態(Empty)のアイコン(2026-10-30)

- キットの `Empty` の `Empty Header` に入れるアイコンは、例外として `base/primary` にする。2026-10-29 に muted-foreground にしたもの(上の「Figma で直したところ」)から変更。
- 使っている場所: TOP の予約中の施設(CalendarX2)・よく行く施設(History)の空状態([patterns/home.md](../patterns/home.md))。

## 追記: 検索カードのアクティビティのアイコン(2026-11-13)

- 決定者: shiho-hoshina
- `GYYM/ActivityShortcut` のアイコンは、例外として `base/primary` にする。検索の入り口(`GYYM/SearchInput` の検索アイコン)と同じ扱い。
- 経緯: 部品の説明文は「基本色(muted-foreground)」、実際の色は `base/primary` で食い違っていた。実際の色を正とし、説明文を直した。

## 追記: 評価の星とプランの特典のチェック(2026-11-13)

- 決定者: shiho-hoshina
- 星を並べて評価を表すところは、塗った星を `base/secondary`、空の星を `base/muted-foreground` にする(例外)。それまでの画面は空の星が `base/border` だった。店舗カードの評価のように星 1 つを数字に添えるだけのものは、基本色のまま(Claude の解釈)。
- ポイント購入プラン(I11)の特典の行の先頭のチェックは、例外として `base/primary` にする。
- きっかけ: Native APP ‐ Renewal の全画面のアイコンを点検した結果(2026-11-13)。
