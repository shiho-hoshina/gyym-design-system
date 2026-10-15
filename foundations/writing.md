# 文言(ライティング)

- 状態: **初稿**。モックアップで運用してきたルール(移行元: `gyym-mockup/design-system/rules.md` の E 章)。
- iOS 向けの詳しい指針は [`../platform/native-app/ios/gyym_ios_hig_design_guidelines.md`](../platform/native-app/ios/gyym_ios_hig_design_guidelines.md) の「4.3 文言は短く、行動に直結させる」。

## 1. ラベルの長さ

- **SHOULD**: タブ・ボタンのラベルは原則 **2〜6 文字**。主要な CTA は **6〜10 文字**まで。

## 2. 文字の種類

- **SHOULD**: メインコピーは漢字とひらがなのバランスを意識する。全カタカナ・全アルファベットの表現は控える。

## 3. 操作後のフィードバック

- **MUST**: 操作結果を伝える文は **1 文で短く**。「○○しました」は可。「○○を完了しました!」のような長い文・感嘆符は避ける。
- 伝え方(トーストを使わない、完了アラートを使う場面など)は [`../patterns/feedback.md`](../patterns/feedback.md)。
