# 入力欄・メニューの行・Button の高さを見直す(default 44px)(2026-11-19)

- 決定者: ユーザー(Claude が 44px 未満の部品を洗い出し、ユーザーが範囲と値を決めた)
- 影響: [components/button.md](../components/button.md)、[foundations/accessibility.md](../foundations/accessibility.md) 2 章、[figma/library.md](../figma/library.md) 5 章、ライブラリ(Luma)の入力系の部品

## 困っていたこと

キットの入力欄の高さは 36px(Web の標準)で、タップ領域の最小 44pt([accessibility.md](../foundations/accessibility.md) 2 章)に届いていなかった。

## 決めたこと

ライブラリの部品そのものを変える(画面側で上書きしない)。高さは変数(`height/*`・`spacing/*`)につないだまま、つなぐ先を変えた。

| 部品 | 変更前 | 変更後 |
|---|---|---|
| `Input`(全 15) | 36(`height/h-9`) | **44**(`height/h-11`) |
| `InputGroup`(Type=Input の 5) | 36 | **44**。Type=Textarea(108)はそのまま |
| `InputOTP / Slot`(全 5) | 36×36 | **44×44**(幅も `width/w-11`。四角のまま)。`InputOTP` も 44 になる |
| `Select`(Size=default の 6) | 36 | **44** |
| `Select`(Size=sm の 6) | 32(`height/h-8`) | **36**(`height/h-9`)。default と高さの差を残すため |
| `Combobox / Item`(入力欄の部分、全 10) | 36 | **44** |
| `Date Picker`(全 12)・`Time Picker`(全 3) | 36 | **44** |
| `Select Menu / Item`(全 6) | 36(上下の余白 8) | **44**(上下の余白 `spacing/3`、12) |
| `Combobox / Menu Item`(Type=Simple の 3) | 36(上下の余白 8) | **44**(上下の余白 12)。説明つき(54)はそのまま |

## 変えなかったもの

- `Multiple Selection Item`(32px、`GYYM/SearchInput` の中のチップ): 今のまま(ユーザーの判断)。[2026-10-29 の判断](2026-10-29-componentize-all-ui.md)どおり。
- `Textarea`(64)、`GYYM/SearchInput`(44)は、もとから 44 以上。
- Label・Separator・入力欄の中のアイコンや文字(`InputGroup / Addon Inline` の Icon・Text・Kbd など)は、押すものではないので対象外。

## 残り

- [x] Button のサイズの見直し → 下の「Button の高さ」で決めた(同日)。
- [x] ライブラリの公開と、画面ファイルでの更新の受け入れ(ユーザー、同日)。点検の結果は下の「画面の点検」。

## Button の高さ(同日、ユーザーが案 1 を選んだ)

default を 44 にし、それを基準にほかのサイズを決めた。使う変数はもとからあるものだけ(案 2 の lg 52 は変数を足す必要があり、採らなかった)。左右の余白は変えていない。

| Size | 変更前 | 変更後 |
|---|---|---|
| xs / icon-xs | 24 | **32**(`height/h-8`) |
| sm / icon-sm | 32 | **36**(`height/h-9`) |
| default / icon | 36 | **44**(`height/h-11`) |
| lg / icon-lg | 40 | **48**(`height/h-12`) |

- `Button` の 264 個のバリアントすべて。アイコンだけのボタンは正方形のまま。
- 入力欄の中のボタンも 32px になった: `InputGroup / Addon Inline` の Button(icon-xs)・Dropdown(xs)、`Combobox / Item` の中の Button(icon-xs)。44px の入力欄の中に収まる。
- `Date Picker / Button`(Button のインスタンスではない部品)も 24 → 32 にそろえた(変数につながっていなかったので、値を直接変えた)。
- xs・sm・icon-xs・icon-sm は 44 未満のまま。画面で使うときは、実装でタップを受ける範囲を 44 以上に広げる([accessibility.md](../foundations/accessibility.md) 2 章、[2026-11-16 の判断](2026-11-16-tap-area-android.md))。
- 影響(予測): 全画面のボタンが大きくなる。ヘッダーの戻る(icon-lg)は 40 → 48、お気に入り(icon-sm)は 32 → 36。ステータスバーの下の余白や AppBar の高さが変わるかもしれないので、更新を受け入れたあとに画面を点検する。

## 画面の点検(同日、更新の受け入れのあと)

Native APP ‐ Renewal の全 14 ページ(old・検討・参考のセクションを除く)で、入力欄・Button と、それを中に持つ GYYM 部品の周りを点検した。

- 直した: D5 系 5 枚(D5・D5-3・D5-4・D5-5・D5-6)の写真の上のお気に入り(icon-sm)が 32 → 36 になり、右の余白が 12px になっていた。右から 16px に戻した([2026-11-16 の判断](2026-11-16-detail-hero-photo.md) 7)。
- 直した: B2 の時間帯の `Select` 2 つで、画面側の高さの上書き(`height/h-9`)が残り、1 つが 36px のままだった。上書きを `height/h-11` にして 44px にそろえた。
- 問題なし: C1(スクロール後)の AppBar が本文に重なるのは、もとからの作り(ヘッダーが上に重なる)。E5-1 の中身の枠が 33px はみ出しているが、スクロールする中身で、下のボタンの帯とは重なって見えない。
- ライブラリ: `GYYM/SectionHeader` は高さ 32px で固定のまま、中の Link ボタン(sm)が 36px になり、上下に 2px ずつはみ出していた。→ いったん 36px にしたが、同日に**中のボタンを xs(32px)にそろえ、高さを 32px(`height/h-8`)に戻した**(ユーザーの判断)。
  - 調べ直すと、はみ出していたのは非表示の `Inline Link`(sm)で、表示している右端の `Action` はもとから xs(32px)だった(Claude が点検で非表示のボタンを数えていた)。`Inline Link` も xs にしたので、表示したときの文字は前より小さくなるかもしれない(予測)。
  - xs は 44px 未満なので、実装でタップを受ける範囲を 44 以上に広げる。
- [ ] SectionHeader の変更の公開と、画面ファイルでの更新の受け入れ(ユーザー)。

## 入力欄の左右の余白を 16px にする(同日、ユーザー)

- 入力欄の左右の余白を、キットの 12px(`spacing/3`)から **16px(`spacing/4`)** にした。対象はユーザーが「入力欄すべて」を選んだ: `Input`(15)・`InputGroup` の Type=Input(5)・`Select`(12。sm も)・`Date Picker`(12)・`Time Picker`(3)・`GYYM/SearchInput`(14)。
- `Combobox / Item` の Default・Invalid は、左 16px・右 8px(`spacing/2`)。右端の開閉ボタン(icon-xs、32px)の中に 8px の余白があるので、矢印が端から 16px に見える(もとは右 4px で、見た目 12px)。
- `Combobox / Item` の Type=Multiple(チップを並べる欄)は、もとの 6px のまま(チップの角丸の背景を端に寄せるため。Claude の判断)。
- 画面で、入力欄の中の文字の位置が 4px 右に寄る。
- 画面の点検(余白の公開・更新のあと): 全 14 ページで、画面側の余白の上書き(12px)が残っていた入力欄 6 個を `spacing/4` に直した。B2 の `Select` 2 つ、C「GYYM_Result_App_Luma(実装用)」の `GYYM/SearchInput`、I5 の `Input`、N4-2 の `Input` 2 つ。ほかに、余白が広がって中身がはみ出した入力欄はなかった。

## Radio・Toggle の上下の余白(2026-11-20、ユーザー)

ユーザーがライブラリで変更し、公開した。

- `Radio` の default: 上下に 14px の余白を足した。
- `Toggle` の lg: 上下の余白を 14px にした。
- ねらいはタップ領域を 44 に近づけることだと考えられる(予測。値の意図はユーザーに未確認)。
- [x] 画面ファイルでの更新の受け入れと、画面の点検(同日)。
- 点検の結果(全 14 ページ。old・検討・参考のセクションを除く):
  - 直した: H3「プロフィール編集」の性別の `RadioButton` 3 つ(`Field Group` の中の `Radio Group`)。余白は 14px なのに高さが 16px のまま計算されず、丸と文字が下の行に食い込んでいた。高さの HUG をかけ直して 44px にした(画面が 84px 縦に伸びた)。
  - 直した: C の `GYYM/Drawer`「詳細条件検索」2 枚の利用方法の `RadioButton` 6 つ。画面側で上下の余白を 16px(`spacing/4`)に上書きしていて 48px だった。ライブラリと同じ `spacing/3-5`(14px)につなぎ直して 44px にそろえた。
  - 問題なし: B の `RadioButton`(44px)。I11 の `GYYM/PlanChoice` の中の Radio(Control Placement=End、16px)は、カード全体を押す作りなので対象外。Type=Box(71px)も 44 以上。
  - 気になる点: B2 の `Toggle` lg(文字だけ、7 個)が **42px**。上下 14px + 文字(`text-sm/leading-none`、14px)で 42 になる。ライブラリの部品が 44px なのはアイコン(16px)が見えているため。文字だけの lg も 44 にするなら、ライブラリで最小の高さを 44 にする必要がある。
    - → 同日、ユーザーの判断で `Toggle` の Size=lg(10 個)の最小の高さを `height/h-11`(44)につないだ。文字だけでも 44px になり、文字は上下の中央。
- [x] Toggle の変更の公開と、画面ファイルでの更新の受け入れ(ユーザー、同日)。B2 の Toggle 7 個が 44px(44×44 の丸)になり、`Toggle Group` も 44px で、はみ出しはなかった。Toggle の lg を使っている画面は B2 だけ。
