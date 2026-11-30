# D5-5 の項目名と値を H2 の組み方にそろえる(2026-11-30)

- 決定者: ユーザーの指示(「D5-5 を H2 プロフィール表示に合わせて」)
- 影響: [components/card-and-list.md](../components/card-and-list.md) 0-3「項目名の下に値を置く行」

## したこと

- D5-5 施設詳細_v2(基本情報)の 7 行(重要なお知らせ・所在地・アクセス・営業時間・電話番号・設備・注意事項)の文字を変えた。
  - 項目名: Medium 14・`base/foreground`(テキストスタイルなし)→ `text-xs/leading-normal/normal`・`base/muted-foreground`
  - 値: `text-sm/leading-normal/normal`・`base/muted-foreground` → 同じスタイル・`base/foreground`
  - 注意事項の値だけは `text-sm/leading-reading/normal`(typography.md 4-6 で読み物に当てる、としているため)。
- 組み方(`Item` `default` の `ItemContent` に縦並び・間隔 4・行の間に Separator)はもとから H2 と同じなので、そのまま。

## 理由

- 同じ「項目名の下に値を置く」役割なのに、D5-5 は項目名が濃く値が薄い、H2 は項目名が薄く値が濃いと、強さが逆になっていた。
- typography.md 4-2 の「表示だけの値の項目名(dt)」は `text-xs`・muted なので、H2 のほうがルールどおりだった。

## 残り

- [x] 同じ縦並びの組み方の E4・E5(第 1〜第 3 希望)は、値が `text-sm` **bold**。押して選ぶ行で役割が違うので、今のままにする(同日、ユーザーの判断)。
