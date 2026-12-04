# GYYM/TabBar の枠線を grey/100 にする(2026-11-27)

- 決定者: ユーザーの指示(「GYYM/TabBar の Border 色を grey/100 に変更したい(他の Border は今のままで良い)」)
- 影響: [foundations/color.md](../foundations/color.md) 2 章の表、[figma/library.md](../figma/library.md) の `GYYM/TabBar`

## 決めたこと

- Luma ライブラリの `3. Mode` に変数 `custom/grey-100 dark:border` を足した(Light = `grey/100`、Dark = `base/border`。スコープは枠線の色だけ、コード用の名前 `grey-100 dark:border`)。名前は color.md 原則 9 のとおり。
- `GYYM/TabBar` の `Bar` の枠線(上 1px)を `base/border` からこの変数につなぎ替えた。
- ほかの部品の枠線は `base/border`(grey/200)のまま。

## 理由

- 影(`shadow/lg`)の付いた浮いたバーなので、grey/200 の枠線は強く見える。TabBar だけ薄くする。
- `base/muted` も Light は grey/100 だが、塗りの用途の変数なので枠線には使わず、専用の変数にした(ダークで値を分けられるようにするため)。
- Dark は、ほかの枠線と同じ `base/border` にした(ダークの見え方はまだ見ていないため。Claude が決めた)。

## 残り

- [ ] ライブラリの公開(ユーザー)と、画面ファイルでの更新。
