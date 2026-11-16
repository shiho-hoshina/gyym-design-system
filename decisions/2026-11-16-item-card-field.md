# Item・Card・Field の使い分けとスタイルをそろえる(2026-11-16)

- 決定者: shiho-hoshina(線引きの言葉は Claude の提案をユーザーが調整)
- 影響: [components/card-and-list.md](../components/card-and-list.md) 0 章
- 覆す判断: [2026-07-09](2026-07-09-tappable-card-signal.md)「角丸 + 枠線は触れるサイン」(押せる行にも枠線を付けない)。カードの 4 種類(Standard / Elevated / Flat / Plain)もやめる

## 決めたこと

1. **使い分け**
   - Card: 決める操作(予約・購入・申し込み・入力)を求める塊。
   - Item: 読むだけ、または押して次の画面へ進むだけの、くり返し並ぶ行。
   - Field: チェックボックス・ラジオ・入力欄が主役の行(shadcn の使い分け)。`GYYM/ActivityGroupRow`・`GYYM/ActivityOptionRow` は Field に作り直す。
   - くり返さない読み物は、見出し + 本文。
   - shadcn 公式に Item と Card の使い分けはない(Item と Field の使い分けだけある)。
2. **Item のスタイル**: `Variant=Default`(押せる行でも Outline は使わない)、角丸 0。くり返し並ぶときだけ行の間に下線、最後の Item の下には線なし。
3. **Card のスタイル**: shadcn の Card 1 種類。角丸 26(`rounded-4xl`)、枠線 `custom/foreground\5`、影 `shadow/sm`、背景 `base/card`。
4. **パレットの色を直接使わない**。用途の変数(`3. Mode`)に置き換える([color.md](../foundations/color.md) 原則 1 の徹底)。

## 理由

- 「アクションを求めるもの」と「読み物」で部品を分けると、どちらを使うか迷わないため。「アクション」を決める操作に限ったのは、押して進むだけの行まで Card になるのを避けるため。
- カードの見た目が画面ごとに 26 / 18 / 12 の角丸、2 種類の枠線、影のあり・なしに分かれていたため、全画面で 1 つにそろえる。

## 進み具合

- [x] パレットの色のうち、値がまったく同じ用途の変数があるものを置き換えた(同日、Figma の画面ファイル。部品の外の 68 個のレイヤー。見た目は変わらない)。
  - `Warning/50`→`custom/amber\50 dark:amber\950`、`Warning/200`→`custom/amber\200 dark:amber\900`、`Warning/900`→`custom/amber\900 dark:amber\50`、`Success/700`→`base/success-text`、`info/700`→`base/info-text`、`grey/100`→`base/muted`、`grey/400`→`custom/grey-400 dark:grey-500`、`Secondary/700`→`custom/secondary-700 dark:foreground`、`colors/info-text-light`→`base/info-text`、`colors/warning-text-light`→`base/warning-text`
- [ ] 値が同じ用途の変数がない、または候補が複数ある色(下)。変数を足すか、近い変数にするかを決める(部品の差し替えが終わってから相談する。同日、ユーザーの判断)。案内・注意のカードを Alert にしたので、`Primary/100` の 8 個はなくなった。
  - 候補が複数: `Primary/50`(25 個、C の TOP。`base/accent` / `custom/primary-50 dark:input\50`)、`Primary/500`(11 個、C。`base/link` / `base/accent-foreground` / `custom/primary-500 dark:foreground`)、`Error/50`(4 個、E1-2・E5-4・I15・N4。値が同じなのは `base/destructive-foreground` だけで、用途が合わない)、`grey/50`(1 個、I5。値が同じなのは `base/sidebar` だけ)
  - 同じ値の変数がない: `brand/primary-dark` `#022B2B`(50 個、文字が中心。A・E ほか)、`Primary/100` `#B8F0E1`(8 個、案内のカードの枠線)、`Success/500`(6 個、E3・E5・I6・E7-1)、`Warning/500`・`Warning/800`(各 4 個、G1・G3・L1・L2)、`Secondary/500`(3 個、L1・L2)、`Error/700`(2 個、I4・I8)、`Success/50`(2 個、M4・M5)、`Error/200`(1 個、E5-4)、`text/primary`(1 個、C2)
- [ ] ライブラリのキットの Card の影を 2 重から `shadow/sm` に変える。`GYYM/FacilityCard`・`GYYM/ShopCard` も同じにする。画面だけで上書きしている Card(C2 の角丸 14 など)を戻す。
- [x] D5・D6(`_v2` の画面)を 0 章に合わせた(同日、ユーザーの依頼)。元の `D5 施設詳細`・`D6 プログラム詳細`(以前の版として残しているアートボード)は変えていない。
  - プログラムの行(D5・D5-2・D5-6、各 4 行): Item を `Outline` → `Default`、角丸 0、行の間に Separator、列の間 12 → 0。
  - 基本情報・持ち物・設備・注意事項の行(D5-5、D6-3〜D6-5): 角丸 10 → 0。D6-3〜D6-5 は行の間に Separator を足し、列の間を 0 にした(D5-5 はもともと Separator あり)。
  - レビュー(D5-4): 評価のまとめ(4.8・44 件)は読み物なので Card から出して、そのまま置いた。レビュー 2 件は Card → Item(`Default`)にし、`Review List` にまとめて間に Separator を置いた。
  - その後、ユーザーが D5 のプログラムのリストを「画面の幅いっぱい・下線も端まで・Item は `Size=default`・タブの下の `Content` の上の余白 12px」に変えた。同じ形を D6-3〜D6-5 に当てた(同日。D6 のタブの下の `Content` はもともと 12px)。ルールは card-and-list.md 0-3。
  - スケジュールのカード(D5-3、D6・D6-2・D6-6)は「予約」の決める操作があるので Card のまま。満員で予約ボタンのない枠も、同じ一覧なので Card のまま。
- [ ] `GYYM/ActivityGroupRow`・`GYYM/ActivityOptionRow` を Field に作り直す。
- [x] 強調・注意・選択中のカードの扱いを決め、Figma の画面に当てた(同日、ユーザーの判断。card-and-list.md 0-5)。案内・注意 17 個を Alert、選ぶカード 7 個を Field の選べるカード(RadioButton Box)にし、選ぶ操作のないカード 7 個の色の枠線をふつうの枠線に、I1'・I1'' の期限間近の 2 個は枠線なしにした。
  - キットの Alert には注意(オレンジ)の種類がないため、いったん注意も `Default` にした → 同日、ユーザーの判断で Alert の `Default` を info の色にし、注意の `Variant=Warning`(warning の色)を足した。ダークモードの色も決めた([color.md](../foundations/color.md) 2 章)。変数を 8 個足した(info 4、warning の説明 1、注意とエラーのダークの背景 2、エラーの枠線 1)。
  - [x] ライブラリを公開し、画面の注意の Alert 9 個(E1-1・E1-3・E1-4・E5-3・I1・I1'・I1''・I13・I15)を `Variant=Warning` にした。案内の 8 個も公開版の `Default`(info の色)になったことを確認した(同日)。
- [x] E4 の第 1・第 2 希望を Item(`Default`・`sm`)にし、間に Separator を置いた。× のクリアボタンのアイコンは `base/muted-foreground`([icon.md](../foundations/icon.md))。I8 のカード 2 行は Item のスタイル(枠線・背景なし、角丸 0、余白 12・14)にして、間に Separator を置いた(同日、ユーザーの判断)。
- [x] I11 の購入プラン 3 枚をキットの Card(`sm`)に、E7-1 の予約 7 行と I1'・I1'' のポイントの内訳を Item(`Default`・`sm`)+ Separator にした(同日、ユーザーの判断。Claude の提案に同意)。
  - Item のタイトル・説明はスロットの中にあり、部品のプロパティで変えられない(または隠せない)ため、文字を直接書き換える・隠す。
- [ ] HTML モックの `.card.elevated` / `.flat` / `.plain` と `.list` を 0 章に合わせる(モックはあとでまとめて反映)。
