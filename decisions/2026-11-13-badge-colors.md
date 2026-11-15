# バッジの色をアクティビティの分類で使い分ける(2026-11-13)

- 決定者: shiho-hoshina(色は Figma「Native APP ‐ Renewal」D. 検索・詳細 の検討案 753:31969)。変数とバリアントの名前・組み方は Claude
- 影響: [components/badge-and-chip.md](../components/badge-and-chip.md)、[patterns/search-filter.md](../patterns/search-filter.md) 3-4、[figma/library.md](../figma/library.md)
- 覆す判断: 2026-11-09 の「検索結果一覧のバッジは、フィットネスを Default(緑の塗り・白文字)、ウェルネスを Secondary(黄色の塗り)」([2026-11-06 の判断](2026-11-06-search-results-renewal.md) に追記されたもの)

## 決めたこと

1. アクティビティのバッジは、分類で色を変える。
   - フィットネス: 背景 Primary/50・文字 Primary/500(Badge `Variant=Fitness`)
   - ウェルネス: 背景 Secondary/100・文字 Secondary/700(Badge `Variant=Wellness`)
2. アクティビティ以外のバッジ(レベル・時間・女性専用など)は `Outline`。`Outline` の文字を grey/600、アイコンを `base/muted-foreground` に変えた。
3. 全画面に当てる(施設詳細 D5・プログラム詳細 D6・検索結果一覧 D1 から)。

4. **並び順**(2026-11-15、ユーザーの追加の判断): 左からフィットネス → ウェルネス → 専用プログラム → 運動レベル。決まりのなかった「その他」(分類が決まっていないアクティビティ)はウェルネスの後、時間は運動レベルの後に置いた(Claude の提案を、同日ユーザーが確認)。D5・D6 の 10 画面のタグを並べ替えた。

## 理由

- それまでのフィットネスのバッジ(緑の塗り・白文字)は、主ボタン(「予約」など)と同じ色で、ボタンに見えたり目立ちすぎたりした。白文字のコントラストも 2.07:1 で低かった。
- 施設詳細ではタグがすべて黄色(Secondary)になっていて、検索結果一覧のルールとそろっていなかった。

## ライブラリで直したところ(2026-11-15 に公開済み)

- 変数(`3. Mode`。名前は `custom/<ライト> dark:<ダーク>` の決まりに合わせた):
  - 既存を使う: `custom/primary-50 dark:input\50`(背景)、`custom/primary-500 dark:foreground`(文字・アイコン)
  - 新しく作った: `custom/secondary-100 dark:input\50`(背景)、`custom/secondary-700 dark:foreground`(文字・アイコン)、`custom/grey-600 dark:grey-300`(Outline の文字)
  - ダークの値は、緑の既存の変数と同じ組み方にそろえた(背景は白 7.5%、文字は `base/foreground`)。Claude の判断。
- `Badge`: `Variant=Fitness`・`Variant=Wellness` を、`Secondary` と同じ形(State=Default / Hover / Focus)で足した。Hover は Default と同じ色。
- `Badge` の `Outline`(Default・Focus): 文字を `custom/grey-600 dark:grey-300`、アイコンを `base/muted-foreground` に変えた。**Outline を使っているほかのバッジ(「満員」など)の文字も grey/600 になる。**
- `GYYM/PlanItem`: 中のバッジを `Default` → `Fitness`、`Secondary` → `Wellness` に切り替えた。

## 残っていること

- [x] 画面に当てた(2026-11-15)。
  - D5・D6(元の D5 / D6 と、_v2 の各画面): タグとプログラム行のバッジ 55 個。ヨガ・ピラティス・ダンス・バレエ・ダンスは Fitness、ストレッチは Wellness、その他・レベル・時間は Outline。
  - 検索結果一覧(`GYYM_Result_App_Luma（実装用）`): プランのバッジ 6 個。マシンジム・ヨガ・ピラティスは Fitness、サウナは Wellness。
  - 画面ファイルのバッジが古い版を指したままで、公開・更新の後も Fitness / Wellness が選べなかった(検索結果一覧)。公開済みの Badge を読み込んで差し替えた。
  - **バッジの Variant を Fitness / Wellness に切り替えると、文字の上書きが外れて「Badge」に戻った**(Secondary と Fitness で文字のレイヤーが別物として扱われるため。予測)。全部入れ直した。今後、画面でバッジの Variant を変えるときは、文字が残っているか確かめる。
- [ ] 検討案の画面(753:31969、「D5-3 施設詳細_v2（スケジュール）」がもう 1 枚ある)のバッジは、部品から切り離された枠なので変えていない。
- [ ] 検討案では、ストレッチが緑・ヨガが黄色になっていたが、マスタではヨガがフィットネス(緑)、ストレッチがウェルネス(黄色)。画面にはマスタの通りに当てる。
- [ ] 検討案のバッジにはアイコンが付いている(アクティビティのアイコン、女性専用のチェック)。D5・D6 のタグにもアイコンを付けるか。検索結果一覧はアイコン付き。
- [ ] ダークモードで `Fitness` と `Wellness` が同じ見た目になり、分類の色が分からなくなる。
- [ ] 「その他」は分類が決まるまで `Outline` にしている。
