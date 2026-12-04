# アクセシビリティ

- 状態: **確定分と未決分が混在**。確定分はモックアップで運用してきたルール(移行元: `gyym-mockup/design-system/rules.md` の B3・F 章)。
- 色ごとのコントラスト比の一覧は [color.md](color.md) の「3. コントラスト」。

## 1. コントラスト

- **MUST**: 文字・アイコン・UI 部品と背景のコントラスト比は **2.0:1 以上**。ブランドイメージ(primary `#00CCA3` と白の組み合わせ)を優先するため、GYYM の基準を WCAG AA(本文 4.5:1、大きい文字・UI 部品 3:1)から下げた([2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))。
  - この基準は WCAG AA を満たさない。WCAG への準拠を求められる場面(公的な要件など)が出たら見直す。
- トークンの組み合わせは原則安全だが、新しい組み合わせを作るときは比を確認する。
- 例: success/500(`#84CC16`)は白地で 1.98 と 2.0 に届かないため、文字には success-text(700)を使う(color.md の原則 2)。
- primary(`#00CCA3`)の上の白文字(2.07)は基準内。以前は例外として扱っていた([2026-10-15 の決定](../decisions/2026-10-15-primary-foreground-and-radius.md))が、2026-11-04 から例外ではなくなった。

## 2. タップ領域

- **MUST**: タップできる要素は最小 **44×44pt**(Apple HIG)。見た目が小さいアイコンでも、タップ領域は 44×44 を確保する。
- **MUST**: Android も iOS とそろえて最小 **44×44dp** にする(2026-11-16、ユーザーの判断。[判断](../decisions/2026-11-16-tap-area-android.md))。Android の標準の目安(48×48dp)には合わせない。
- **MUST**: 入力欄(Input・InputGroup・InputOTP・Select・Combobox・Date Picker・Time Picker)と、選択肢のメニューの行(Select・Combobox)は、ライブラリの部品で高さ 44px にしてある。画面側で低く上書きしない(2026-11-19。[判断](../decisions/2026-11-19-input-height-44.md))。Select の Size=sm は 36px(画面で使うときはタップ領域を 44 以上にする)。

## 3. ラベル

- **MUST**: アイコンだけのボタンには、読み上げ用のラベルを付ける(Web は `aria-label`、iOS は accessibilityLabel、Android は contentDescription)。
- **SHOULD**: 入力欄には見える項目名(ラベル)を付ける。プレースホルダーだけで項目名を代用しない。

## 4. 色だけに頼らない

- 状態(エラー、選択中、成功など)は色だけで伝えず、アイコン・文言・形も併用する。

## 5. 未決事項

- [x] primary の上の白文字(2.07)を許す場面の範囲 → 基準を 2.0:1 にしたので、場面を限らず使える([2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))
- [x] Android のタップ領域を 48dp にするか、44pt 相当で揃えるか → 44dp でそろえる([2026-11-16 の決定](../decisions/2026-11-16-tap-area-android.md))
- [ ] 文字サイズの拡大設定(iOS の Dynamic Type、Android のフォントサイズ)への追従範囲
- [ ] 動きを減らす設定(Reduce Motion)への対応方針
