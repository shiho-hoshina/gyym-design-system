# タップ領域は Android も 44dp で iOS とそろえる(2026-11-16)

- 決定者: shiho-hoshina
- 影響: [foundations/accessibility.md](../foundations/accessibility.md) 2 章
- 対象: ネイティブアプリの Android 版の、タップできる要素すべて

## 決めたこと

- Android のタップ領域も、iOS(44×44pt)とそろえて最小 **44×44dp** にする。Android の標準の目安(Material Design の 48×48dp)には合わせない。
- 見た目の大きさは変えない。見た目が 44 より小さい要素(ヘッダーの戻るボタン 40px、写真の上のボタン 32px など)は、実装でタップを受ける範囲だけを 44 以上に広げる。

## 理由

- iOS と Android で同じ値にそろえ、デザインと実装の扱いを一つにするため。

## 残っていること

- [ ] 48dp より小さいため、Android の検査ツール(Accessibility Scanner など)で指摘される場合がある(予測)。
