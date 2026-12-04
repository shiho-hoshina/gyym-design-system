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
| `GYYM/PageHeading`(Align=Left / Center) | 画面の大見出し(h1)+ 説明文。1 画面に 1 つまで、`Main` の先頭に置く。見出し `text-xl/leading-normal/bold`・`base/foreground`、説明文 `text-sm/leading-normal/normal`・`base/muted-foreground`、間 8(`spacing/2`)。`Left`: ほかの中身が左揃えの画面(E3・E5・I6・I15・M3・M6)、アイコンなし。`Center`: 見出し・説明文・ボタンだけの画面(A2・A6・B4)、見出しの上にキットの `Empty / Media`(Type=Icon、公開インスタンス、見出しとの間 16 `spacing/4`)。プロパティ: `Title`・`Description`(文字)、`Show Description`、`Show Icon`(Center だけ)。幅 343px、画面では幅いっぱい(Fill)。「Section Header」セクション。2026-11-27 に追加・公開([判断](../decisions/2026-11-27-heading-styles.md))。Center のアイコンは、画面で `Empty / Media` の中の `IconPlaceholder` の中の HugeIcon を差し替える。見出しの下に太字の文(必ず読んでほしいこと)が続くときは、`Stack`(間 8)に PageHeading(`Show Description` オフ)・太字の文・説明文を並べる(E5-3) |
| `GYYM/SectionHeader` | 見出し + 右端リンク | C1, C2 |
| `GYYM/FacilityCard` | 写真 16:9 + 距離ピル + お気に入り(shadcn Button)+ 施設名/アクティビティ/駅/ポイント | C1, C2 |
| `GYYM/CategoryTile` | 写真 + 暗幕(primary-dark 70%)+ 名称 | C1, C2 |
| `GYYM/TabItem`(State=Active / Inactive)/ `GYYM/TabBar` | ボトムタブ | C1, C2 |
| `GYYM/ActivityThumb`(State=Default / Selected / Partial) | shadcn Aspect Ratio を土台に Photo フレーム + 名称 + 枠線 + shadcn Checkbox の印 | D4'' |
| `GYYM/ActivityGroupRow`(Expanded × Selection=None/Partial/All) | shadcn Item + Checkbox + 開閉アイコン + 44×44 タップ領域 + Separator | D4'' |
| `GYYM/ActivityOptionRow` | shadcn Item + 字下げ Checkbox + Separator | D4'' |

shadcn の部品(Card, Button, Badge, Avatar, InputGroup, Select, Checkbox, Switch, Item, Separator, Aspect Ratio, Lucide アイコン)はキットのものをそのまま使う。
- 例外: 入力系の部品(Input・InputGroup・InputOTP・Select・Combobox・Date Picker・Time Picker)とメニューの行の高さを、キットの 36px から 44px にした(Select の sm は 32 → 36)。Button の高さも xs 32 / sm 36 / default 44 / lg 48 に上げた。入力欄の左右の余白は 16px(`spacing/4`。Combobox / Item は右 8px、Multiple は 6px のまま)。2026-11-19。[判断](../decisions/2026-11-19-input-height-44.md)
- 例外: `Badge` に `Variant=Fitness`・`Variant=Wellness` を足し、`Outline` の文字を grey/600(`custom/grey-600 dark:grey-300`)、アイコンを `base/muted-foreground` にした(2026-11-13。[badge-and-chip.md](../components/badge-and-chip.md))。

## 6. 部品を作る・使うときの注意

- **写真を差し替える部品**: 写真は「部品の中の別部品」ではなく、普通のフレームの塗りに入れる。Figma は variant を切り替えると、ネストしたインスタンスの塗りの上書きを引き継がないため(ActivityThumb で発生)。
- **写真の上に置くバッジの角丸**: カードの写真の上に置くバッジ(FacilityCard の距離バッジ)だけ、左上の角丸を 14px にする。ほかの場所のバッジはキットの角丸のまま。写真の上に置くときだけのイレギュラー(2026-10-30)。
- **バリアントを複製したら、プロパティの結び付けを確認する**: Plugin API でバリアントを複製すると、文字・表示切り替え・スロットのプロパティとの結び付けが外れることがある(2026-10-30、GYYM/SearchInput の Outline / Empty で発生)。
- **variant 間で層の構成を揃える**: 表示 / 非表示の差だけにし、層の名前と順番を全 variant で同じにする。
- **透明度は変数の値に持たせる**: 塗りに変数を割り当てると塗りの不透明度が失われることがある。半透明が必要な色は `overlay/badge-dark` のように変数の値自体にアルファを持たせる。
- **shadcn Item を行に使うとき**: 背景が空だとライブラリ内で黒く描画されたため、`base/card` を明示する。
- **ラベルを持つ shadcn 部品を中に入れるとき**: 公開インスタンス(Expose)にして、配置した画面側からラベルとチェック状態を設定する。

## 7. 運用

- **公開と受け入れはデザイナーが手動で行う**(Plugin API では不可)。
- ライブラリの変更は**まとめてから**公開する。部品を 1 つ直すたびに公開しない。
- **何度も直しながら検討する画面**はライブラリのファイル内の専用ページで作り、固まったら公開して APP_Claudeテスト に置く。部品の差し替え程度の軽い作業は APP_Claudeテスト で行う。
- Figma を直接編集した場合、毎回の報告は不要(作業前に最新を読み直す)。ただし作業中の箇所・部品の削除や作り直し・リポジトリへの反映が必要な変更は伝える。

## 8. Luma 版ライブラリ(2026-10-16〜・アプリの画面用の現行)

1〜7 は Vega 版の内容。アプリの画面(Native APP ‐ Renewal(旧 APP_Claudeテスト)の `GYYM_TOP_App_Luma_*`、検索一覧の「Luma版」)は Luma 版で作る。
色と部品の変更の経緯は [2026-10-18 の判断](../decisions/2026-10-18-luma-color-and-component-updates.md)。

### ファイル

| ファイル | 役割 | URL |
|---|---|---|
| for GYYM_shadcn/ui kit for Figma - Luma - May 2026 | ライブラリ(現行)。GYYM 部品は「GYYM」ページ | https://www.figma.com/design/ZTiuVUbqN6gMReSmKhSPjw |
| Native APP ‐ Renewal(旧名 APP_Claudeテスト) | 画面を描くファイル(リニューアルの画面)。ページは A. 認証〜N. 設定 | https://www.figma.com/design/4FMajNT5c3GvM7H8muWDGE |

### 画面ファイルの触らないセクション(大前提)

- **MUST**: 画面ファイルの「old」「検討」「参考」のセクションの中にあるアートボードは**変更しない**(読むのはよい)。
- 全ページをまとめて点検・修正するときも、これらのセクションの中は対象から外す。
  - 理由: 過去の版・検討中の案・参考の画面を残しておく場所で、今のルールに合わせて直すと記録の意味がなくなるため。

### 画面・部品を作る前に読む文書

新しい画面や部品を作る前・直す前に、該当の文書を読み、そのルールに沿って作る。文書と手元の画面が食い違ったら、**文書(このリポジトリ)が正**。

| 作るもの | 読む文書 |
|---|---|
| 色(アイコン以外も) | [foundations/color.md](../foundations/color.md) |
| アイコン(色・使うアイコン・大きさ) | [foundations/icon.md](../foundations/icon.md) |
| 文字・余白・角丸 | [foundations/typography.md](../foundations/typography.md)、[foundations/layout.md](../foundations/layout.md)、[foundations/shape-and-elevation.md](../foundations/shape-and-elevation.md) |
| 文言 | [foundations/writing.md](../foundations/writing.md) |
| 部品の使い分け | [components/](../components/README.md)、このファイル |
| 画面・フロー | [patterns/](../patterns/)(ナビゲーション、検索、予約 など) |
| iOS らしさ | [platform/native-app/ios/](../platform/native-app/ios/) |

作業中に新しいデザインの判断をしたら、該当の文書と [decisions/](../decisions/README.md) に日付と理由を書き足す。

### GYYM 部品(Luma の「GYYM」ページ)

| 部品 | 中身 |
|---|---|
| `GYYM/StatusBar`(Background=Default / Brand / Overlay) | ステータスバーのイメージ(44px)。画面のライト／ダークに自動で追従。**全画面で Brand。スクロールしてヘッダーが白くなったときだけ Default**([navigation.md](../patterns/navigation.md) 3 章)。`Overlay` は白い文字/アイコンで、背景は濃い半透明(`overlay/status-bar`(grey/900 の 40%)。2026-11-16 に背景なしから変更)で、写真をステータスバーの裏まで広げる画面(施設詳細 D5 のスクロール前)だけで使う(2026-11-13 追加)。2026-11-10 にアイコンを HugeIcons(`full-signal` / `wifi-01` / `battery-full`)に差し替え |
| `GYYM/AllPhotosButton` | 詳細画面の写真が 7 枚以上のときだけ、写真の右下に出す「すべての写真（枚数）」ボタン。背景 `overlay/badge-dark`、文字は白(`custom/primary-foreground dark:foreground`)の 10px(`text-2xs/leading-normal/medium`)、矢印なし、左右 8px・上下 4px、角丸 `rounded-full`。文字は `Label` プロパティ。GYYM ページの `Media` セクション。2026-11-16 に追加・同日に小さくした。**実装は次のフェーズ**([reservation.md](../patterns/reservation.md) 7 章) |
| `Alert`(キット。Variant=Default / Warning / Destructive) | **2026-11-16 に GYYM 用に変えた**: `Default` を案内(info の色)にし、注意の `Warning` を足した。`Destructive` はダークモードの背景・枠線を付け替えた。**`Warning` だけ、中身の `Flex` がスロットではなく普通の枠**(複製したときに、スロットの中の文字がプロパティ(`Title Text` など)から外れたため、枠に置き換えてつなぎ直した。2026-11-16)。`Warning` では `Flex` のスロットに中身を差し込めない。キットの見本のうち、注意の色を画面で上書きしていた 2 つは `Warning` に置き換えた。色は [color.md](../foundations/color.md) 2 章「Alert の色」。使い分けは [card-and-list.md](../components/card-and-list.md) 0-5 |
| `GYYM/CardBrand`(Brand=Visa / Mastercard) | 支払いカードのブランドのロゴ(48×31)。各ブランドの公式ロゴの画像を塗りに入れた長方形(`logo_visa`・`logo_Mastercard`)。お支払い方法の一覧(I8)の `Item / Media` の位置に置く。`Media` セクション。2026-11-18 に追加(Claude が仮の文字の印で作り、公開前にユーザーがロゴの画像に置き換えて公開。[判断](../decisions/2026-11-18-points-payment-components.md))。部品の説明文も同日にロゴの画像の説明に直した(次の公開で反映) |
| `GYYM/PlanChoice`(Active=On / Off) | 定期購入のプランなどを 1 つ選ぶカード。キットの `RadioButton`(`Type=Box`・`Control Placement=End`)と同じ塗り・枠線・角丸・余白(変数はキットの部品からそのまま付けた。選択中の枠線は 2026-11-27 から `custom/primary-300 dark:primary-400`。[判断](../decisions/2026-11-27-radio-box-active-border.md))で、右上にキットの RadioButton(`Type=Default`、ラベル・説明なし)の丸を入れた。中身はプラン名(`text-base/leading-normal/bold`。2026-11-27 に text-lg から変更、[判断](../decisions/2026-11-27-item-card-title.md))、価格(`text-xl/leading-normal/bold` + 「(税込) / 月」`text-xs`)、付与ポイント(`text-sm/leading-normal/normal`・`base/muted-foreground`)。プロパティ: `Plan Name`・`Price`・`Points`(文字)、`Show Current`(プラン名の上に「利用中」の Badge `Default`)、`Show Description` / `Description`(プラン名の下のキャッチコピー。`text-xs/leading-normal/normal`・`base/muted-foreground`。初期はオフ。2026-12-01 に追加、[判断](../decisions/2026-12-01-points-plans-from-production.md))。幅 343px で、画面では幅いっぱい(Fill)にする。`Forms` セクション(2026-11-18 に新設。Filter と Icons の間)。I11 で使う。2026-11-18 に追加([判断](../decisions/2026-11-18-choose-component-by-interaction.md)) |
| `GYYM/CarouselIndicator`(Count=2〜6) | 写真のカルーセルの位置を示す点(6px、間 6px `spacing/1-5`)。今の写真は `base/primary`、ほかは `base/background`。幅は点の数に合わせる(Hug)。**D1 の店舗カード(`GYYM/ShopCard` の中)と詳細画面(D5)で同じ部品**(2026-11-16。ShopCard の中の手作りの点もこの部品に置き換えた)。今のフェーズは 5 枚までなので `Count=2〜5` を使う(`Count=6` は次のフェーズの検討用)。**コードの名前も `CarouselIndicator`**(モックの class `.carousel-indicator`。2026-11-16 に `.carousel-dots` から改名。実装の名前も揃えてもらう)。`Media` セクション |
| `GYYM/AppBar`(Type=Home / Sub × Scroll=Default / Scrolled) | 上部のアプリバー。Sub は戻る + タイトル(左揃え。2026-11-13 に中央から変更。左の余白 16px、左の枠 32px は `Show Back` と一緒に消える。戻るのボタンは枠からはみ出して左から 4px に置く。タイトルは戻るありで 52px、なしで 16px から)+ 右側(テキストのアクション `Show Action`、お気に入り `Show Favorite`)。**`Show Favorite`(初期値 OFF)は 2026-11-13 に追加**: 右側に Button Outline・icon-sm(`favourite`、muted-foreground)を出す。ON にするときは画面でアイコンを `GYYM/Icon/favourite-filled`(`base/primary`)に差し替える。高さは 57px で固定。タイトルは 16px・1 行 → 14px・2 行以内 → 12px・2 行以内 → 10px・3 行以内 → 10px・3 行目の最後で省略、の順で収める。部品の設定は 16px(`text-base/leading-normal/bold`)・最大 3 行・末尾省略で、14px・12px・10px は画面のインスタンスでテキストスタイルを変える([navigation.md](../patterns/navigation.md) 3 章) |
| `GYYM/Header`(State=LoggedOut / LoggedIn × Scroll=Top / Scrolled) | ロゴ + 右側のアイコンボタン、ログイン後は保有ポイント(コインのアイコン + Points プロパティ) |
| `GYYM/Logo`(Color=Default / OnBrand) | ワードマーク。ダークでは #00F8C6 |
| `GYYM/FacilityCard` | 写真 16:9 + 施設名(1 行)/ アクティビティ / 駅 / ポイント。幅 256px。表示切り替え: `Show Activity`、`Show Last Visit`(よく行く施設の「前回：…」)、`Show Distance`(近くの施設で、指定エリアからの距離)、`Show Action`(「同じ内容で予約」など)。2026-10-29 に追加。2026-10-30: 距離は写真の左上のバッジに変更(Badge Default・枠線なし、背景 `overlay/badge-dark` = grey/900 74%、文字とアイコンは白 `grey/0`、左にエリアのアイコン `location-01`。文字は距離だけ(例: 350m)で、`DistanceBadge` の Badge Text で変える。左上の角丸だけ 14px)。写真の右上にお気に入りボタン(`Show Favorite`、全カードで表示)。2026-11-13 から中身はキットの Button(Outline・icon-sm)。インスタンスの中の Button のアイコンを差し替えて Off / On を切り替える(それまでは `GYYM/FavoriteButton`) |
| `GYYM/TabItem`・`GYYM/TabBar` | ボトムタブ。ラベルは `text-2xs/leading-none/*`。2026-11-20 から浮いた角丸のバー(外枠は透明、左右 16px・上 8px の余白、バーは `base/card`・枠線 `custom/grey-100 dark:border`(2026-11-27 に `base/border` から変更。[判断](../decisions/2026-11-27-tabbar-border-grey-100.md))・`rounded-full`・`shadow/lg`、高さ 98px)。選択中は `base/accent` の角丸の背景 + `base/accent-foreground`([判断](../decisions/2026-11-20-floating-tabbar.md)) |
| `GYYM/SearchInput`(Variant=Default / Outline × State=Empty / Empty Focus / Default / Focus / Typing / Typing Scrolled / Filled) | キーワード入力欄。高さ 44px。**プレースホルダー(「エリア、アクティビティ、キーワード」)はチップが 0 件のときだけ表示**(State=Empty / Empty Focus)。チップがあるときは出さない。プレースホルダーは `Placeholder` プロパティ、入力した言葉は `Keywords` スロットの中の文字(`Keyword`)。**チップは用意されたマスタデータを選んだときだけ使い、自由入力の言葉は Keyword で表示する。キーワードは語数に制限をかけず、続くときは 12px 空けて並べる**(スロットの中の Keyword を複製して増やす)。**全体は常に左寄せ(チップやキーワードの数で右に寄らない)。はみ出して入力位置が隠れそうなときだけ横スクロールし、先頭側を左の外へ流す**。Figma では収まる間は `Typing`、はみ出したときは `Typing Scrolled`(スクロールした瞬間の絵。内部が右揃えなのは描画の都合で、実装で右寄せにする意味ではない)。条件のチップ(Combobox の Multiple Selection Item、元の高さ 32px のまま)とキーワードを 1 行で横スクロール。**背景は置き場所で使い分ける**: `Variant=Default`(背景 `base/input`、グレー)は検索条件のドロワー(D4、`GYYM/Drawer`)の中だけ。`Variant=Outline`(背景 `base/background`、白 + 枠線 `base/input`)は TOP の検索カードと検索結果一覧。2026-10-30 |
| `GYYM/Drawer` | 下から出るドロワー(検索条件、1 つを選ぶ一覧)。Header / Content / Footer はスロット。高さは検索条件なら上から 24px まで、選ぶ一覧なら中身に合わせて上から 120px まで([selection.md](../components/selection.md)「Drawer の高さ」) |
| `GYYM/ShopCard` | 検索結果一覧の店舗カード。写真 2 枚 + 点のインジケーター + お気に入り(キットの Button Outline icon-sm。2026-11-13 に `GYYM/FavoriteButton` から戻した)/ 店舗名・評価・アクセス / PlanList スロット(`GYYM/PlanItem` を最大 3 件)/ フッター「すべてのプランを見る（総件数）」(`Show Footer`)。仕様は [patterns/search-filter.md](../patterns/search-filter.md) 3-3 |
| `GYYM/PlanItem`(Type=Schedule / Ticket) | 店舗カードの中のプラン行。写真 100×112px 固定(上段の最小の高さ 112px、バッジ 2 行 + プラン名 2 行のときだけ 138px)+ バッジ・プラン名・時間とポイント。Schedule は時間の枠(最大 5 +「もっと見る」、横スクロール)、Ticket は「残n席」+「入場チケットを購入する」。最後の行は `Show Divider=false`。仕様は 3-4 |
| `GYYM/TimetableItem` | お気に入りのタイムテーブル(F2)の行。写真 64×64px(`rounded-xl`)+ 施設名(`text-base/leading-normal/bold`・2 行まで・末尾省略)+ プログラム名(`text-xs/leading-normal/normal`・`base/muted-foreground`・1 行・末尾省略)/ 下の段に 日時・ポイント(数字 +「pt」)・残席(「残」+ 数 +「席」)を 14px 間隔で並べ(すべて `text-sm/leading-normal/bold`、幅は中身に合わせる)、右端に予約の Button(`Default`・`xs`)。文字のプロパティ: `Name`・`Program`・`Date`・`Points`(数字だけ)・`Seats`(席数の数字だけ)。2026-11-24 にユーザーが調整(区切り線をやめ、日時・ポイント・残席の固定幅を外した)。写真は `Image` の塗りを画面で差し替える。幅 375px で、画面では幅いっぱい(Fill)。`Cards` セクション。2026-11-24 にユーザーが作った見本(画面ファイルの「Item参考」)から部品化 |
| `GYYM/SearchPanel`(旧 `GYYM/SearchCard`) | TOP の検索のまとまり。塗り・枠線・影・余白のない並びの枠で、Card ではないので角丸 0(2026-11-20 に改名・角丸 26 → 0、[判断](../decisions/2026-11-20-radius-by-role.md))。SearchInput(Outline)+ アクティビティのショートカット(`Show Shortcuts`、押すとその場で検索欄にチップを足す)+ 検索ボタン(「この条件で検索する」)。2026-10-29。2026-10-30 に日付の行(`Show Dates`)を削除 |
| `GYYM/ActivityShortcut`(State=Default / Selected) | 検索カードのアクティビティ(アイコン + ラベル)。Selected は背景 `base/accent`(角丸 18 `rounded-2xl`。2026-11-20 に 8 の直接入力から変更)。2026-10-29 |
| `GYYM/Icon/favourite-filled` | 塗りのハートのアイコン(16px)。HugeIcons の `favourite` の線を内側まで塗ったもの。色は `base/primary`。2026-10-30。お気に入り ON のとき、キットの Button(Outline・icon-sm)の中のアイコンをこれに差し替えて使う(2026-11-13) |
| `GYYM/SectionHeader` | セクション見出し(text-base bold)。見出しのすぐ右(12px 空ける)に `Show Count`(件数「全 X 件」、text-sm・muted-foreground、押せない)か `Show Inline Link`(見出し横のリンク。今は TOP で使っていない(2026-11-04 に「現在地を許可」を取りやめ)。`Inline Link` のラベルで文言を変える)。右端は `Show Action`(Link ボタン「もっと見る」「すべて見る」、押すと一覧へ)。件数と右端のボタンは同時に出してよい。高さは 32px(`height/h-8`)。中の Link ボタン(`Action`・`Inline Link`)は Size=xs(32px)にそろえる(2026-11-19)。2026-10-29 作成、2026-10-30 に件数の位置を見出しの横へ変更し、`Show Inline Link` を追加 |
| `GYYM/ActivityTile` | 「アクティビティから探す」の写真(1:1、角丸 18 `rounded-2xl`)+ ラベル。2026-10-29(2026-11-20 に角丸を 14 → 18) |
| `GYYM/InfoBanner` | お知らせ・キャンペーンの枠(運営が出し分け)のプレースホルダー。2026-10-29 |
| `GYYM/NestedCheckbox`(Open=No / Yes)・`/Parent`・`/Child` | チェックボックス兼アコーディオン(分類 + 配下)。選べない行は `State=Disabled`、最後の行は `Show Separator` をオフ。shadcn の Collapsible + Checkbox。[2026-10-21 の判断](../decisions/2026-10-21-nested-checkbox-collapsible.md) 2026-11-25 から行の左右の余白は 0(`Parent` 左右 0・矢印は右寄せ、`Child` 左 16・右 0)。画面の端からの 16px は画面側の一覧の枠が持つ([判断](../decisions/2026-11-25-nested-checkbox-padding.md))。 |

### 新しい画面を作るときの確認(2026-11-10)

HTML モックから取り込んだ画面を直したときに見つかった間違い。新しい画面でも同じところを確認する。

- [ ] アイコンは HugeIcons(`HugeIcon / *`)か `GYYM/Icon/*` だけ。手描きの SVG・Lucide が残っていない。意味ごとのアイコンは [foundations/icon.md](../foundations/icon.md) 2 章の表に合わせる
- [ ] ステータスバーは `GYYM/StatusBar` の `Background=Brand`
- [ ] ボトムタブの選択中のタブは、アイコンもラベルも `base/primary`(画面側で色を上書きしていない)
- [ ] 画面内タブは `Tabs` の `Variant=Line`。列は画面の幅いっぱい・左右 4px(`spacing/1`)・`Clip content` オン、`Items` は横幅 `Fill`、`Tabs / Trigger` は `Min width` = 中身の幅 + 横幅 `Fill`(余ったら広がり、入りきらなければ横スクロール。[navigation.md](../patterns/navigation.md) 4 章)
- [ ] お気に入りはキットの Button(Outline・icon-sm)の中にハートを入れている。色は OFF `base/muted-foreground` / ON `base/primary` だけ
- [ ] ライブラリを公開した後は、画面ファイルで更新を受け入れる(古い版の部品のままにしない)
- [ ] すべての色(塗り・線・文字・影)が Luma の変数かエフェクトスタイルにつながっている。グラデーションや直書きの色がない([color.md](../foundations/color.md) 原則 1)
- [ ] 画面の背景は `base/background`(白)。画面のフレームにも、本文を包む全幅の枠にも `grey/50` を使っていない
- [ ] 状態によって中身が変わる画面は、状態ごとに別のアートボードに分けている(1 枚に全部の状態を重ねていない。下の「表示パターンの分け方」)
- [ ] 角丸は役割の段([shape-and-elevation.md](../foundations/shape-and-elevation.md) 1.2)に合っていて、`border-radius/*` の変数につながっている。画面側で部品の角丸を上書きしていない(2026-11-20)

### 表示パターンの分け方(2026-11-11)

- **MUST**: 状態(ポイントが足りる / 足りない、予約前 / 予約済み、タブの選択など)で中身が変わる画面は、**状態ごとに別のアートボードを作る**。1 つのアートボードに、すべての状態の見出し・ブロック・ボタンを並べて置かない。TOP(C1 / C2、予約あり / なし)と同じ作り方。
  - 理由: HTML モックは状態を 1 ファイルで出し分けているため、そのまま取り込むと全部の状態が 1 枚に縦に並び、同じ内容が重複して見えた(E1・E5・E7)。1 枚 = その状態で実際に見える 1 画面にする。
- **名前**: `<画面ID>-<番号> <画面のタイトル>(<状態>)`。例: `E1-2 予約を確定(ポイント不足)`、`E5-3 リクエストの詳細(承認・ポイント足りる)`、`E7-2 予約一覧(過去)`。状態がない画面は今までどおり `<画面ID> <名前>`。
- **並べ方**: 同じ画面のパターンは、横に続けて並べる(間隔 80px)。番号は利用者が通る順(予約前 → 予約済み → 過去、送信直後 → 確認中 → 承認 → 不承認 など)。
- **中身**: それぞれのアートボードには、その状態で見えるものだけを置く。ヘッダーのタイトルや戻るボタンも状態に合わせる(例: E5 の送信直後は「リクエスト完了」で戻るなし)。画面内タブで切り替える画面は、選んでいるタブごとに 1 枚にし、`Tabs` の選択中も合わせる。
- 画面の高さは中身に合わせる(最低 812px。ボタンの帯は下端に置く)。
- 状態の一覧は、HTML モックの出し分け(`?state=`、`?status=`、`?funds=short`、`data-panel` など)から読み取る。


### 画面に置いた部品のレイヤー名(2026-11-06)

- **MUST**: 画面に置いた部品(インスタンス)のレイヤー名は、**部品名そのまま**にする(Figma で部品を置いたときの初期値。例: `GYYM/TabBar`、`GYYM/AppBar`、`Button`、`Badge`)。用途(「戻る」など)や役割名(`BackButton` など)は付けない。
  - 2026-11-06 に Native APP ‐ Renewal の全ページ(old / ぼつ / 検討 のセクションを除く)で 532 個を揃えた。HTML から取り込んだときの小文字の名前(`button`、`input`、`tabbar` など)もこのとき直した。
  - 画面のフレームとして置いた部品(D4 の状態別の `GYYM/Drawer` など)は、画面名なのでそのまま。
  - TOP の画面に残っていた旧名の `GYYM/Header`(ライブラリの古い版)は、同じ部品の最新版 `GYYM/AppBar`(Type=Home)に差し替えた。
- HTML の class 名も同じ考え方で揃えている(shadcn の部品名。対応表は `gyym-mockup/docs/css-components.md`)。

### 画面のレイヤー構造(2026-11-24)

- **MUST**: 画面のレイヤーは **HTML のコードの構造** と考え、意味のない入れ子を作らない。開発者が読んでそのまま組めることを目指す([判断](../decisions/2026-11-24-layer-structure.md))。
- **外す枠**(部品ではない普通のフレーム):
  - 中身が 1 つだけで、見た目(塗り・線・影・角丸・clip)を持たない枠。
  - 上下の余白(HTML の margin に当たるもの)だけを持つ枠。縦の間隔は親の `gap` だけで付ける(下の「本文の組み方」)。
  - 文字を包むだけの枠(`Paragraph:margin > Paragraph > TEXT` など)。TEXT を直接置き、間隔は親の `gap` / `padding` で付ける。
    - 例外: Item のスロットの中の `ItemContent`・`ItemActions` など、コードの部品(`<ItemContent>` など)に当たる枠は、中身が 1 つでも残す(2026-11-25。[判断](../decisions/2026-11-25-review-rating-rows.md))。
  - 空の枠、隠したまま使っていない層。
    - 例外: 表示の状態のルールで隠しているセクションは残す(例: TOP の C2_会員登録直後では、利用履歴がなく中身のない「予約中の施設」「よく行く施設」などのセクションを非表示にする。[home.md](../patterns/home.md)。2026-11-25、ユーザーの確認)。
- **残す枠**: 見た目を持つ枠(下のボタンの帯・面など)、中身が 2 つ以上でまとまりに意味がある枠、兄弟と違う並びの向き・間隔が要る枠。
  - 2026-11-24 にキットの `Item` の左右の余白が 0 になった(ユーザーがライブラリで変更・公開)ので、画面の端からの 16px は `Main` が持つ。中の枠に左右の余白は付けない。
- **本文の組み方**(2026-11-24。E ページで決めて全ページに当てる):

  ```
  画面
  ├ GYYM/StatusBar
  └ Body
    ├ GYYM/AppBar(・Tabs)
    ├ Main         上 24(spacing/6)・左右 16(spacing/4)・下 32(spacing/8)・まとまりの間 24(spacing/6)
    │ ├ Row / Item / List / Alert など   そのまま置く(左右の余白の枠で包まない)
    │ └ Section             GYYM/SectionHeader と中身。間 8(spacing/2)
    └ Footer / GYYM/TabBar  下についてくる部分(layout.md 3-2)
  ```

  - Section は「見出しと、そのすぐ下に続く中身」。見出しから離れて置く Alert などは Section に入れない。
  - 上の数値は layout.md 3-0・3-1・3-2 と同じ。まとまりの間 24・Section の中 8・`Main` の左右 16 は、このとき新しく決めた。
  - 横スクロールの行(E7 の Toggle Group の `Row` など)も `Main` の左右 16 の内側に入る。
  - 例外: **カードの横スクロールの行(TOP の「近くの施設」などの `Row`)は、`Main` の右 16 をはみ出して画面の右端まで続ける**(2026-11-25、ユーザーの判断)。行の幅を固定(画面幅 − 左 16)にして、右の余白にはみ出させる(HTML の `margin-right: -16px` に当たる)。右端まで続いて見えることで、横にスクロールできると分かる。見出し(`GYYM/SectionHeader`)や縦に並ぶ中身は `Main` の左右 16 の内側。
    - TOP(C1・C2・C2-2・C2-3)は、塗りと角丸を持つ白い面を `Main` にし、`Body > AppBar・Main` にした。タブバーは画面の直下に重ねて置いたまま。検索・お知らせ・保有ポイントを包んでいた左右 16 だけの `Section / …` は外し、見出しと中身のまとまりは `Section`(間 8)にした。
  - 例外: **`Tabs` は `Main` に入れず、`Body` の直下に画面幅いっぱい(左右 0)で置く**(2026-11-25、ユーザーの指摘)。Tabs は中に左右 4・各タブに 12 の余白を持つので、最初のタブの文字が画面の端から 16 にそろい、右端は画面の端まで続いて横に続くことが分かる。`Main` の内側に入れると文字が 32 にずれ、右端が 16 手前で切れる。
    - Tabs より上に本文の一部があるとき(施設詳細 D5 の施設名、プログラム詳細 D6 のプログラムの情報)は、それも `Main` の外に出し、`Body > (情報のまとまり)・Tabs・Main` の順にする。情報のまとまりは D5 が `Facility Info`(塗りのある面)、D6 が `Program Info`(上下 24・左右 16)。`Main` はタブの中身だけ。スクロールして Tabs が AppBar の下に付いた画面(D5-2・D6-2)の `Body > AppBar・Tabs・Main` と同じ形になる。
- **枠の名前**: 部品ではない枠は役割の名前にする(取り込み時の `Container`・`Container:margin`・`Frame 12` は残さない)。部品(インスタンス)の名前は今までどおり部品名のまま(上の「画面に置いた部品のレイヤー名」)。

  | 名前 | 使う枠 | HTML |
  |---|---|---|
  | `Body` | 画面のフレームの中で、ステータスバーの下の全体(AppBar + 本文) | `<div class="body">` |
  | `Main` | スクロールする本文(AppBar・Tabs と、下についてくる部分の間) | `<main>` |
  | `Section` | 見出し(`GYYM/SectionHeader` など)と中身のまとまり | `<section>` |
  | `List` | 同じ種類の行(Item・カードなど)の縦の並び | `<ul>` |
  | `Row` | 横の並び | `<div class="row">` |
  | `Stack` | 上のどれでもない縦の並び | `<div class="stack">` |
  | `Footer` | 画面の下端のボタンの帯 | `<footer>` |
  | `Hero` | 本文の上に画面幅いっぱいで置く、背景や画像を持つ帯(M1 のキャンペーンの帯など)。`Main` の外、AppBar のすぐ下に置く(layout.md 3-0 の例外)。中の文字は直接置く(2026-11-25 追加) | `<header class="hero">` |

- 直したあとは、すべての部品・文字の画面上の位置と大きさが変わっていないことを確かめる(1 回の use_figma の中で前後を比べ、ずれたらエラーにして取り消す)。
- 対象: 画面ファイルの全ページ。「old」「検討」「参考」のセクションの中は対象外。元の画面と `_v2` がある画面(A・B・F・G・J・K・L・M)は `_v2` だけ。

### 部品にするルール(2026-10-29)

- **MUST**: ライブラリの部品で置き換えられない UI は、画面に手作りのフレームで残さず、すべて `GYYM/*` の部品としてライブラリに作って管理する。小さな UI でも例外にしない。
  - 理由: ルール化して、誰が作っても同じ画面になるようにする(再現性)。
- 画面の中で見つけたら、部品を作る → 公開 → 画面を部品に置き換える、の順で直す。
- 見出しのラベル(「フィットネス」「ウェルネス」など)は、新しく作らずキットの `Field / Legend`(Variant=Label)を使う。h2「アクティビティから探す」の中の小分けなので、見出しではなくラベル([typography.md](../foundations/typography.md) 4-2)。

### キットの部品に足したもの

- `Checkbox` の `Checked=Indeterminate`(一部選択の −)。2026-10-21。shadcn の `checked="indeterminate"` に当たる。

### 変数

- 名前の付け方とコード用の設定は [2026-10-18 の判断](../decisions/2026-10-18-variable-naming-and-code-syntax.md) に従う。
  - ライト／ダークで値が変わるものは `custom/<ライト> dark:<ダーク>`。役割の名前は付けず、用途は説明欄に書く。
  - 色の変数には Web のコード用の設定(`var(--primary)`、`var(--color-primary-500)`、`muted dark:input/50` など)を付ける。
- 色を変えるときは画面側で上書きせず、ライブラリの変数・部品を直す。

### 注意

- **部品のバリアントに変数のモード(Light / Dark)を固定しない。** 画面をダークにしても切り替わらなくなる(GYYM/StatusBar で発生)。ライト／ダークを並べて見せたいときは、部品の外のプレビュー用フレームにモードを設定する。
- **ネストした部品のスロットの中の文字には、テキストのプロパティを結び付けられない。** プロパティで文字を変えたい部品(GYYM/FacilityCard など)は、Card を中に入れず、Card と同じ見た目・変数で単体の部品として作る。
- **Vega 版と Luma 版には同じ名前の部品がある**(`GYYM/TabBar` など)。差し替えるときは名前ではなく部品のキーで確認する(Luma 版の画面が Vega 版の TabBar を使っていたことがある)。
- 枠線のある auto layout の部品は、枠線を内側の幅に含めない設定にする(施設名の幅が 2px 足りなかったことがある)。

### 公開と反映

1. ライブラリを直す → デザイナーがライブラリを公開する。
2. 画面ファイルで**ライブラリの更新を「すべて更新」で取り込む**。部品は API で差し替えられるが、変数の値の変更は取り込みをしないと画面に届かないことがある(ダークの primary を緑にしたときに発生)。
3. 取り込み後、画面をライト／ダークの両方で確認する。
4. 部品の中に入れた部品(`GYYM/NestedCheckbox` の中の `Parent` など)は、「すべて更新」のあとも古い版のままのことがある(2026-10-21、`Show Separator` が届かなかった)。新しいプロパティが出ないときは、部品のキーから最新版を読み込んで差し替える。
5. 部品そのものも、「すべて更新」のあとに古い版の写しのまま残ることがある(2026-11-20、角丸を変えた Item・Select / Menu・GYYM/ShopCard・Empty / Media・Alert Dialog。同じ公開の Card は届いた)。公開のあとは、画面の部品の値をライブラリの値と突き合わせて確かめる。古いものは、部品のキーから最新版を読み込んで差し替える(277 個差し替えて、文字の上書きはすべて残った。[判断](../decisions/2026-11-20-radius-by-role.md))。
