# フォーカスの輪の色を Primary/50 にする(2026-11-20)

- 決定者: ユーザー(「input の Focus のエフェクトの focus/default の色を Primary/50 に設定を変更して」)
- 対象: ライブラリ「for GYYM_shadcn/ui kit for Figma - Luma - May 2026」のエフェクトスタイル `focus/default`

## したこと

- `focus/default`(ドロップシャドウ、広がり 3px・ぼかし 0)の色を、変数 `custom/outline`(灰色・不透明度 50%)から `Primary/50`(`0. GYYM` のパレット、不透明)につなぎ替えた。
- 枠線(`base/primary` 系の緑)の外側に、薄いミント色の輪が出るようになる。

## 影響

- `focus/default` を使っている部品のフォーカスの状態は、すべて同じ色になる(Input のほか、Select・Textarea など。予測: どの部品が使っているかは公開の画面で確認)。
- エラーの欄(`focus/destructive`)は変えていない。
- Dark モードでも同じ `Primary/50` になる(パレットの変数はモードで値が変わらないため)。Dark での見え方は未確認。

## 公開

- ライブラリの公開と、画面ファイルでの更新の受け入れはユーザーが行う(Plugin API からは公開できない)。
