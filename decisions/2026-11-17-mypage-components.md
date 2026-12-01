# マイページ(H)の画面を部品・余白・文字スタイルにつなぎ直す(2026-11-17)

- 決定者: ユーザー(Claude の修正案を「推奨案で進めて」で承認)
- 影響: [components/card-and-list.md](../components/card-and-list.md) 0-3、[foundations/layout.md](../foundations/layout.md) 3-2、[patterns/navigation.md](../patterns/navigation.md) 3 章
- 対象: Figma「Native APP ‐ Renewal」の「H. マイページ」ページ(H1〜H5)

## 決めたこと

1. **H1 のヘッダー**: 手組みの「マイページ」+ ベルをやめ、E7・F1 と同じ `GYYM/AppBar`(`Type=Sub`、`Show Back` オフ、`Show Action` オフ)にした。
   - **ベルはマイページから外した**。お知らせはホーム(C1・C2)のヘッダー(`GYYM/AppBar` の Home)のベルから開く。Sub にベルを出す設定はなく、マイページのためだけに足さない。
2. **H1 のプロフィールの帯**: ブランド色の帯(`custom/primary dark:black`)は残し、中身を キットの `Avatar`(`Type=Fallback`・`Size=xl`)+ 名前(`text-base/leading-normal/bold`、`base/primary-foreground`)+ 会員ランクの `Badge` + 右端の矢印にした。
   - **鉛筆の編集アイコンはやめ、帯全体を押すと H4(アバター・ニックネーム編集)へ進む**。キットの Button に入れたアイコンは、ルール上、帯の緑の上で緑になって見えなくなるため([icon.md](../foundations/icon.md))。
   - 矢印は塗りの上のアイコンなので、帯の上の文字と同じ `base/primary-foreground`。
   - 以前は白い丸の上に白い文字の「三」が載っていて、文字が見えていなかった。
3. **H1 のメニュー(プロフィール・お支払い方法・ポイント情報・投稿したレビュー・お知らせ・友達を紹介・設定)**(「投稿したレビュー」「お知らせ」は 2026-12-01 にユーザーの指示で戻した。[判断](2026-12-01-mock-renewal-reflection.md)): キットの `Item`(`Default`・`default`、画面幅いっぱい)。アイコンは `Item / Media`(`Icon (Simple)`、`base/muted-foreground`)、右端は `Chevron Wrap` の矢印。行の 1 つ 1 つが別の画面へ進むので、行の間に Separator を出す(最後の行の下には出さない)。
   - アイコンは画面で上書きせず、キットの初期の色を使う。その初期の色が `base/foreground` でルールと違っていたので、同日、ユーザーの指示でライブラリの `Item / Media`(`Icon (Simple)`)・`Item / Actions`(`Icon`)を `base/muted-foreground` に直した([icon.md](../foundations/icon.md) の「キットの部品の初期の色」)。
   - タイトルは `text-sm/leading-normal/bold`(キットの Item のタイトルにスタイルが付いていなかった。14px Medium は E と同じく sm bold)。
   - 「12,000P」は `text-xs/leading-normal/normal`・`base/muted-foreground` で、矢印と同じ `Chevron Wrap` に入れた(以前は `custom/grey-400`)。
4. **H2 プロフィール表示**: 「基本情報」「住所」「連絡先」の 3 つのかたまりにし、それぞれ `GYYM/SectionHeader` を付けた(見出しの文言は Claude の案)。項目は `Item`(`Default`・`default`)の `ItemContent` に、項目名(`text-xs/leading-normal/normal`・`muted-foreground`)の下に値(`text-sm/leading-normal/normal`・`foreground`)を置いた。項目名の下に値を置く縦並びなので、Separator を出す(card-and-list.md 0-3 の例外。D5-5 と同じ)。
5. **H3 プロフィール編集・H4 アバター・ニックネーム編集**: 手組みのラベル + 入力欄をキットの `Field`(`Input Type` を Input / Select / Textarea に差し替え)にし、全体を `Field Group`(`Vertical`)、姓・名とセイ・メイを `Field Group`(`Horizontal`)にした。ラベルはキットのまま `text-sm/leading-normal/normal`(以前は 12px Medium)。
   - **性別**は、手組みのチップ(緑の塗りの上に濃い文字)をやめ、`Field / Legend`(`Label`)+ キットの `Radio Group` にした。フォームで 1 つを選ぶ欄のため。Radio Group はキットの初期の縦並びのまま(横並びにはできなかった。shadcn も初期は縦並び)。
   - H4 のアバターは、キットの `Avatar / Form Field`(Avatar + 「画像を変更」Button `Outline`)+「削除」Button `Destructive`。以前の 120px の丸はやめ、Avatar は 48px(キットの一番大きい `xl`)。
   - 「2〜20 文字」「8 / 100」は `Field` の説明文(入力欄の下)。
6. **保存ボタンの位置**: H3(中身の最後のボタン)と H4(ヘッダーの右の「保存」)で違っていたのを、どちらも**画面の下についてくるボタンの帯**(上下左右 16px・間 12px、layout.md 3-2)にそろえた。H4 のヘッダーの「保存」は消した。
7. **H5 メール配信設定**: 角丸 12 の枠に入れた手組みの行をやめ、キットの `Switch`(`Type=Default`、`Control Placement=End`、ラベル + 説明)を、上下 14px・左右 16px の枠に入れて画面幅いっぱいに並べた。行の 1 つ 1 つが別の設定なので Separator を出す。スイッチが主役の行なので Field の仲間として扱う(card-and-list.md 0-1)。Card は決める操作の塊に使う部品なので枠は使わない。
8. そのほか
   - 文字はすべて Luma のテキストスタイルにつないだ。余白・間隔は `spacing/*` の変数につなぎ、取り込みのときの `…:margin` の枠は消した。画面の左右の余白は 16px にそろえた(H3 は 20px、H4 は 24px だった)。
   - スクロールする中身の最後に 32px(`spacing/8`)を空けた(layout.md 3-1)。H2 は中身が長くなったので、画面の高さを中身に合わせた。
   - **H1 の `GYYM/TabBar` の「探す」のアイコン**に `base/primary` の色の上書きが残っていたので外し、選んでいないタブの `base/muted-foreground` に戻した([navigation.md](../patterns/navigation.md) 1 章)。

## 同日の追加(ユーザーの指示)

- **Avatar に 72px のサイズを足した**: ライブラリの `Avatar` に `Size=2xl`(72px)を `Image`・`Fallback`・`Icon` の 3 つ足した。Fallback の文字は `text-2xl/leading-normal/bold`、Icon のアイコンは 32px、バッジはいちばん大きい `Size=3`(12px)のまま右下。横幅の変数(`width/w-18`)はライブラリにないので、72px の固定にした。並びは xl の上の行。H1・H4 のアバターに当てた。
  - H4 は `Avatar / Form Field` の中の Avatar の大きさ・頭文字が変えられなかったので、`Avatar / Form Field` をやめ、`Avatar`(2xl)+ `Button`(Outline「画像を変更」)+「削除」を直接並べた。
  - xl を複製して作ったため、2xl の文字・バッジと「Fallback Text」「Show Badge」プロパティのつながりが切れていた。ライブラリで付け直した(再公開が必要)。
- **タブバーの点検**: 全ページの `GYYM/TabBar` を点検し、選んでいないタブなのに `base/primary` の色が上書きされていたアイコンを戻した(H1・F1・F2 の「探す」)。C・E のタブバーには食い違いはなかった。
- ライブラリの `GYYM/AppBar` の右端のアクションの文字のスタイルは、ユーザーがライブラリで直した。

- **アイコンの差し替え方と色の点検(全 14 ページ)**: H1 の Item の右の矢印が色見本の変数 `grey/400` だったので `base/muted-foreground` にした。部品の中のアイコンを直接差し替えていたもの(C の検索ドロワーの `close-fill` 6 つ)を `IconPlaceholder` のプロパティでの差し替えに直した(色は変わらず)。C の TOP(C1・C2)の検索アイコン 4 つが色見本の変数 `Primary/500` だったので `base/primary` にした。

- **D5・D6 の戻るのボタン**: v2 の 10 画面(D5 施設詳細_v2・D5-3〜D5-6・D6 プログラム詳細_v2・D6-3〜D6-6)の写真の上の戻るボタン(Button `Outline`・`icon-sm`)の `base/muted-foreground` の上書きを、Claude が一度 `base/primary` に戻した。ただしこれは icon.md の「詳細画面の写真の上の戻るボタン」(2026-11-16、muted-foreground)と食い違う誤りだった。翌日(2026-11-18)の対応で muted-foreground に戻っている(下)。

## 翌日の追加(2026-11-18、ユーザーの指示)

- **Button Outline のアイコンだけのサイズの初期の色を `base/muted-foreground` にした**(ユーザーがライブラリで変更・公開)。対象は `icon`・`icon-sm`・`icon-xs`・`icon-lg`(`Hover` は primary のまま)。文字付きのサイズ(`default`・`sm`・`xs`・`lg`)は primary のまま。
  - 画面では、D5・D6 の写真の上の戻るボタン(v2 の 10 個)と、C の `CategoryToggleList` の `filter-vertical` 1 個を、`IconPlaceholder` の上書きを外してプロパティで差し替え直し、ライブラリの色(muted-foreground)を引き継がせた。
  - プロパティで差し替えると、そのときの部品の色が上書きとして残るので、ライブラリの色が変わったあとはもう一度差し替え直す必要があった。
  - 以前の版(D5 施設詳細・D6 プログラム詳細)は `old` のセクションの中なので、触らないルール(CLAUDE.md の「大前提」、2026-11-18 にユーザーが決めた)に従い、作業前の `base/primary` に戻した。
  - お気に入り OFF は上書きがいらなくなった(色は変わらない)。
  - C の `old` > `ぼつ` の C2 の古い案にある「現在地」「今日」のボタン(Button Outline `sm`)の `cancel-01` 2 つを一度 primary にしてしまったが、使っていない案なので、元の `base/foreground` に戻した。
- **`Badge` のアイコンの色を文字の色に合わせた**(ライブラリ。公開が必要)。`GYYM/ShopCard` のバッジで、文字は緑・茶なのにアイコンが `base/secondary-foreground` で浮いていた。後から足した `Fitness`・`Wellness`・`Success`・`Warning`・`Info`(各 3 状態)が、複製元の Secondary のアイコンの色のままだったのが原因。それぞれの文字の色につないだ。`Outline` のアイコンも、badge-and-chip.md のとおり全状態で `base/muted-foreground` にした(Default の一部と Hover・Focus が `base/foreground` だった)。
  - これだけでは ShopCard の色は変わらなかった。ShopCard の中の部品(`Type=Ticket`)で、バッジのアイコンをプロパティで差し替えたときの色(`base/secondary-foreground`)が上書きとして残っていたため。その 4 つ(マシンジム・プール・サーキットトレーニング・サウナ)の上書きを外して差し替え直し、Badge の色を引き継がせた。GYYM ページのほかのバッジ(7 つ)には食い違いはなかった。
- **`GYYM/AppBar`(`Type=Sub`・`Scroll=Scrolled`)の戻るのアイコンを `base/muted-foreground` にした**(ライブラリ。公開が必要)。写真の上の戻るボタンと色をそろえるため。D5-2・D6-2 で使われている。

## 残っていること

- [x] ライブラリの `GYYM/AppBar` の右端のアクションの文字のスタイル(ユーザーが対応)。
- [x] ほかの画面の `GYYM/TabBar` の色の上書き(F1・F2 を修正)。
- [x] Avatar `Size=2xl` の公開と、H1・H4 への適用(頭文字は名前に合わせて「山」)。
- [x] ライブラリの `GYYM/AppBar`(`Scroll=Scrolled`)の戻るのアイコンを `base/muted-foreground` にした(2026-11-18。公開はユーザー)。
- [ ] `GYYM/AppBar`(`Type=Home`・`Scroll=Scrolled`)のベルは `base/foreground` のまま(Ghost)。
- [x] `Badge`・`GYYM/AppBar` の公開後に画面ファイルを点検した(2026-11-18、「old」「検討」「参考」のセクションは除く)。アイコンが出ているバッジ 11 個のうち、C の ShopCard の中の「サウナ」1 つに `base/secondary-foreground` が残っていたので、差し替え直した。D5-2・D6-2 のスクロール時の戻るは `base/muted-foreground` になっていた。
- [ ] HTML モックには反映していない。
