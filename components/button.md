# Button

## 種類

| 種類 | 見た目 | 用途 |
|---|---|---|
| Primary | 塗り(primary) | 主要な CTA。**1 画面に 1 つまで**を原則にする |
| Secondary | 薄い塗り(primary/50) | 副次的なアクション |
| Tertiary | 枠線のみ | 控えめなアクション(例: カード内の「レビューを投稿」「領収書を発行」) |
| Ghost | 囲みなし、文字のみ | 文字主体の軽いアクション |
| Destructive | error 系 | 削除・キャンセルなど取り消せない操作 |

- サイズ: small / medium(標準)/ large。横幅いっぱいにする指定がある。
- ラベルの長さは [`../foundations/writing.md`](../foundations/writing.md)、タップ領域は [`../foundations/accessibility.md`](../foundations/accessibility.md)。
- サイズごとの高さ(2026-11-19 から。[判断](../decisions/2026-11-19-input-height-44.md)): xs / icon-xs **32**、sm / icon-sm **36**、default / icon **44**、lg / icon-lg **48**。キットの値(24 / 32 / 36 / 40)から、default がタップ領域の 44 に届くように上げた。
- 44 未満のサイズ(xs・sm)を使うときは、実装でタップを受ける範囲を 44 以上にする。
- 左右の余白の数値は Figma を正とする(未転記)。
