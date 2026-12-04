# Foundations(基本方針)

| ファイル | 内容 | 状態 |
|---|---|---|
| [color.md](color.md) | パレット、用途(Light/Dark)、コントラスト | 初稿(暫定) |
| [typography.md](typography.md) | フォント、見出し、文字サイズ | 初稿(暫定)。日本語フォント未定 |
| [layout.md](layout.md) | スペーシング、ブレークポイント、ページ余白 | 初稿(暫定) |
| [shape-and-elevation.md](shape-and-elevation.md) | 角丸、影 | 角丸は確定(役割ごとの使い分け 2026-11-20)、影は暫定 |
| [accessibility.md](accessibility.md) | コントラスト、タップ領域、ラベル | 初稿。確定分はモックで運用済み |
| [writing.md](writing.md) | ラベルの長さ、文字の種類、フィードバックの文 | 初稿 |
| [icon.md](icon.md) | アイコンの色(基本は muted-foreground、一部の部品だけ primary/400) | 初稿(暫定)。色のみ |

- 値の原本は [`../tokens/tokens.json`](../tokens/tokens.json)。ここは「なぜその値か」「どう使うか」を書く場所。
- 値は Figma(for GYYM_shadcn/ui kit)から2026-10-06に読み取った。Figma を更新したら tokens.json → この文書の順に反映する。
- 未作成: アイコンの形・サイズ、モーションの方針。
