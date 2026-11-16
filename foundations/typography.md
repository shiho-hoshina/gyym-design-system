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

## 4. 未決事項

- [ ] 日本語に合わせた字間・行の高さ(見出しのマイナス字間は日本語には合わない可能性が高い)
- [ ] 本文・ラベル・キャプションなど、見出し以外のスタイル名と使い分け
- [ ] 使うウェイトの絞り込み(キットには9種類以上ある)
- [ ] Flutter 側のテキストスタイルとの対応(OSのフォント拡大設定への対応を含む)
