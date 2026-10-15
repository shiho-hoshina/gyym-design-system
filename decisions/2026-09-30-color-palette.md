# 色の基準を shadcn デザインシステムのパレットに統一(2026-09-30)

- 決定者: デザイナー
- 移行元: モックアップの rules.md A7(2026-09-30 のデザイナー判断)。ios-review-updates.md 1304〜1336 行目の記録は 2026-09-29 付け
- 影響: [foundations/color.md](../foundations/color.md)

## 決めたこと

- 色の値の正は「for GYYM_shadcn/ui kit」のパレット。Primary は `#00CCA3`(400)。
- グレーは緑みのあるグレー。画面の背景は grey/50、本文の文字は grey/900。
- success / warning / info を文字に使うときは 700(success は `#4D7C0F`)。500 は塗り・アイコン用。
- 実アプリ(gyym-app)の色とは値が異なることを許容する。実アプリを合わせるかは別途相談。

## 理由

- 色の基準を 1 本にし、Figma ライブラリと揃えるため。
- success/500 は白地でコントラスト 1.98 しかなく、文字には使えないため。

## その後の変更

- primary の上の文字色は、2026-10-15 に **白**(Figma の現在の値)に変更した。この時点の「`#022B2B` を維持」は取り消し([2026-10-15](2026-10-15-primary-foreground-and-radius.md))。

## 未解決

- パレットの primary/dark(`#00B594`)の扱い。
