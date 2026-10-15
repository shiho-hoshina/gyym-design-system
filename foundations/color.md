# カラー(初稿・暫定)

- 原本: [`tokens/tokens.json`](../tokens/tokens.json)(`color` = 値、`semantic` = 用途の割り当て)
- 正: Figma「for GYYM_shadcn/ui kit」の変数コレクション `0. GYYM`(パレット)と `3. Mode`(用途)
- 状態: **暫定**。パレットはほぼ確定。用途の割り当て(semantic)はコンポーネントでの使い方が決まるまで変わる可能性がある。

## 1. パレット(Primitive)

| 系統 | 段階 | 基準色 | 役割 |
|---|---|---|---|
| primary | 50–900 | **400 = `#00CCA3`**(GYYM グリーン) | ブランド・主要アクション |
| secondary | 50–900 | 400 = `#FEDD00` | アクセント(黄) |
| success | 50–900 | 500 = `#84CC16` | 成功 |
| warning | 50–900 | 500 = `#F97316` | 警告 |
| error | 50–900 | 500 = `#F43F5E` | エラー・破壊的操作 |
| info | 50–900 | 500 = `#0EA5E9` | 情報 |
| grey | 0, 50–900 | 0 = `#FFFFFF` … 900 = `#0F1413` | 中立色(緑みのグレー) |
| brand/primary-dark | - | `#022B2B` | primary 上の文字色、ヘッダー、リンク |
| overlay/badge-dark | - | `#0F1413BD` | 写真の上に載せる濃い半透明バッジ(grey/900 の74%) |

- 数値が大きいほど濃い。50 が最も薄い。
- 段階の名前は Figma の変数名に合わせ、tokens では小文字(`primary.400`)。
- Figma 側の変数名は `Primary/400`、`info/500` など大文字小文字が混在している(info だけ小文字)。要整理。

## 2. 用途(Semantic)

shadcn の `base/*` と同名。Light / Dark の2モード。値の詳細は `tokens.json` の `semantic`。

| 用途 | Light | Dark |
|---|---|---|
| background / foreground | grey/50 / grey/900 | grey/900 / grey/50 |
| card | grey/0 | grey/800 |
| popover | grey/0 | grey/700 |
| primary / primary-foreground | primary/400 / **grey/0(白)** | grey/200 / grey/800 |
| secondary / secondary-foreground | secondary/400 / secondary/800 | grey/700 / grey/50 |
| muted / muted-foreground | grey/100 / grey/500 | grey/700 / grey/400 |
| accent / accent-foreground | primary/50 / primary/800 | grey/600 / grey/50 |
| destructive / destructive-foreground | error/500 / error/50 | error/400 / error/50 |
| border / input | grey/200 / grey/200 | 白 10% / 白 15% |
| ring | primary/400 | grey/500 |
| chart-1〜5 | primary の 800・600・400・300・200 | primary の 200・300・400・500・600 |
| success-text / warning-text / info-text | 各 **700** | 各 400 |
| link(Link ボタンの文字) | **primary/500**(primary より1段階濃い) | grey/300(grey/200 の1段階) |
| sidebar 系 | background に近い grey、sidebar-primary は primary/400(文字は白) | grey/800 ほか |

### チャート色の考え方
Primary の1色相で、明暗の差で系列を区別する。Dark は背景が暗いので、1番目を最も明るくして明暗を反転している。

## 3. コントラスト(WCAG AA: 通常文字 4.5以上、大きい文字・UI部品 3以上)

| 組み合わせ | 比 | 判定 |
|---|---|---|
| foreground / background(Light) | 17.92 | OK |
| muted-foreground / background(Light) | 4.70 | OK |
| muted-foreground / muted(Light) | 4.37 | 基準未達だが**このままで確定** |
| brand/primary-dark / primary/400 | 7.35 | OK(代替案) |
| primary/500 / 白(link) | 2.61 | link の文字。基準未達だが、1段階上げる指定で確定 |
| 白 / primary/400 | 2.07 | **基準未達。暫定で白文字を採用(決定済み・要再検討)** |
| primary/700 / 白 | 4.88 | OK(白地のリンク・テキストは 700 以上) |
| primary/800 / primary/50(accent) | 7.34 | OK |
| secondary/800 / secondary/400 | 5.31 | OK |
| success/500 / 白 | 1.98 | 文字には使わない → `success-text` = success/700(4.99) |
| warning/500 / 白 | 2.80 | 文字には使わない → `warning-text` = warning/700(5.18) |
| info/500 / 白 | 2.77 | 文字には使わない → `info-text` = info/700(5.93) |
| error/500 / 白(destructive-foreground は error/50) | 3.67 | **要注意: 小さい文字には不足** |
| foreground / background(Dark) | 17.92 | OK |
| muted-foreground / background(Dark) | 7.11 | OK |
| muted-foreground / muted(Dark) | 4.68 | OK |
| primary-foreground / primary(Dark) | 12.39 | OK |
| destructive / background(Dark) | 6.91 | OK |

## 4. 使い方の原則(暫定)

1. 色はトークン経由で使う。値の直書きはしない。
2. success/warning/info を文字に使うときは `success-text` / `warning-text` / `info-text`(700)を使う。500 は塗り・アイコン用。
3. primary(`#00CCA3`)の上の文字・アイコンは白(`primary-foreground`)。コントラスト 2.07 は基準未達だが、暫定でこの仕様にしている。`brand/primary-dark` はヘッダー・リンク用。
4. 意味を色だけで伝えない(エラーはアイコン・文言も併用)。
5. 削除・キャンセルなど取り消せない操作(destructive)は **error 系だけ**で表す。独自の赤を作らない。
6. 補足の文字は muted-foreground に揃える。灰色の文字を場面ごとに作らない。
7. ステータスバー・アプリ上部のブランドバーの色は `brand/primary-dark`(`#022B2B`)。

(5〜7 の移行元: `gyym-mockup/design-system/rules.md` の A3・A4・A5)

## 5. 未決事項

- [ ] Dark の色: GYYM 用の Dark パレットは未定義。現状は grey を一段暗い側にずらして割り当てている(background=grey/900、card=grey/800 など)。見た目の確認が必要。
- [ ] コンポーネントごとの色の使い方(Button、Badge、Alert の各バリアント)
- [ ] primary 上の白文字(2.07)の再検討。基準を満たすには `brand/primary-dark` に戻すか、primary を濃くする
  - **文書間の食い違いあり(2026-10-15 の移行で発見)**: このファイルは primary-foreground = 白としているが、
    `gyym-mockup/design-system/figma-library.md` は Figma の `2. Theme` で primary-foreground = `brand/primary-dark`(`#022B2B`)と記録し、
    モックアップの rules.md A7 も「primary の上は `#022B2B` を維持(Primary/800 では 3.85 で不足)」としている。
    Figma の現在の値を確認して、どちらかに揃える。
- [ ] destructive-foreground(error/50 on error/500 が 3.67)の扱い。方針未決のまま現状維持
- [ ] Figma 変数名の大文字小文字の統一、`0. GYYM` の変数説明に残る旧名「MUI for Figma」の修正
- [ ] ネイティブアプリ(Flutter)側の色との対応(現行アプリの AppColors とは値が異なる)
