# 角丸を役割で決める(触れる部品はピル型、面は 18)(2026-11-20)

- 決定者: ユーザー(「全体的に丸みが強いので基本的に 18 になるようにライブラリを修正」「ユーザーが触れる部品に角丸を大きく付けるのが角丸の大前提」)。段の分け方と文書化は Claude。
- 覆す判断: [2026-11-16](2026-11-16-item-card-field.md) の「Card は角丸 26(`rounded-4xl`)」→ 18 に。[shape-and-elevation.md](../foundations/shape-and-elevation.md) の未決事項「標準の角丸」を確定。
- 影響する文書: [shape-and-elevation.md](../foundations/shape-and-elevation.md) 1 章、[patterns/home.md](../patterns/home.md) 3 章、[figma/library.md](../figma/library.md)(ActivityTile)

## 決めたこと

1. **大前提: ユーザーが触れる部品ほど角丸を大きくする。** 読むだけのものは控えめにする。
2. 角丸は部品ごとではなく、**役割の段**で選ぶ(段の表は [shape-and-elevation.md](../foundations/shape-and-elevation.md) 1.2)。
   - 触れる部品(押す・1 行で入力する・切り替える)= ピル型(Button 26、Input・Select・Toggle 22、TabItem full)。そのまま。
   - 面(中身を入れる箱)= **18(`rounded-2xl`)**。Card・Dialog・Alert Dialog・Popover・メニュー・Textarea・複数行の InputGroup・Empty・GYYM のカード類。
   - 画面の大きな面 = 26(`rounded-4xl`)の上の角だけ。TOP・D5・D6・H1 の本文と Drawer(キットの Drawer も 26 にそろえた)。わざと付けている装飾。
   - 読むだけの小さな部品 = 8(`rounded-md`)。Alert・Sonner・Tooltip(Tooltip は 14 → 8 に変更)。
3. 写真を単独で置くとき(アクティビティのタイルなど)は面と同じ 18。カードの端に接する写真は角丸 0 にして、カードの角で切り取る。
4. 角丸は必ず `border-radius/*` の変数につなぐ。画面側で上書きしない(例外は [shape-and-elevation.md](../foundations/shape-and-elevation.md) 1.3)。

## 理由

- 全体に丸みが強く、触れる部品と面の区別がつきにくかった。面を 18 に下げ、触れる部品をピル型のまま残すと、「丸い = 触れる」がはっきりする。
- 部品ごとに値を決めると、新しい部品を作るたびに迷う。役割の段で決めておけば、同じ役割の部品は同じ角丸になる。

## したこと(2026-11-20)

- ユーザー: ライブラリの Card・Dialog・Alert Dialog・Item・Select / Menu・GYYM/ShopCard などを 18 に、キットの Drawer を 26 に、Tooltip を 8 に変更(公開はユーザーがまとめて行う)。
- Claude(ライブラリ): Card の中の `Card Header` の上の角を 26 → 18(`rounded-2xl`)に。`GYYM/ActivityTile` の写真を `rounded-2xl` の変数につないだ(値は 18 のまま)。
- Claude(画面ファイル C. TOP): アクティビティの写真など、14 や 18 が直接入っていた写真 26 個を `rounded-2xl` につないだ(すべて 18)。C2-2 の Empty の角丸の上書き(26)を `rounded-2xl`(部品と同じ 18)にした。

- Claude(画面ファイル、公開後): 画面ファイルの「更新」で取り込まれなかった Item・Select / Menu・GYYM/ShopCard・Empty / Media・Alert Dialog を、ライブラリの最新版に付け替えた(swapComponent。全ページで計 277 個、文字の変化なし)。Item の Default は 0、Muted は 18、Empty / Media は 8、ShopCard・Select / Menu・Alert Dialog は 18 になった。Card は更新で 18 になっていた。

## 未決・残り

- [x] メニューの中の行の角丸 → **14(`rounded-xl`)に決定**(ユーザー、2026-11-20)。ライブラリの Select Menu / Item・DropdownMenu / Item・DropdownMenu / SubTrigger・Combobox / Menu Item を `rounded-xl` につないだ(公開はユーザー)。外 18 − 余白 6 = 12 が同心円の値で、12 の変数がないため触れる部品として丸めの 14。
- [x] 変数につながっていない角丸 → `GYYM/ActivityShortcut` は 18(`rounded-2xl`)、`Sonner / Action` は `rounded-full` に変更(ユーザー、公開待ち)。Checkbox の中の 5 は釣り合いがよいので数値のまま残す(例外)。I5 の WebView の枠(8・4)は一旦そのまま。`GYYM/SearchCard`(26)は下の項目。
- [ ] 段に入っていない部品: Command・Calendar(26、画面では未使用)。
- [x] C2-2 の Empty → ライブラリの部品のルールに合わせる(ユーザー)。上書きを全部外した(高さ 111 → 279px、上下の余白 24 → 48)。そのあとユーザーが中の Empty Content(ボタンを入れる枠)を隠して縦を詰めた。開発では EmptyContent を描かないだけで、問題はない。
- [x] `GYYM/SearchCard` → Card ではなく並びの枠として扱う(ユーザー)。角丸 26(直接入力)→ 0 にし、`GYYM/SearchPanel` に改名した(Claude、ライブラリ。公開はユーザー)。塗り・枠線・影・余白がなく、角丸が見た目に効いていなかったため。
- [ ] 新しく作る触れる部品は `rounded-full` にするか(高さが変わってもピル型が崩れない)。今の部品は 22・26 のまま。
