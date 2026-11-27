# カラー(初稿・暫定)

- 原本: [`tokens/tokens.json`](../tokens/tokens.json)(`color` = 値、`semantic` = 用途の割り当て)
- 正: Figma「for GYYM_shadcn/ui kit」の変数コレクション `0. GYYM`(パレット)と `3. Mode`(用途)。下の表は Luma 版(2026-10-18 時点)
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
| brand/primary-dark | - | `#022B2B` | Vega 版でのヘッダー・リンク。Luma 版のヘッダー(primary/400)・リンク(primary/500)には使わない |
| overlay/badge-dark | - | `#0F1413BD` | 写真の上に載せる濃い半透明バッジ(grey/900 の74%) |
| overlay/status-bar | - | `#0F141366` | 詳細画面の写真の上のステータスバーの帯(grey/900 の40%)。2026-11-16 |
| brand/logo-on-dark | - | `#00F8C6` | 黒背景のときのロゴ専用(ガイドライン定義色)。ロゴ以外に使わない |

- 数値が大きいほど濃い。50 が最も薄い。
- 段階の名前は Figma の変数名に合わせ、tokens では小文字(`primary.400`)。
- Figma 側の変数名は `Primary/400`、`info/500` など大文字小文字が混在している(info だけ小文字)。要整理。

## 2. 用途(Semantic)

shadcn の `base/*` と同名。Light / Dark の2モード。値の詳細は `tokens.json` の `semantic`。

| 用途 | Light | Dark |
|---|---|---|
| background / foreground | **grey/0(白)** / grey/900 | grey/900 / grey/50 |
| card | grey/0 | grey/800 |
| popover | grey/0 | grey/700 |
| primary / primary-foreground | primary/400 / **grey/0(白)** | **primary/400** / grey/800 |
| secondary / secondary-foreground | secondary/400 / secondary/800 | grey/700 / grey/50 |
| muted / muted-foreground | grey/100 / grey/500 | grey/700 / grey/400 |
| accent / accent-foreground | primary/50 / **primary/500**(2026-11-20 に Figma の値に合わせて訂正。以前の表は primary/800) | grey/600 / grey/50 |
| destructive / destructive-foreground | error/500 / error/50 | error/400 / error/50 |
| border / input | grey/200 / grey/200 | 白 10% / 白 15% |
| ring | primary/400 | grey/500 |
| chart-1〜5 | primary の 800・600・400・300・200 | primary の 200・300・400・500・600 |
| success-text / warning-text / info-text | 各 **700** | 各 400 |
| link(Link ボタンの文字) | **primary/500**(primary より1段階濃い) | **primary/500** |
| ヘッダー・ステータスバーの背景(`custom/*`) | ブランド: primary/400 / 白系: card | **black** |
| ロゴ(`custom/*`) | primary/400 / ブランド背景では白 | **`brand/logo-on-dark`(#00F8C6)** |
| Alert の背景 / 枠線 / タイトル・アイコン / 説明(`custom/*`。2026-11-16) | 案内(`Default`): info の 50 / 200 / **800** / 700。注意(`Warning`): warning の 50 / 200 / **800** / 700。エラー(`Destructive`): error/50 / error/200 / `base/destructive` / `base/destructive` | 背景はどれも **card**(grey/800)。枠線は各色の **900**(エラーは error/800)、タイトル・アイコンは各色の **300**(エラーは `base/destructive`)、説明は各色の 200 |
| TabBar の枠線(`custom/grey-100 dark:border`。2026-11-27) | **grey/100**(ほかの枠線 `border` の grey/200 より薄く) | `base/border`(白 10%) |
| 選んでいる部品の枠線(`custom/primary-300 dark:primary-400`。2026-11-27。RadioButton Box の On・`GYYM/PlanChoice` の On・Toggle Outline の Pressed・Tooltip) | **primary/300**(primary より 1 段薄く) | primary/400 |
| sidebar 系 | background に近い grey、sidebar-primary は primary/400(文字は白) | grey/800 ほか |

### Alert の色(2026-11-16)

- 変数: `custom/info-50 dark:card`(背景)、`custom/info-200 dark:info-900`(枠線)、`custom/info-600 dark:info-300`(タイトル・説明・アイコン)。注意は `custom/amber\50 dark:card`・`custom/amber\200 dark:amber\900`・`custom/amber\600 dark:amber\300`(タイトル・説明・アイコン)(`amber` の名前だが中身は warning のパレット)。文字とアイコンは 2026-11-17 に 700 から 600 に変えた(ユーザーの判断。Badge の `Info`・`Warning` も同じ変数)。エラーは `custom/error-50 dark:card`・`custom/error-200 dark:error-800`。
- ダークモードの背景は、色の面にせず `card` にして、枠線と文字だけに色を付ける。info/900・warning/900 の面は重く見えたため(ユーザーの依頼で Claude が決めた)。
- タイトル・アイコンを説明より 1 段濃い色(Light は 800、Dark は 300)にし、色味(青・オレンジ)が一目で分かるようにする(2026-11-16 の見直し。ユーザーの依頼で Claude が決めた)。
  - はじめは Light のタイトルを 900(info/900 は紺に近く、青の「案内」らしさが弱い)、Dark のタイトルを 50(ほぼ白で色がない)にしていた。
  - Dark の注意は、枠線を warning/800 にしていたが、赤みが強くエラーと紛れたため、warning/900 の控えめな枠線にし、色はタイトル(warning/300)で見せる。
  - コントラスト(背景との比): Light のタイトル info/800 = 7.09・warning/800 = 6.88、説明 info/700 = 5.57・warning/700 = 4.88。Dark のタイトル info/300 = 9.25・warning/300 = 9.15、説明 200 = 11.6・11.4。
  - `custom/amber\200 dark:amber\900` の Dark は、名前と違って warning/800 を指していたので、名前どおり warning/900 に直した。
- キットの `Destructive` は、ダークモードで明るいピンクの背景(`destructive-foreground` = error/50)になっていたので、エラー用の背景と枠線の変数に付け替えた。

### チャート色の考え方
Primary の1色相で、明暗の差で系列を区別する。Dark は背景が暗いので、1番目を最も明るくして明暗を反転している。

## 3. コントラスト(GYYM の基準: **2.0:1 以上**。2026-11-04 に WCAG AA の 4.5 / 3 から変更。[2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))

判定は 2.0:1 を基準にしている。WCAG AA(通常文字 4.5、大きい文字・UI 部品 3)を満たすかは「AA」の列。

| 組み合わせ | 比 | 判定 |
|---|---|---|
| foreground / background(Light) | 17.92 | OK |
| muted-foreground / background(Light) | 4.70 | OK |
| muted-foreground / muted(Light) | 4.37 | OK(AA の本文 4.5 には届かない) |
| brand/primary-dark / primary/400 | 7.35 | OK(代替案) |
| primary/500 / 白(link) | 2.61 | OK(AA には届かない)。link の文字 |
| 白 / primary/400 | 2.07 | OK(AA には届かない)。2026-10-15 に例外として白で確定 → 2026-11-04 の基準変更で例外ではなくなった |
| primary/700 / 白 | 4.88 | OK(白地のリンク・テキストは 700 以上) |
| primary/500 / primary/50(accent-foreground / accent) | 2.41 | OK(AA には届かない)。タブバーの選択中など |
| secondary/800 / secondary/400 | 5.31 | OK |
| success/500 / 白 | 1.98 | **基準未達**。文字には使わない → `success-text` = success/700(4.99) |
| warning/500 / 白 | 2.80 | OK(AA には届かない)。文字は従来どおり `warning-text` = warning/700(5.18) |
| info/500 / 白 | 2.77 | OK(AA には届かない)。文字は従来どおり `info-text` = info/700(5.93) |
| error/500 / 白(destructive-foreground は error/50) | 3.67 | OK(AA の本文 4.5 には届かない) |
| foreground / background(Dark) | 17.92 | OK |
| muted-foreground / background(Dark) | 7.11 | OK |
| muted-foreground / muted(Dark) | 4.68 | OK |
| primary-foreground / primary(Dark) | 12.39 | OK |
| destructive / background(Dark) | 6.91 | OK |

## 4. 使い方の原則(暫定)

1. **MUST: 色は Luma ライブラリで定義された変数だけを使う。** 値の直書き(変数につながっていない色)はしない(2026-11-11 [判断](../decisions/2026-11-11-design-system-colors-only.md))。
   - 対象は塗り・線・文字(一部の文字だけ色を変える場合も含む)・影の色のすべて。
   - **グラデーションは使わない。** 変数につなげられないため、単色の変数にする。
     - 例外: 写真の上の暗幕(施設詳細の写真の下端、カルーセルのバーの下)だけは黒のグラデーションを使う。上端は 2026-11-16 にグラデーションをやめ、ステータスバーの高さの帯(`GYYM/StatusBar` の `Overlay`)にした。色止まりを `overlay/badge-dark` と `tailwind colors/base/transparent` につなぎ、濃さは塗りの不透明度で調整する(2026-11-13 [判断](../decisions/2026-11-13-detail-hero-and-scroll-header.md))。
   - **影はライブラリのエフェクトスタイル(`shadow/sm`、`shadow/md` など)を使う。** スタイルに合わないときも、影の色は `shadow/*/color` などの変数につなぐ。
   - **フォーカスの輪**はエフェクトスタイル `focus/default`(色は `Primary/50`、広がり 3px)。エラーの欄は `focus/destructive`。2026-11-20 に `focus/default` の色を灰色(`custom/outline`)から `Primary/50` に変えた([判断](../decisions/2026-11-20-focus-ring-primary-50.md))。
   - 半透明の色は、変数自体にアルファを持つもの(`alpha/*`、`overlay/badge-dark` など)を使う。暗くする幕のように変数がないものは、黒(`tailwind colors/base/black`)につないで、塗りの不透明度で調整する。
   - 使いたい色がライブラリにないときは、画面で作らない。ライブラリに変数を足して公開してから使う([判断の記録](../decisions/)も残す)。
     - **MUST: ライブラリに色(変数)を足すときは、必ず担当者の承認を得る。** 承認の前に足したり、画面で仮の色を使ったりしない。
   - Vega 版など、ほかのライブラリの変数も使わない。
2. success/warning/info を文字に使うときは `success-text` / `warning-text` / `info-text`(700)を使う。500 は塗り・アイコン用。
3. primary(`#00CCA3`)の上の文字・アイコンは白(`primary-foreground`)。コントラスト 2.07 で、GYYM の基準 2.0:1 を満たす(2026-10-15 に白で確定、2026-11-04 に基準を変更。[2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))。`brand/primary-dark` は Vega 版でのヘッダー・リンク用で、Luma 版では使わない(原則 7)。
4. 意味を色だけで伝えない(エラーはアイコン・文言も併用)。
5. 削除・キャンセルなど取り消せない操作(destructive)は **error 系だけ**で表す。独自の赤を作らない。
6. 補足の文字は muted-foreground に揃える。灰色の文字を場面ごとに作らない。
7. ~~ステータスバー・アプリ上部のブランドバーの色は `brand/primary-dark`(`#022B2B`)。~~ → Luma 版では、スクロール前はブランド色(primary/400)、スクロール後は白、ダークでは黒(2026-10-18 [判断](../decisions/2026-10-18-luma-color-and-component-updates.md))。
8. アイコンの色は `base/muted-foreground` が基本。Toggle・Button・`GYYM/SearchInput` だけ `primary/400`(変数は `base/primary`。Tab bar の選択中は 2026-11-20 から背景 `base/accent` の上の `base/accent-foreground`([判断](../decisions/2026-11-20-floating-tabbar.md))。[icon.md](icon.md)、2026-10-29 [判断](../decisions/2026-10-29-icon-color.md))。キットの `Empty` のアイコンは、2026-11-17 から `Empty / Media` の背景の上の文字色 `base/accent-foreground`。
9. ライト／ダークで値が変わる変数を新しく作るときは `custom/<ライト> dark:<ダーク>` の名前にし、コード用の設定を付ける([判断](../decisions/2026-10-18-variable-naming-and-code-syntax.md))。
10. **画面の背景は白(`base/background`)にする**(2026-11-11 [判断](../decisions/2026-11-11-screen-patterns-and-background.md))。画面のフレームと、本文を包む全幅の枠の両方。灰色(`grey/50` など)の背景の上に白い区画を並べる作りにはしない。区切りが必要なときは余白・`Separator`・カードの枠線で表す。
   - 例外: ブランド色を背景にする TOP(C1 / C2)の上部(原則 7)。本文の角丸の外側に見える画面のフレームの塗りは、ヘッダーと同じ変数(`custom/primary dark:black`、スクロール後は `custom/card dark:black`)にする。`base/primary` はダークでも緑のままで、黒いヘッダーの下に緑の角が出るため(2026-11-20 [判断](../decisions/2026-11-20-top-frame-fill-dark.md))。
   - 完了画面などでも、背景のグラデーションで演出しない(E3 予約完了のグラデーションを 2026-11-11 に白にした)。

(5〜7 の移行元: `gyym-mockup/design-system/rules.md` の A3・A4・A5)

## 5. 未決事項

- [ ] Dark の色: GYYM 用の Dark パレットは未定義。現状は grey を一段暗い側にずらして割り当てている(background=grey/900、card=grey/800 など)。見た目の確認が必要。
- [ ] コンポーネントごとの色の使い方(Button、Badge、Alert の各バリアント)
- [x] primary 上の文字色 → **白で確定**([2026-10-15 の決定](../decisions/2026-10-15-primary-foreground-and-radius.md))。2026-11-04 に基準を 2.0:1 にしたので、場面を限らず使える([2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))
- [x] destructive-foreground(error/50 on error/500 が 3.67)の扱い → 基準 2.0:1 を満たすので現状のまま([2026-11-04 の決定](../decisions/2026-11-04-contrast-minimum.md))
- [ ] Figma 変数名の大文字小文字の統一、`0. GYYM` の変数説明に残る旧名「MUI for Figma」の修正
- [ ] ネイティブアプリ(Flutter)側の色との対応(現行アプリの AppColors とは値が異なる)
