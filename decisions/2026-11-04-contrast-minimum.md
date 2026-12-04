# コントラストの基準を 2.0:1 にする(2026-11-04)

- 決定者: shiho-hoshina
- 影響: [foundations/accessibility.md](../foundations/accessibility.md)、[foundations/color.md](../foundations/color.md)、[foundations/icon.md](../foundations/icon.md)
- 以前の判断: [2026-10-15 primary の上の文字色](2026-10-15-primary-foreground-and-radius.md)(白文字 2.07 を「例外」として確定)

## 決めたこと

- GYYM のデザインシステムで許すコントラスト比の最低基準を **2.0:1** にする。以前は WCAG AA(本文 4.5:1、大きい文字・UI 部品 3:1)を MUST にしていた。
- これにより、primary(`#00CCA3`)の上の白文字(2.07)は「例外」ではなく基準内になる。場面を限らず使える。
  - きっかけ: 検索ドロワーのカレンダーで、選んだ日(primary の塗り)の文字を白にした(2026-11-04、ユーザー指示)。
- 2.0:1 に届かない組み合わせは引き続き使わない。例: success/500 と白(1.98)。文字には success-text(700)を使う。
- warning / info の文字に 700(`*-text`)を使うルールは変えない。

## 理由

- ブランドイメージ(primary と白の組み合わせ)を優先するため。

## 注意

- 2.0:1 は WCAG AA を満たさない。読みにくさを感じる人がいる可能性がある(予測)。WCAG への準拠を求められる場面が出たら見直す。
