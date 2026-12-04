# Empty は本当の空の状態だけに使い、結果・案内の見出しは大見出し + 説明文にする(2026-11-25)

- 決定者: ユーザー
- 2026-11-24 の判断([予約の結果の見出し](2026-11-24-result-heading-text.md))を、予約(E)だけでなく全画面に広げる。

## 決めたこと

- キットの `Empty` は、**本当に中身がない状態**(一覧が 0 件、検索の結果が 0 件、まだ投稿していない など)だけに使う。
- それ以外(完了・結果・確認・案内の画面の見出し)は `Empty` を使わない。本文(`Main`)の先頭に `Stack`(間 8px `spacing/2`)を置き、大見出しと説明文を左揃えで並べる。アイコンは出さない。
  - 大見出し: `text-xl/leading-normal/bold`・`base/foreground`
  - 説明文: `text-sm/leading-normal/normal`・`base/muted-foreground`
- 2026-11-25 に直した画面:
  - M6 法人会員 登録完了: `Empty`(チェックのアイコン・「法人会員になりました」)を大見出し + 説明文にした。
  - J2 パスキー登録: `Empty`(鍵のアイコン・「この端末にパスキーを登録」)を消した(見出しがなくても分かるため。ユーザーの指示)。
  - M3 紹介コード共有: 上の帯(画像の予定の場所)を非表示にし、帯の文言「お友達を招待すると、お友達にもあなたにも 1,000 pt」を大見出しにして説明文と `Stack` にまとめた。画像を入れるか決まるまでの仮の形(ユーザーの判断: 時間がないので、いったん画像はやめて見出しにする)。帯は消さずに非表示で残している。
- 同日、各ページのレイヤーを整理するときに次も直した: A2・A6-1・A6-2・A6-3・B4(認証の結果・案内。のちに中央揃え + アイコン。[判断](2026-11-25-result-actions-near-text.md))、I6 購入完了・I15 停止の確認(下に内訳の行が左揃えで続くので左揃え。I6 はヘッダーのない画面なので本文の上の余白を 48px)。N4-1 は `Empty` を使っていなかった。

## 理由

- ユーザーの指示(2026-11-25)。`Empty` は「何もない」ことを伝える部品なので、完了や案内に使うと意味がずれる。予約(E)の結果の画面で先に決めた形(大見出し + 説明文)に全画面をそろえる。

## 影響する文書

- [components/card-and-list.md](../components/card-and-list.md)(Alert の外し方の Empty の説明)
- [patterns/points-and-receipts.md](../patterns/points-and-receipts.md)(I6・I15 の結果の見出し)
- [patterns/reservation.md](../patterns/reservation.md)(結果の見出し)
- [foundations/icon.md](../foundations/icon.md)(Empty のアイコン)
- [components/README.md](../components/README.md)
