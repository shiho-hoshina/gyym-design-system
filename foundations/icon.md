# アイコン(初稿・暫定)

- 正: Figma「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」
- 状態: **暫定**。色のルール(2026-10-29 [判断](../decisions/2026-10-29-icon-color.md))と、使うアイコンライブラリ・意味ごとのアイコン(2026-11-10 [判断](../decisions/2026-11-10-icon-statusbar-tabs-unification.md))を決めた。線の太さは未作成。

## 1. 色

### 基本: `base/muted-foreground`

アイコンの色は、特に決めがない限り `base/muted-foreground` にする。
補足の文字と同じ色にそろえて、アイコンが文字より目立たないようにする。

### 例外: `primary/400`(変数は `base/primary`)

次の部品のアイコンだけ `primary/400`(`#00CCA3`)にする。
Figma では `Primary/400` ではなく、Light / Dark のモードを持つ `base/primary` につなぐ(今はどちらのモードも Primary/400)。ダークで色を変えたくなったら `base/primary` 側で調整できるようにするため。

| 部品 | 対象 | 対象外 |
|---|---|---|
| Toggle | Default・Outline の全状態(Disabled を除く) | **Toggle Group** の中の Toggle は基本色のまま。**`Pressed` は塗り(`base/accent`)の上なので、文字と同じ `base/accent-foreground`**(2026-11-16) |
| Button | `Link` のアイコン。`Outline`・`Ghost` のアイコンだけのサイズの `Hover` | `Outline`・`Ghost` の `Default`・`Disabled` は primary にしない(下の「Button のアイコンの色」)。Default・Secondary・Destructive は、塗りの上の文字色(`primary-foreground` など)に合わせる。**お気に入りボタンは下の別ルール** |
| Tab bar(`GYYM/TabItem`) | 選択中のタブ(`State=Active`)。**アイコンとラベルの両方**を `base/accent-foreground` にする(背景 `base/accent` の上。2026-11-20 に `base/primary` から変更。[判断](../decisions/2026-11-20-floating-tabbar.md)) | 選択していないタブは基本色 |
| Select のメニュー(`Select Menu / Item`) | `Variant=Checkbox` の選んでいる印(`tick-02`)。Default・Hover・Hover (Translucent) のすべて(2026-11-20、ユーザーの判断) | 印のない行はアイコンなし。キットの初期は `base/popover-foreground`。国籍・都道府県の Drawer(B3-9)と時間の Select(D4)で使う |
| `GYYM/SearchInput` | 先頭の検索アイコン | クリア(×)とチップの ⊗ は基本色 |
| `GYYM/ActivityShortcut`(検索カードのアクティビティ) | アイコン(`State=Default`・`Selected` とも)(2026-11-13) | — |
| ポイント購入プランの特典の一覧(I11) | 特典の行の先頭のチェック(`tick-02`)(2026-11-13) | — |
| キットの `Empty`(空状態。2026-11-25 から結果の見出しには使わない) | `Empty Header` に入れるアイコン(2026-10-30)。**2026-11-17 から `base/accent-foreground`**: `Empty / Media` の薄い緑の背景の上なので、Toggle の `Pressed` と同じく背景の上の文字色に合わせる(ユーザーがライブラリで変更・公開)。アイコンを差し替えるとこの色が外れるので、差し替えたあとに付け直す | — |
| 詳細画面の写真がないときの「画像なし」(`image-not-found-01`、48px) | Primary/50 の背景の上(2026-11-16、[reservation.md](../patterns/reservation.md) 7 章) | — |

### 例外: `base/destructive`(2026-11-18、ユーザーの判断)

| 部品 | 対象 | 対象外 |
|---|---|---|
| 退会確認(N4-1)の「失うもの」の行(`Item` `Muted` の `Item / Media` `Icon`) | 失うものごとのアイコン(`coins-01`・`calendar-remove-01`・`heart-remove`・`gift`)。画面で `base/destructive` に上書きする。取り消せない操作で失うものを、灰色で淡々と見せると伝わらないため([判断](../decisions/2026-11-18-settings-components.md)) | ほかの画面の Item のアイコン。同じ役割(取り消せない操作の前に失うものを並べる)の画面を作るときだけ、この形をそろえて使う |

### キットの部品の初期の色(2026-11-17、ユーザーの判断)

- キットの部品の中のアイコンも、初期の色を上のルールに合わせる(画面で上書きせずに済むようにするため)。
- 2026-11-17 に、ライブラリで画面に使う部品(Alert・Avatar・Badge・Button・Card・Checkbox・Empty・Field・Input・Input Group・Item・Radio Group・Select・Switch・Tabs・Textarea・Toggle・Toggle Group)を点検した。塗りのない場所で `base/foreground` だったのは `Item / Media` の `Icon (Simple)` と `Item / Actions` の `Type=Icon` の 2 つだけで、`base/muted-foreground` に変えた。
- 塗りの上のアイコンはそのまま(`Item / Media` の `Icon`(`base/muted` の上)、`Select / Menu`(`base/popover` の上)は `base/foreground`)。
- Figma で部品の中のアイコンを替えるときは、`IconPlaceholder` のアイコン差し替えのプロパティ(`HugeIcon` など)で替える。アイコンの部品を直接差し替えると、部品が決めた色が引き継がれず、アイコンの部品の元の色(`base/foreground`)になる(H1 で起きた)。

### Button のアイコンの色(2026-11-18、ユーザーがライブラリで変更・公開)

ライブラリの Button の初期の色。画面ではこの色のまま使い、上書きしない(お気に入り ON を除く)。

| Variant | 文字付き(`default`・`sm`・`xs`・`lg`) | アイコンだけ(`icon`・`icon-sm`・`icon-xs`・`icon-lg`) |
|---|---|---|
| `Default` | `base/primary-foreground` | `base/primary-foreground` |
| `Secondary` | `base/secondary-foreground` | `base/secondary-foreground` |
| `Destructive` | `base/destructive` | `base/destructive` |
| `Outline` | `base/foreground`(文字と同じ色)。`Hover` は `default` が `base/primary`、ほかは `base/accent-foreground` | `base/muted-foreground`。`Hover` は `base/primary` |
| `Ghost` | `base/foreground`(文字と同じ色)。`Hover` は `base/accent-foreground` | `base/muted-foreground`。`Hover` は `base/primary` |
| `Link` | `base/primary` | — |

- 塗りのある Button のアイコンだけのサイズの `Disabled` は `custom/grey-400 dark:grey-500`。
- 以前のルール(Ghost・Link と、文字付きの Outline のアイコンは primary)はやめた。文字付きの Outline・Ghost は、アイコンを文字と同じ色にして 1 つのまとまりに見せる。アイコンだけの Outline・Ghost は、ほかのアイコンと同じ基本色にする。
- 例: I4 の「カードを追加」(Outline・`default`)は `base/foreground`、I8 の ⋮(Ghost・`icon-sm`)は `base/muted-foreground`。
- 2026-11-20 に画面ファイルを点検した(ユーザーがライブラリのアイコンだけの Outline・Ghost を `base/muted-foreground` にして公開したあと)。アイコンが `base/primary` だったのは 14 件。お気に入り ON の 9 件(C2・C2-2 の施設カード、F1)はそのまま残し、戻るボタンの 5 件(D1 の上部、D4-7・D4-9・D4-10・D4-11 の Drawer の上部)は画面での上書きを外して部品の初期の色に戻した(ユーザーの判断)。

### お気に入りのハート(2026-10-30、部品は 2026-11-13 に変更)

お気に入りボタンは、キットの **Button(`Variant=Outline`・`Size=icon-sm`、32px の白い丸)** の中のアイコンを差し替えて作る。GYYM 独自のボタン部品は作らない(2026-11-13 に `GYYM/FavoriteButton` を廃止。[判断](../decisions/2026-11-13-favorite-button-to-kit-button.md))。

| 状態 | Button の中のアイコン | 色 |
|---|---|---|
| OFF | 線のハート(HugeIcons `favourite`) | `base/muted-foreground`(2026-11-18 から Button Outline・icon-sm の初期の色なので、上書きはいらない) |
| ON | 塗りのハート(`GYYM/Icon/favourite-filled`、GYYM で作ったもの) | `base/primary`(線も塗りも) |

- Button Outline の中にあるが、Button の例外(primary)にはしない。OFF と ON の差をはっきりさせるため。
- **MUST**: カードや一覧の行・写真の上に置くお気に入りは、**どの画面でも上の Button(Outline・icon-sm)で置く**(TOP の施設カード、検索結果の店舗カード、お気に入り一覧 F1、施設詳細 D5 など)。ハートのアイコンを Button の外に直接置かない。色は上の表の 2 つだけにする(2026-11-10、2026-11-13 更新)。
  - OFF の `base/muted-foreground` は、以前は「画面で部品のアイコンの色を上書きしない」の例外として上書きしていた(2026-11-13)。2026-11-18 から部品の初期の色になったので、上書きはいらない。ON の `base/primary` は上書きする。

### 詳細画面の写真の上の戻るボタン(2026-11-16)

- D5・D6 の写真の上の戻るボタン(Button `Outline`・`icon-sm` の白い丸)の `arrow-left-02` は、Button Outline の例外(primary)にせず、**基本色の `base/muted-foreground`** にする(ユーザーの判断)。隣のお気に入り(OFF)と色をそろえ、写真の上で白い丸のボタンが 2 つ同じ調子に見えるようにするため。
  - 2026-11-18 から Button Outline・icon-sm の初期の色が `base/muted-foreground` になったので、画面での上書きはいらない(部品のまま)。
  - スクロール時のヘッダー(`GYYM/AppBar` の `Type=Sub`・`Scroll=Scrolled`)の戻る(Button `Ghost`・`icon-lg`)も `base/muted-foreground`(2026-11-18 から Ghost のアイコンだけのサイズの初期の色)。
  - `GYYM/FacilityCard`・`GYYM/ShopCard` の中にはこの Button が入っているので、カードを置くときは中の Button のアイコンを差し替えて OFF / ON を切り替える。
  - 理由: HTML モックから取り込んだ F1 で、ハートのアイコンを直接置き、旧デザインのピンクが残っていた。形・大きさ(32px の白い丸)・色を TOP とそろえるため。

### Alert のアイコン(2026-11-16)

- Alert のアイコンは、背景の上の**タイトルの色**に合わせる(案内 = info/800、注意 = warning/800、エラー = `base/destructive`。ダークモードは各色の 300)。「塗りの上のアイコンは、その背景の上の文字色に合わせる」の当てはめ。

### クリアボタン(×)(2026-11-16)

- 入力した内容や選んだものを消す × のボタン(Button `Ghost`・`icon-lg` の `cancel-01`。例: E4 の第 1・第 2 希望)は、Button Ghost の例外(primary)にせず、**基本色の `base/muted-foreground`** にする(ユーザーの判断)。
- 2026-11-18 から Button Ghost のアイコンだけのサイズの初期の色が `base/muted-foreground` になったので、上書きはいらない(部品のまま)。

### 評価の星(2026-11-13)

星を並べて評価を表すところ(レビューの投稿・詳細・一覧・編集 G1〜G3 など)は、上の基本色・例外とは別に、次の色にする。

| 状態 | 色 |
|---|---|
| 塗った星(評価に入る星) | `base/secondary`(線も塗りも) |
| 空の星(評価に入らない星) | **塗りの星**にして、Input と同じ 2 枚の塗り: `base/input` + その上に `alpha/50`(不透明度 50%)。線も同じ。2026-11-19 に線だけの星(`base/muted-foreground`)から変更(ユーザーの判断。入力欄の部品と色をそろえるため) |

- 店舗カード・お気に入り(F1)・ランキング(L2)の評価のように、**星 1 つを数字の横に添える(目を引くための)星も、塗った星と同じ `base/secondary`(線も塗りも)**にする(2026-11-19、ユーザーの判断。それまでは基本色の `base/muted-foreground` の線だけの星だった)。ライブラリの `GYYM/ShopCard` も直した。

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

## 2. 使うアイコン(2026-11-10)

- **MUST**: アイコンは Luma ライブラリの **HugeIcons**(「HugeIcons」ページ、`HugeIcon / <名前>`)から選ぶ。Lucide など、ほかのアイコンライブラリや手描きの SVG は使わない。
  - **MUST**: HugeIcons になくて必要なアイコンは、新しく作り、**Luma ライブラリに `GYYM/Icon/<名前>` の部品として保存して公開してから**画面で使う。画面の中で直接描いたり、ほかのライブラリから持ってきたりしない(今あるのは塗りのハート `GYYM/Icon/favourite-filled` だけ)。
    - 作るときは HugeIcons と同じ見た目にそろえる(24px の枠、線の太さ・角の丸みを HugeIcons に合わせる)。色は変数につなぐ。
    - 作ったら、下の対応表と [figma/library.md](../figma/library.md) の GYYM 部品の表に足す。
  - キットの部品の中に Lucide が入っていたら、同じ意味の HugeIcons に差し替える(2026-11-10 に `GYYM/StatusBar` と `GYYM/AppBar` を差し替えた)。
- **MUST**: 同じ意味には、どの画面でも同じアイコンを使う。新しい画面では下の表から選び、表にない意味を使ったら表に足す。

| 意味 | HugeIcons | メモ |
|---|---|---|
| 戻る | `arrow-left-02` | `GYYM/AppBar` の中 |
| 次へ・一覧の行の右端 | `arrow-right-01-round` | 20px |
| 閉じる・取り消す(×) | `cancel-01` | |
| 追加(+) | `add-01` | |
| チェック(線だけ) | `tick-02` | |
| 完了・できること(丸のチェック) | `checkmark-circle-02` | |
| 検索 | `search-01` | |
| 日付・予約 | `calendar-03` | |
| 予約なし(空の状態) | `calendar-remove-02` | TOP(C2)の「予約中」の空の状態。32px |
| 時間・ポイントの期限 | `clock-01` | |
| 駅・最寄り駅 | `train-01` | お気に入り(F1)の施設の行で、駅名の左に 14px(幅 `width/w-3,5`・高さ `height/h-3,5` の変数につなぐ)・`base/muted-foreground`(2026-11-24) |
| 待ち・審査中 | `hourglass` | |
| 読み込み中 | `loading-03` | |
| 通知 | `notification-01` | `GYYM/AppBar` の中 |
| 設定 | `setting-07` | |
| パスワード・ロック | `square-lock-02` | |
| メール | `mail-01` | |
| 支払い・カード | `credit-card` | |
| ユーザー・アカウント | `user` | **同じ名前の部品が 2 つある**。`GYYM/TabBar` のマイページと同じもの(key `a86f62b4…`)を使う |
| 編集 | `pencil-edit-02` | |
| レビューを書く | `message-edit-01` | Claude の判断で選んだ |
| 評価の星 | `star` | 線と塗りの両方を色にする(塗りの星にする) |
| お気に入り | `favourite`(OFF)/ `GYYM/Icon/favourite-filled`(ON) | 画面には Button(Outline・icon-sm)の中に入れて置く(1 章) |
| 画像なし(写真がないとき) | `image-not-found-01` | 詳細画面の写真の枠。48px・`base/primary` |
| 共有 | `share-08` | |
| その他のメニュー(縦の三点) | `more-vertical` | |
| 情報・補足 | `information-circle` | |
| 注意(三角) | `alert-02` | |
| エラー(丸) | `alert-circle` | |
| ステータスバー | `full-signal` / `wifi-01` / `battery-full` | `GYYM/StatusBar` の中 |

- 表の「意味」は Claude が HTML モックの SVG から読み取って決めたもの。違う意味のアイコンに見えたら直す。

### 大きさ

- 基本は 20px(一覧の行・ボタンの中)、ボタン `icon-sm` の中は 16px、ボトムタブは 24px。
- 空の状態・完了画面などで大きく見せるアイコンは 32 / 48 / 64 / 80px から選ぶ。
- アイコンの外側の枠と、中の絵の大きさがずれないようにする(HTML から取り込んだときは、枠より絵が小さいことがあった)。

## 3. 未決事項

- [ ] アイコン専用の変数を作るか(作る場合は Light / Dark で値を分けるか)
- [ ] `primary/400` を使う部品の追加(ほかの画面 UI を検討しながら決める)
- [ ] ダークの画面での見え方の確認
- [x] `primary/400` のアイコンの、白背景でのコントラスト(2.07)→ GYYM の基準 2.0:1 を満たす([2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))。小さいアイコンで見えにくくないかは、実機で確認する
- [x] 使うアイコンライブラリ → HugeIcons(2 章、2026-11-10)
- [ ] 線の太さ(今は HugeIcons の標準のまま)
