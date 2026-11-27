# フォームの見出し(Field / Legend)を Field のラベルにそろえる(2026-11-26)

- 決定者: ユーザーの指示(「B2 の見出しを他の Field 部品に合わせて」)
- 影響: [components/card-and-list.md](../components/card-and-list.md)「Field のエラー」の前

## 決めたこと

- フォームの中で、選択肢のまとまり(Toggle Group・Radio Group・Select の組など)に付ける名前は、キットの `Field / Legend` の `Variant=Label`(`text-sm/leading-normal/normal`)にする。`Field` のラベルと同じ大きさ。名前と中身の間は 12px(`Field` の中の間隔と同じ)。
- B2 カルテ登録(追加)の「通える曜日」「時間帯」「運動レベル」を `Variant=Legend`(text-base)から `Variant=Label` に変えた。B3 の「性別」と同じ。

## 理由

- 同じ役割の部品は全画面で同じスタイルにするため。B3 の Field のラベル・「性別」は text-sm で、B2 だけ text-base だった。

## 残り

- [x] 残っていた `Variant=Legend` も `Variant=Label` にした(2026-11-27、ユーザーの指示「4 画面もそろえる」)。
  - A3「メール配信設定」: 名前と中身の間 4 → 12(`spacing/3`)。
  - N3「退会理由を教えてください」「その他コメント(任意)」: 間はもともと 12。
  - G1・G3「評価」: 評価の 5 行を `List` にまとめ、名前と `List` の間を 12(`spacing/3`)にした。行の間は元のまま(G1 は 20 = `spacing/5`、G3 は 16 = `spacing/4`)。
- [x] G1 と G3 の評価の行の間が 20 と 16 で違っていた(投稿と編集で同じ並び)。16(`spacing/4`)にそろえた(2026-11-27、ユーザーの判断)。
- [x] G1・G3 の「評価」と、行の中の「総合評価」などが同じ text-sm になり、上下の関係が見えにくかった。2026-11-27 に G1・G3「評価」と A3「メール配信設定」を `GYYM/SectionHeader` に変えた([判断](2026-11-27-heading-styles.md))。
- [x] 見出しのスタイルの定義 → [2026-11-27](2026-11-27-heading-styles.md)
