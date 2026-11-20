# タブバーを浮いた角丸の形にし、選択中のタブに背景を敷く(2026-11-20)

- 決定者: ユーザー(参考画像を添えて「ボトムナビゲーションを角丸のスタイルに変更して」)。細かい形(余白・高さ・影の段階)は Claude の判断
- 対象: ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」の `GYYM/TabBar`(31544:2039)と `GYYM/TabItem`(31544:2038)
- 影響: [patterns/navigation.md](../patterns/navigation.md) 1 章、[foundations/icon.md](../foundations/icon.md)、[foundations/color.md](../foundations/color.md)、[figma/library.md](../figma/library.md)
- 以前の判断: [2026-11-10 アイコン・ステータスバー・タブの統一](2026-11-10-icon-statusbar-tabs-unification.md)(選択中のタブはアイコンとラベルを `base/primary`)

## 決めたこと

1. タブバーを、画面幅いっぱいの白い帯から、**左右と下に余白を取った浮いた角丸(ピル型)のバー**にする。
   - 外枠(`GYYM/TabBar`)は透明。上 8px・左右 16px の余白。バーの周りから後ろの画面の中身が見える。
   - バー(`Bar`)は 343×64px。塗り `base/card`、枠線 `base/border` 1px(内側)、角丸 `border-radius/rounded-full`、影 `shadow/lg`、内側の余白 6px。
   - 下のセーフエリア(26px、ホームインジケーター)は今までどおり。部品の高さは 83px → **98px**。
2. 選択中のタブ(`GYYM/TabItem` の `State=Active`)に、**角丸(`rounded-full`)の薄い背景 `base/accent`** を敷く。
3. 選択中のタブのアイコンとラベルの色は **`base/accent-foreground`** にする(以前は `base/primary`)。
   - `base/accent`(#E6FAF5)の上の `base/primary`(#00CCA3)は 1.90:1 で、最低基準 2.0:1([判断](2026-11-04-contrast-minimum.md))に届かないため。
   - Figma の `base/accent-foreground` は Light で `Primary/500`(#00B594)。accent の上で 2.41:1。
4. バーの背景は不透明の白にする(半透明 + ぼかしにはしない)。写真の上でも文字が読めるようにするため。

## 理由

- 参考画像(動画配信アプリの浮いたタブバー)の形にそろえる。iOS 26 のタブバーも浮いた形になっており、iOS らしさとも合う(予測)。

## 注意・残り

- 画面ファイル(Native APP ‐ Renewal)への反映は、ユーザーがライブラリを公開して更新を受け入れてから。そのあとで次を点検する。
  - 部品の高さが 15px 増えるので、タブバーを置いた画面で、バーの位置(下端に固定されているか)と中身の下の余白(`foundations/layout.md` の 32px)がずれていないか。
  - 画面側で選択中のタブのアイコンに `base/primary` の上書きが残っていると、新しい色にならない(ライブラリの `GYYM/TabBar` の中の「探す」にも残っていたので直した)。
- `foundations/color.md` の表では `accent-foreground` を `primary/800` と書いていたが、Figma の値は `Primary/500`。2026-11-20 に Figma に合わせて `color.md` を `primary/500` に直した(ユーザー指示)。
- Dark モードでの見え方は未確認。

## 追記(2026-11-20): Dark モードの確認

ライブラリで `GYYM/TabBar` を `3. Mode` の Dark に切り替えて確認した(画面ファイルは変えていない)。

| 組み合わせ | Dark | Light |
|---|---|---|
| 選択中の文字・アイコン / 選択の背景(`accent-foreground` / `accent`) | #FAFBFA / #4A5350 = 7.66 | 2.41 |
| 選択していないタブ(`muted-foreground` / `card`) | #9AA29E / #1F2624 = 5.90 | 4.88 |
| バー / 画面の背景(`card` / `background`) | #1F2624 / #0F1413 = 1.20 | 1.00 |
| 枠線 / バー(`border` = 白 10% / `card`) | 約 1.3(計算は予測) | 1.25 |
| ホームインジケーター / 背景 | 17.92 | 18.59 |

- 文字とアイコンは、どれも基準の 2.0:1 を満たしている。
- 選択中の背景は Dark ではグレー(`grey/600`)、文字は白で、**ブランド色(緑)が出ない**(`base/accent` と `base/accent-foreground` の Dark の値がグレー系のため)。
- バーと背景の差は小さい(1.20)。影は暗い背景ではほぼ見えず、枠線(白 10%)でバーの形が分かる。
- ステータスバー・ヘッダー(Dark では black)とも色の役割はそろっている(予測)。
- **Dark の選択中のタブは、グレーの背景 + 白文字のままにする**(2026-11-20 ユーザー判断)。変数(`base/accent`・`base/accent-foreground`)の Dark の値は変えない。

## 追記(2026-11-20): 公開後の画面の点検

ライブラリの公開後、Native APP ‐ Renewal の全ページ(old / 検討 / 参考 のセクションを除く)でタブバーのある 12 画面を点検した。12 画面すべてが新しい部品(高さ 98px)だった。

- **訂正(同日)**: 「選択中のタブのアイコンに `base/primary` の上書きは残っていない」と一度報告したが、誤りだった。項目のレイヤー名が `TabItem / …` ではなく `GYYM/TabItem` のものを点検から漏らしていた。ユーザーが H1 の Dark でマイページのアイコンが緑のままなのに気づき、バーの中の項目を名前でなく並び順で全部たどって点検し直した。
  - `base/primary` の上書きが残っていた 5 画面(H1、E7-1、E7-2、F1、F2)の選択中のアイコンを `base/accent-foreground` につなぎ直した。C の 5 画面と E3 は問題なし。
  - Light では primary(#00CCA3)と accent-foreground(#00B594)が近い色なので、上書きが残っていても目で見て気づきにくい。点検は Dark でも撮って行う。

- **C(TOP)の 4 画面**(C1_v2、C2 予約あり / 予約なし / 会員登録直後): タブバーが中身の上に重なる作り。中身(Body)の下の余白が `spacing/28`(112px、古い 83px のタブバーに合わせた値)のままで、中身の最後からバーの上端まで 22px しかなかった。`spacing/32`(128px)に替え、38px にした。`spacing/30` は変数にないため、32px に届く一番近い段階を選んだ(Claude の判断)。
  - C1_Scrolled は、ヘッダーの色の変化を見せるための絵なので触っていない。
- **E3・E7-1・E7-2・F1・F2・H1**: タブバーを中身の下に並べて置く作り。中身の最後からバーまでは 40px(中身の下の余白 `spacing/8` の 32px と、タブバーの透明な上の余白 8px の合計)。そのままにした。
- **H1**: 外側の `Container` の塗りが `base/primary` で、バーの周りの透明な部分から緑の帯が見えた。外側の `Container` を `base/background` に替えた(AppBar・Profile はそれぞれ自分の塗りを持っているので、上の部分の見た目は変わらない)。
- 注意: 今後タブバーを置く画面では、**タブバーの後ろ(外側の枠)の色が見える**。ブランド色などの塗りを外側の枠に付けない。
