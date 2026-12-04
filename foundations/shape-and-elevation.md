# 角丸・影

- 原本: [`tokens/tokens.json`](../tokens/tokens.json) の `radius`、`shadow`
- 正: Figma の変数 `border-radius/*`、エフェクトスタイル `shadow/*`
- 状態: 角丸は**確定**(段階は 2026-10-15、役割ごとの使い分けは 2026-11-20)。影は暫定。

## 1. 角丸

### 1.1 段階(変数)

| 名前 | px | 変数 |
|---|---|---|
| none | 0 | `border-radius/rounded-none` |
| xs | 2 | `border-radius/rounded-xs` |
| sm | 6 | `border-radius/rounded-sm` |
| md | 8 | `border-radius/rounded-md` |
| lg | 10 | `border-radius/rounded-lg` |
| xl | 14 | `border-radius/rounded-xl` |
| 2xl | 18 | `border-radius/rounded-2xl` |
| 3xl | 22 | `border-radius/rounded-3xl` |
| 4xl | 26 | `border-radius/rounded-4xl` |
| full | 9999 | `border-radius/rounded-full` |

### 1.2 役割で選ぶ(2026-11-20 確定。[判断](../decisions/2026-11-20-radius-by-role.md))

**大前提: ユーザーが触れる部品ほど角丸を大きくする。読むだけのものは控えめにする。**
新しい部品・画面を作るときは、部品の名前ではなく、下の表の「役割」から角丸を選ぶ。

| 段 | 役割 | 角丸 | 部品の例 |
|---|---|---|---|
| A | 触れる部品(押す・1 行で入力する・切り替える) | ピル型(高さの半分以上)。今の部品は 22(`3xl`)・26(`4xl`)・`full` | Button(26)、Input・Select・InputOTP・Date Picker・Toggle(22)、チップ(Multiple Selection Item 22)、GYYM/SearchInput(26)、TabItem・TabBar・Slider・AllPhotosButton・Sonner / Action(full) |
| B | 面(中身を入れる箱。タップできるカードも含む) | **18**(`2xl`) | Card、Dialog、Alert Dialog、Popover、Select / Menu・DropdownMenu・Combobox List、Hover Card、Textarea・複数行の InputGroup、Empty、Accordion、Item(Outline・Muted)、RadioButton・Checkbox・Switch の Box、GYYM/FacilityCard・ShopCard・InfoBanner・PlanChoice、GYYM/ActivityShortcut の Selected の背景、地図の枠 |
| B' | 単独で置く写真 | **18**(`2xl`) | GYYM/ActivityTile の写真、D4-2 のアクティビティの写真 |
| D' | 押せない写真(情報として見せるだけ) | 8(`md`) | 予約の情報の写真(E1・E3・E5-3・E5-4 の 80px。2026-11-24) |
| C | 画面の大きな面(装飾) | 26(`4xl`)、上の角だけ | TOP・D5・D6・H1 の本文、Drawer・GYYM/Drawer |
| D | 読むだけの小さな部品 | 8(`md`) | Alert、Sonner、Tooltip |
| B″ | 面の中で触れる行 | 14(`xl`) | メニューの行(Select Menu / Item・DropdownMenu / Item・Combobox / Menu Item) |
| E | 小さな印 | 2〜6 | Badge(2、`xs`)、GYYM/CardBrand(6、`sm`)、Item / Media(6) |
| — | 端まで並ぶ行・帯、カードの端に接する写真 | 0 | Item の行(Default)、全幅の帯、FacilityCard の写真(カードの角で切り取る) |

- 迷ったら「ユーザーがそこを押す・打つか」で A か B を決める。押す面積が大きい箱(カード)は B。
- 写真も同じ考え方: 押せる写真(ActivityTile など)は 18、押せない写真は 8(読むだけの部品の D と同じ段。2026-11-24、ユーザーの判断)。
- 中にあるものの角丸は、外の枠以下にする。中のものが外の枠の端に接するときは角丸 0 にして、外の枠で切り取る。
- メニューの中の行(Select Menu / Item・DropdownMenu / Item・SubTrigger・Combobox / Menu Item)は **14**(`xl`)。外の 18 から内側の余白 6px を引いた 12 が同心円の値で、12 の変数がないため、触れる部品として丸めの 14 にした(2026-11-20)。

### 1.3 守ること

- 角丸は必ず `border-radius/*` の変数につなぐ。数値を直接入れない。
- 画面側で部品の角丸を上書きしない。変えるときはライブラリの部品を変えて全画面に当てる。
- 上書きしてよい例外:
  - Item の行を角丸 0 にする([2026-11-16](../decisions/2026-11-16-item-card-field.md))
  - FacilityCard の距離バッジの左上だけ 14([library.md](../figma/library.md))
  - InputOTP の枠(Slot)を 22 にする(A9・A10)
  - I5 の WebView の枠(8・4。外部の画面の見本のため、一旦そのまま)
- 変数につながない例外: Checkbox の四角の 5px(5 の変数はないが、四角の大きさに対してこれがいちばん釣り合うため。ユーザー、2026-11-20)。
- ライブラリで角丸を変えたら、公開 → 画面ファイルで更新を受け入れる → 画面の角丸を点検する(部品の元の値と、画面の上書きの両方)。

## 2. 影

x / y / ぼかし / 広がり、色は黒の透明度。複数の層を重ねる段階がある。

| 名前 | 構成(x, y, ぼかし, 広がり, 色) |
|---|---|
| 2xs | 0, 1, 0, 0, 黒 5% |
| xs | 0, 1, 2, 0, 黒 5% |
| sm | (0, 1, 2, -1) + (0, 1, 3, 0)、黒 10% |
| md | (0, 2, 4, -2) + (0, 4, 6, -1)、黒 10% |
| lg | (0, 4, 6, -4) + (0, 10, 15, -3)、黒 10% |
| xl | (0, 8, 10, -6) + (0, 20, 25, -5)、黒 10% |
| 2xl | 0, 25, 50, -12、黒 25% |

フォーカスの表示は `focus/default`・`focus/destructive` のエフェクトスタイル(外側に3pxの輪)。

## 3. 未決事項

- [x] 標準の角丸(ボタン、入力、カード、シート)のどの段階を使うか → 1.2 で確定(2026-11-20)
  - 段階そのものは上の表(Figma = shadcn キットの標準)で確定。rules.md G4 の 4 / 8 / 16 / 100 は取り消し([2026-10-15 の決定](../decisions/2026-10-15-primary-foreground-and-radius.md))
- [ ] 影を使う場面の絞り込み。フラットなデザインにするなら、影ではなく線(border)で区別する方針もありえる
- [ ] Flutter での影の再現(`BoxShadow` は広がり・ぼかしの解釈が Figma と少し異なる)
- [ ] Dark モードでの影の扱い(暗い背景では影が見えにくい)
