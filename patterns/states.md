# ローディング・空状態・エラー

- 状態: **未確立**。モックアップでもパターンが決まっていない(移行元: `gyym-mockup/design-system/patterns.md` の「ローディング / 空状態」「エラー表示」)。
- 考え方の参考: [`../platform/native-app/ios/gyym_ios_hig_design_guidelines.md`](../platform/native-app/ios/gyym_ios_hig_design_guidelines.md) の「14. ローディング・空状態・エラー」。

## 未決事項

- [ ] ローディングの見せ方(スケルトン / インジケーター)
- [ ] 空状態の文言と、次の行動への導線(最初の例: お気に入り F1・F2 の 0 件。G4-1 と同じく画面の上に寄せ、キットの `Empty` に アイコン・タイトル・説明・Button「施設を探す」。[判断](../decisions/2026-11-30-favorites-empty.md))
- [ ] エラーの表示位置。トーストは使わないため([feedback.md](feedback.md))、入力エラーはインライン表示を基本にする方向で検討
