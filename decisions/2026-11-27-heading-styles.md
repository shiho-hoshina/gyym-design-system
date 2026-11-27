# 見出しとラベルのスタイルを役割で決め、大見出しを GYYM/PageHeading にする(2026-11-27)

- 決定者: ユーザー(Claude の定義案に「全部進めて」)
- 影響: [foundations/typography.md](../foundations/typography.md) 4 章、[components/card-and-list.md](../components/card-and-list.md)、[figma/library.md](../figma/library.md)
- 一部を覆す判断: [2026-11-26](2026-11-26-field-legend-label.md) で G1・G3「評価」、A3「メール配信設定」を `Field / Legend` の `Variant=Label` にした → `GYYM/SectionHeader` に変えた

## 決めたこと

1. 見出しは h1(大見出し)と h2(セクション見出し)の 2 段。h3 は作らない。ラベル(入力欄のラベル・Legend・項目名)は見出しではない。詳しくは typography.md 4 章。
2. **見出しかラベルか**は「そのまとまりの答えは 1 つか」で決める。答えが 1 つなら Legend(ラベル)、中にそれぞれ名前の付いた問い・設定がいくつもあるなら h2(`GYYM/SectionHeader`)。
3. `text-lg/leading-normal/bold` は見出しに使わない。部品の中の大きめのタイトル(`GYYM/PlanChoice` のプラン名、H1 のユーザー名)だけ。宣伝の文(B1 のキャッチコピー)はこの定義の外。
4. Item・Card の中のタイトル(E の予約内容の施設名・プログラム名など)は見出しではない。部品の中のタイトルとして別に決める(未着手)。
5. h1 + 説明文の組を `GYYM/PageHeading` にした(`Align=Left / Center`)。

## Figma で直したもの

- G1・G3「評価」、A3「メール配信設定」: `Field / Legend` → `GYYM/SectionHeader`。中のまとまりの枠を `Section` にし、見出しと中身の間を 8(`spacing/2`)。G1・G3 は中に「総合評価」などのラベルがあるので、「評価」が同じ text-sm だと上下の関係が見えなかった。
- M4 法人契約案内の企業名: `text-lg` → `text-xl/leading-normal/bold`(画面の主題なので h1)。
- C1-2 の「フィットネス」「ウェルネス」と中身の間: 12 → 8(`spacing/2`。C1・C2 と同じ)。
- ライブラリに `GYYM/PageHeading` を作った(「Section Header」セクション)。**公開と、画面の差し替えは公開のあと**。

## 定義案から変えたこと

- 定義案では C1・C2 の「人気のアクティビティ」を h2 にする案だったが、実際の文言は「フィットネス」「ウェルネス」で、h2「アクティビティから探す」の中の小分けだった。h2 にすると見出しが入れ子(h3)になるため、`Field / Legend` の `Variant=Label` のまま(ボタンのまとまりの名前 = ラベル)。library.md の「見出しのラベルは `Field / Legend`(Variant=Label)」のとおり。

## 理由

- 見出しとラベルが見た目(大きさ)で選ばれていて、同じ役割でも text-base / text-sm、間 4〜20 とばらついていたため。役割(HTML の h1・h2・label・legend・dt)で決めると、実装とも対応がとれる。
- h1 + 説明文は 10 画面以上で同じ形だが、間が 4 と 8 に分かれていた(E3・E5 は 4)。部品にしてそろえる。

## 残り

- [x] ユーザーが `GYYM/PageHeading` を公開した(2026-11-27)。
- [x] 13 画面の h1 + 説明文を PageHeading に差し替えた(2026-11-27)。
  - Left: E3・E5-1・E5-2・E5-4・E5-5・I6(`Show Description` オフ)・I15・M3・M6。E3・E5 は見出しと説明文の間が 4 → 8 になった。
  - Center: A2・A6-1・A6-2・A6-3・B4。アイコンは元の HugeIcon(`finger-print`・`loading-03`・`alert-circle`・`checkmark-circle-02`・`mail-01`、`base/accent-foreground`)を、PageHeading の中の `Empty / Media` の `IconPlaceholder` の中で差し替えた。
  - E5-3: 見出しの下に太字の期限の文(`text-sm/leading-normal/bold`・`base/foreground`)と説明文が続く。太字は PageHeading の説明文に入らないため、`Stack`(間 8 `spacing/2`)に PageHeading(`Show Description` オフ)・太字の文・説明文を並べた。必ず読んでほしい文が見出しの下に来るときは、この形にする。
  - M1(Badge + 見出し + 日付)は形が違うので対象外。
- [ ] Item・Card の中のタイトルのスタイル。
