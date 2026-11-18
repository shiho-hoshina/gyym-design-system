# ポイント・決済(I)の画面を部品・余白・文字スタイルにつなぎ直す(2026-11-18)

- 決定者: ユーザー(Claude の修正案を「推奨案で進めて」で承認)
- 影響: [patterns/points-and-receipts.md](../patterns/points-and-receipts.md) 1-1、[components/card-and-list.md](../components/card-and-list.md) 0-5、[figma/library.md](../figma/library.md)(`GYYM/CardBrand`)
- 対象: Figma「Native APP ‐ Renewal」の「I. ポイント・決済」ページ(16 画面 → I3 を分けて 17 画面)

## 決めたこと(判断が要った 4 点)

1. **I1 系のヒーローを 1 つの形にそろえる**: I1 の白い形(`text-4xl/leading-none/bold` の数字 + Button `Default`)に、I1'・I1'' をそろえた。I1'・I1'' のブランド色の帯(数字 48px Medium + Button `Outline`)はやめた。
   - 理由: 同じ役割の部品は全画面で同じスタイルにする([components/README.md](../components/README.md))。I1 はすでに変数につなぎ直してあった。
2. **ポイント内訳の Item は `default`・画面幅いっぱい・行の間に Separator**: 2026-11-17 の「残っていること」(I1'・I1'' の `sm`)を閉じた。
   - 理由: ロットごとに有効期限が別で「1 行 = 1 件」。ポイント数の下に有効期限が縦に並ぶので、0-3 の例外(1 項目ごとにボリュームがある)にも当たる。
3. **カードのブランドを `GYYM/CardBrand`(Brand=Visa / Mastercard)にする**(公開前にユーザーが公式ロゴの画像・48×31 に置き換えた。下の「残っていること」): キットにない UI なので、ライブラリの GYYM ページの Media セクションに作った。色は `base/info-text`(Visa)・`base/destructive`(Mastercard)、文字は `text-2xs/leading-none/bold`・`base/primary-foreground`、角丸は `border-radius/rounded-sm`。
   - 画面の I8 の箱は Mastercard に色見本の `Error/700` を使っていた(色のルール違反)。部品にすることで変数につながる。
   - 文字は仮の表示で、実装では各ブランドの公式ロゴの画像にする。
4. **I3 を状態ごとに 2 枚に分ける**: `I3-1 ポイント追加購入`(選択肢 3 つ)と `I3-2 ポイント追加購入(ポイント不足から)`(「0 pt(不足分ちょうど)」を先頭に足した 4 つ)。E1 からポイント不足で来たときだけ出る選択肢のため。

## そのほか(提案のとおりに直したもの)

- 文字はすべて Luma のテキストスタイルにつないだ(11px → `text-xs`、12px Medium のラベル → `text-sm/leading-normal/normal`、14px Medium → `text-sm/leading-normal/bold`、18px の見出し → `GYYM/SectionHeader`)。
- 余白はすべて `spacing/*` の変数につなぎ、取り込みのときの `…:margin` の枠は消した。画面の左右は 16px(I5・I9 の 24px もそろえた)。スクロールする中身の最後に 32px、下のボタンの帯は上下左右 16px・間 12px([foundations/layout.md](../foundations/layout.md) 3-1・3-2)。下の帯は、中身の枠に最小の高さを付けて画面の下端に置いた。
- 見出しは `GYYM/SectionHeader`。「プラン変更」「プランを再開」は SectionHeader の右端のアクションにした。
- I1'・I1'' に縦に並んでいた「履歴」タブの中身は外した(タブごとに 1 枚。履歴は I2)。I2 の行のタイトルに残っていたシステム名 `point_purchase_bulk` は「ポイント追加購入」にした。
- 案内・注意は `Alert`。I3(2 つ重なっていたのを 1 つに)・I4・I14 は見本の「Alert Title」のままだったので、HTML モックの文言を入れた。
- 結果の見出し(I6 購入完了、I15 停止の確認)はキットの `Empty`。I15 のアイコンは `alert-02` に差し替えて `base/accent-foreground` に付け直した。
- 入力欄は `Field` + `Field Group`(I7'・I9。I9 の有効期限・CVV は横並びの Field Group)。I9 のカードの絵の 💳 は HugeIcons の `credit-card` にした。
- I7 の手描きのチェックボックスはキットの `Checkbox`(`Type=Box`)。
- I8 のカード一覧は `Item`(Media にブランド、Actions に「メイン」の Badge と ⋮ の Button `Ghost`・`icon-sm`)。
- I11 のプランのバッジは、契約中のときだけ今のプランに「現在利用中」(Badge `Success`)を出す。「定期購入を停止」は Button `Link`。
- 支払いカードの表記は I3・I4・I13・I14 で「VISA •••• 4242 / 有効期限 12/30 · メインカード」にそろえた。

## 残っていること

- [x] ライブラリの `GYYM/CardBrand` を公開する(ユーザー)。公開後、I8 の 2 つの箱(`CardBrand` という名前のフレーム)を部品に置き換える。→ 同日、ユーザーが中身を各ブランドの公式ロゴの画像(48×31)に置き換えて公開。I8 の 2 つを部品のインスタンスに差し替えた(`Error/700` の直書きもなくなった)。
- [x] ライブラリの `GYYM/CardBrand` の説明文をロゴの画像の説明に直した(同日。反映には公開が要る)。
- [ ] I5(3D セキュア)のカードのブランドの箱(64×40)は外部の画面の例なので、そのままにしている。
- [x] I8 の ⋮ は画面で `base/primary` に上書きされていたので、ライブラリの色(Ghost・`icon-sm` の初期の色 `base/muted-foreground`)に戻した(同日、ユーザーの指示)。
- [ ] パターンの文書では「I7' = 対象を選ぶ、I7 = 宛名入力」だが、Figma のアートボード名は逆(I7 が選ぶ画面、I7' が入力)。どちらに合わせるか決める。
- [ ] HTML モックには反映していない。

## 追加の修正(同日、ユーザーの指示)

- I2: 履歴の + pt を `base/success-text` から `base/foreground` に。
- I3-1・I3-2: Alert の文言の行頭の「・」を消した。
- I3-2・I4: Alert の枠線が切れて見える件。Alert の線・塗り・角丸は部品の元と同じで、書き出した画像では 4 辺とも出ていた。外側の枠(`Alert Wrap`)が中身を切り抜く設定だったので外した(I3-1 も同じく)。
- I4: 「カードを追加」(Button `Outline`・`default`)のアイコンを、画面での上書き(`base/primary`)からライブラリの色(`base/foreground`)にした。
- I7: Checkbox の中の `Field Content` を幅いっぱいにし、チェックを右端に置いた(ライブラリの `Control Placement=End` の並び)。
- I11: 「定期購入を停止」を Button `Ghost` に。
- I14: カードの RadioButton は I13 と部品・プロパティ・上書き・並びがすべて同じだった(Content の中で違うのは見出しの文言と Alert だけ)。
- [x] ライブラリの Button のアイコンの初期の色を、ユーザーが変えて公開した(文字付きの Outline・Ghost は `base/foreground`、アイコンだけの Outline・Ghost は `base/muted-foreground`、Link は `base/primary`)。[icon.md](../foundations/icon.md) の表をライブラリに合わせて書き直した(同日)。

## バッジの使い方の見直し(同日、ユーザーが「基本的に推奨案で」と決定)

Claude が I ページの Badge 12 個を [badge-and-chip.md](../components/badge-and-chip.md) と照らして検証し、次のように直した。

- 定期購入の状態: 「利用中」は `Default`(Claude の案は `Success` だったが、ユーザーが `Default` に決めた)。「停止中」は `Outline`。I11 の今のプランのバッジも「利用中」・`Default` にそろえた(「現在利用中」・`Success` から)。
- ポイント内訳: 出どころ(定期購入 特典・追加購入)はバッジをやめて行のタイトルにし、ポイント数を右に移した(ユーザーの指示: I2 の並びに倣う)。「期限間近」はバッジをやめ、ポイント数の下に赤い文字(`base/destructive`)で出す(ユーザーの指示)。
  - 理由: 期限間近の行だけ、出どころのバッジが「期限間近」に置き換わり、同じ位置に属性と状態が混ざっていた。出どころは補足の情報で、目立たせる必要がない。
  - 文言を「定期購入 特典」「追加購入」にそろえた(I1 は「定期購入」「購入」だった)。I1・I1'・I1'' の期限間近の 500 pt の出どころは、有効期限の書き方(購入日から 90 日)から「追加購入」とした(Claude の推定。I1 の 500 pt も同じとした)。
- I8 の「メイン」: `Outline` にし、Actions からカード番号(タイトル)の上に移した(ユーザーの指示)。
- [x] I1(未契約)の「定期購入 特典」5,000 pt と「追加購入」3,000・500 pt の出どころが仕様として正しいか確認する。→ 同日、旧モックの変更履歴(2026-07-07: 追加購入は定期購入者限定、未契約はまとめ買いが基点)から、未契約の人には出ないと判断。I1 の 3 行をすべて「購入」にした(ユーザーの指示。当面は実アプリ(gyym-app)の文言に合わせる)。
- [ ] 未契約の人のまとめ買い(1 回だけの購入)の画面がない。旧モックでは 2026-07-07 に I11 の 3 つ目のカード「まとめ買い」(→ I4)として作ったが、2026-09-29 に実アプリに合わせて I11 を定期購入の 3 プランにしたときになくなった。今は未契約の人が「ポイントを購入」から買えるのは定期購入だけ。まとめ買いがあるかどうか、仕様を確認する。
