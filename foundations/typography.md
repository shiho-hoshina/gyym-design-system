# タイポグラフィ(初稿・暫定)

- 原本: [`tokens/tokens.json`](../tokens/tokens.json) の `typography`
- 正: Figma の変数コレクション `4. Custom`(見出し、Desktop / Mobile の2モード)と、テキストスタイル `text-*`
- 状態: **暫定**。キットの初期値のまま。GYYM 向けの調整(特に日本語)は未着手。

## 0. 全体のルール(2026-11-16)

- **MUST**: 文字は、**Luma ライブラリ(「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」)にあるテキストスタイル(`text-*/leading-*/<太さ>`)だけ**を使う。画面でサイズ・行の高さ・太さ・フォントを直接入れない。
  - Figma では、文字に必ずテキストスタイルを当てる(スタイルが外れた文字や、スタイルを当てたあとで数値を上書きした文字を残さない)。
  - 必要な大きさ・太さがライブラリにないときは、画面で作らず、ライブラリにスタイルを足して公開してから使う(色の [2026-11-11 の判断](../decisions/2026-11-11-design-system-colors-only.md) と同じ考え方)。
  - 例外は、行数に合わせて文字を小さくするヘッダーのタイトル([navigation.md](../patterns/navigation.md) 3 章)だけ。このときも 14px・12px・10px のライブラリのスタイルに付け替える。
  - 理由: 画面ごとに数値を入れると、同じ役割の文字の大きさがばらつき、実装でもトークンにつながらないため(2026-11-16、ユーザーの判断)。

## 1. フォント

| プラットフォーム | 日本語 | 欧文 |
|---|---|---|
| Web | Noto Sans JP | Noto Sans JP |
| iOS | Hiragino Sans | SF Pro |
| Android | Noto Sans JP | Roboto |

- ブランドの欧文(GYYM のワードマークなど)は **Lexend Deca**(移行元: `gyym-mockup/design-system/rules.md` の G4。2026-09-30 頃の決定)。
- Figma の `font/font-sans`(コレクション `2. Theme`)は **Noto Sans JP** に設定済み(Web 基準)。iOS/Android のフォントは Figma 上では指定せず、実装側で指定する。
- 見出し(heading-*)のウェイトは **Bold(700)**。Noto Sans JP には 600 がない(Thin / Light / DemiLight / Regular / Medium / Bold / Black)ため、Figma の `4. Custom` の見出しウェイトを `font-weight/bold` に付け替えた(`font-weight/semibold` の値 600 は変えていない)。
- Figma のテキストスタイル(309個)はフォントファミリーを `font/font-sans` に、ウェイトを `font-weight/*` に結び付けているため、変数の変更で**すべて Noto Sans JP に切り替わった**。
- Noto Sans JP にないウェイトは、Figma が次のように近いものに置き換えて表示している(名前は元のまま)。

| スタイル名 | Figma 上の実際の表示 |
|---|---|
| thin、extralight | Thin |
| light | Light |
| normal | Regular |
| medium、**semibold** | Medium |
| bold、extrabold、black | Bold |
| italic、underlined、strikethrough | Regular(イタリックなし) |

- 見出し以外の `semibold` スタイルは、Figma 上では Medium(500)で表示される。
- **Button のラベルは Bold(700)**(テキストスタイル `text-sm/leading-normal/bold`、xs サイズは `text-xs/leading-normal/bold`)。Link ボタンのホバーは下線つきの `underlined (bold)` スタイル。
- 本文のウェイトは未選定。

## 2. 見出し(Desktop / Mobile)

| トークン | Desktop(サイズ / 行の高さ / 字間) | Mobile(サイズ / 行の高さ / 字間) |
|---|---|---|
| heading-xl | 60 / 60 / -1.5 | 48 / 48 / -1.2 |
| heading-lg | 48 / 48 / -1.2 | 36 / 40 / -0.9 |
| heading-md | 36 / 40 / -0.9 | 30 / 36 / -0.75 |
| heading-sm | 24 / 32 / -0.6 | 20 / 28 / -0.5 |

単位は px。字間はマイナスで詰めている(英字向けの設定)。

## 3. 文字サイズの段階(確認できたもの)

| 名前 | サイズ / 行の高さ |
|---|---|
| 2xs | 10 / 12(leading-none は 10 / 10)。最小サイズ。ボトムナビのラベルなど(2026-10-16 追加) |
| xs | 12 / 16 |
| sm | 14 / 20 |
| base | 16 / 24 |
| xl | 20 / 28 |
| 2xl | 24 / 32 |
| 3xl | 30 / 36 |
| 4xl | 36 / 40 |
| 5xl | 48 / 48 |
| 6xl | 60 / 60 |

`lg`(18px 前後)は今回の読み取りで確認していない。

## 4. 見出しとラベル(2026-11-27。[判断](../decisions/2026-11-27-heading-styles.md))

役割(HTML でいうと何か)で選ぶ。見た目の大きさで選ばない。

### 4-1. 見出し

| 段 | 役割 | 使うもの | 中身との間 | 例 |
|---|---|---|---|---|
| h1 大見出し | 画面の主題。1 画面に 1 つまで | `GYYM/PageHeading`(見出し `text-xl/leading-normal/bold`・`base/foreground`、説明文 `text-sm/leading-normal/normal`・`base/muted-foreground`)。説明文がつかない詳細画面の名前(D5・D6・M4)は `text-xl/leading-normal/bold` の文字 | 説明文と 8 | 結果・案内(A2・A6・B4・E3・E5・I6・I15・M3・M6)、詳細の名前、H1 マイページのユーザー名(マイページの見出しの役割) |
| h2 セクション見出し | 本文の中のまとまりの名前 | `GYYM/SectionHeader`(text-base bold) | 8 | TOP、予約、マイページ、設定のグループ、G1「評価」 |

- h3 は作らない。h2 の下をさらに分けたくなったら、画面を分けるか、Item・Card・ラベルで受ける。
- AppBar のタイトル、Empty・Alert・Dialog のタイトルは部品の中の文字なので、この表には入れない。
- ライブラリの `heading-sm`(Mobile 20/28)は h1 と同じ大きさだが、字間がマイナスで日本語に合わないため、`text-xl` のスタイルを使う。
- `text-lg/leading-normal/bold` は見出し・タイトルに使わない。カードの中の数字の強調だけ(4-4)。

### 4-2. ラベル(見出しではない)

| 役割 | 使うもの | 中身との間 |
|---|---|---|
| 入力欄のラベル(label) | `Field` のラベル(text-sm normal) | 部品のまま |
| 1 つの問いの選択肢のまとまり(legend)、ボタンのまとまりの名前 | `Field / Legend` の `Variant=Label`(text-sm normal) | フォームは 12、C1・C2 のボタンのまとまりは 8 |
| 表示だけの値の項目名(dt) | `text-xs/leading-normal/normal`・`base/muted-foreground` | 値のすぐ上 |

### 4-3. 見出しかラベルか

- **そのまとまりの答えは 1 つか**で決める。
  - 答えが 1 つ → Legend(例: B2「通える曜日」「時間帯」「運動レベル」、N3「退会理由を教えてください」)。
  - 中にそれぞれ名前の付いた問い・設定がいくつもある → h2 `GYYM/SectionHeader`(例: G1・G3「評価」、A3「メール配信設定」、H2「基本情報」)。
- 見出しは bold、ラベルは normal。

### 4-4. Item・Card の中のタイトル(2026-11-27。[判断](../decisions/2026-11-27-item-card-title.md))

**1 件に主役のタイトルは 1 つ。ほかは補足**にする。太字を 2 つ重ねない。

| 段 | 役割 | スタイル | 例 |
|---|---|---|---|
| タイトル(大) | 写真付きで画面幅いっぱいのカード・行の主役の名前 | `text-base/leading-normal/bold`・`base/foreground` | `GYYM/ShopCard` の店舗名、`GYYM/TimetableItem` の施設名、E の予約内容のプログラム名、G のレビュー対象、F1・L1・L2 の行、`GYYM/PlanChoice` のプラン名 |
| タイトル | それ以外の、補足が続くカード・行の主役の名前(幅の狭いカード、写真のない行、カードの中の行) | `text-sm/leading-normal/bold`・`base/foreground` | E7 の予約一覧と C2 の予約カードのプログラム名(2026-12-02 から。日時も同じスタイルで、太字が 2 つ並ぶ例外)、`GYYM/FacilityCard`(幅 256)、`GYYM/PlanItem`(ShopCard の中)、D5 のプログラムの行、I1 のプラン、J の端末名、L3 の行(頭文字のアバターは写真に数えない) |
| メニューの行 | 1 行だけで、押すと次へ進む行 | `text-sm/leading-normal/normal`・`base/foreground` | N1 の設定、I1「追加購入」 |
| 補足 | タイトルの下(または上)の情報。施設名・講師・駅・日時・ポイントなど | `text-xs/leading-normal/normal`・`base/muted-foreground` | E の予約内容の施設名、FacilityCard の駅・ポイント |
| 数字の強調 | カードの中で一番見せたい数字(時刻・価格) | `text-lg/leading-normal/bold` | D5-3・D6・D6-6 のスケジュールの時刻・価格 |

- 補足の行の高さは `leading-normal`(`leading-none` は使わない。2 行になったときに詰まるため)。
- 項目名 + 値の行(E1 の「日時」「講師」、H2 のプロフィール)はタイトルではなく、4-2 の項目名(dt)の仲間。
- 「写真付きで画面幅いっぱいなら大きく」の理由: 写真のある行は高さが出るので、名前が小さいと写真に負けるため(Claude の判断、ユーザーが同意)。

### 4-6. 読み物の行間(2026-11-27。[判断](../decisions/2026-11-27-reading-line-height.md))

- **段落の本文**(長い文章を読ませるところ)は、行間を文字サイズの **180%** にする。テキストスタイルは `text-sm/leading-reading/normal`・`text-sm/leading-reading/bold`(14px → 行の高さ 25.2px)。
  - 当てる: 施設・プログラムの説明(D6)、レビュー本文(G2・D5-4)、施設の注意事項(D5-5)、お知らせの本文(K2)、キャンペーンの本文と条件(M1)、「パスキーとは」の説明(J1・J3・J4)、規約など。
  - 当てない: 部品の中の短い説明文(`GYYM/PageHeading`・`Field`・`Alert` の説明、Item の補足)、画面の先頭の 1〜2 文の案内(A4・B2・I3・I11・M4 など)、値の一覧(D5-5 の営業時間・設備、H2 の住所)、タイトル。これらは `leading-normal` のまま。
  - 段落の中の一部を太字にするときは `text-sm/leading-reading/bold` を使い、行間をそろえる。
- 値は % で持つ(px の変数にはつながない)。180% は 4px 刻みに乗らないが、読みやすさを優先する。
- コード: `line-height: 1.8`。Tailwind はテーマに `--leading-reading: 1.8` を足して `leading-reading` で使う(Tailwind の `leading-relaxed` は 1.625、`leading-loose` は 2 で別もの)。Flutter は `TextStyle(height: 1.8)`。
- 理由: Luma の `leading-normal`(text-sm は 14/20 = 約 143%)は、日本語の長い文章では行が詰まって読みにくいため(ユーザーの判断)。

### 4-5. この定義の外

- 宣伝の文(B1 のキャッチコピー)、残高などの大きな数字の表示(I1 の `text-4xl`、C2 の `text-2xl`)。

## 5. 未決事項

- [ ] 日本語に合わせた字間・行の高さ(見出しのマイナス字間は日本語には合わない可能性が高い)
- [x] 見出しとラベルの使い分け(2026-11-27、4 章)
- [x] Item・Card の中のタイトル(2026-11-27、4-4)
- [x] 読み物の行間(2026-11-27、4-6)
- [ ] 本文・キャプションのスタイル
- [ ] 使うウェイトの絞り込み(キットには9種類以上ある)
- [ ] Flutter 側のテキストスタイルとの対応(OSのフォント拡大設定への対応を含む)
