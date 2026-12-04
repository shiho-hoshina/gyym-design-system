# HTML モックへ Figma のリニューアルを全ページ反映したときの判断と確認事項(2026-12-01)

- 決定者: ユーザー(「全画面まとめて反映」「A から順に N まで」「figma が正」)。細かいつながりは Claude の案で、ユーザーの確認待ち
- 対象: gyym-mockup の A〜N の画面(Figma「Native APP ‐ Renewal」の old・検討・参考を除く全アートボード)。変更の記録は gyym-mockup の `docs/CHANGELOG.md` 2026-12-01(追記 1〜11)
- 関連: [2026-12-01-points-plans-from-production.md](2026-12-01-points-plans-from-production.md)(I のページ)

## Figma に合わせて直した文書(Figma が正)

- [patterns/auth.md](../patterns/auth.md): `Empty / Media` は 56px(アイコン 32px)。
- [components/selection.md](../components/selection.md): 検索欄のある Drawer(B3)は検索中も高さを変えない。
- [2026-11-13-facility-detail-tabs.md](2026-11-13-facility-detail-tabs.md): D5 の満員の枠は Badge なし(Figma の D5-3)。

## モックで決めたこと(確認待ち)

1. **確認・完了のアラートは、リニューアルの画面ではキットの Alert Dialog の見た目にした**([feedback.md](../patterns/feedback.md) の「Figma の部品はキットの Alert Dialog」に合わせた)。モックの共通の関数(`iosAlert`)の見た目を切り替えたので、旧画面は iOS 風のまま。
2. タブバーは Figma の浮いた角丸の形(2026-11-20)。E3・E7・F1・F2・H1 で使う。C2(TOP)のタブバーは C の見直しのときにそろえる。
3. 画面内タブのうち、別の画面に分かれているもの(I1 残高 ↔ I2 履歴、F1 施設 ↔ F2 タイムテーブル、L1 ↔ L3)は、タブをリンクにした。
4. J3(削除の確認)・J4(名前の変更)は J1 の上に Alert Dialog / Drawer を開いた状態の画面にした。
5. M6 は Figma の「法人会員 登録完了」に作り直し、M5 の「申請する」からつないだ(モックの M6 は「法人会員検証」で未接続だった)。
6. N4-2(退会完了)は、Figma では古い形のログイン画面の上に Alert Dialog を出しているが、モックは A1_v2 の上に出した。→ ユーザーが承認し、同日 Figma の N4-2 も A1_v2 の本文に差し替えた。
7. A6-1(確認中)のあとは A6-3(完了)を経て B3 へ進むようにした。

## 確認が要ること

- [x] Figma の H1(マイページ)に「投稿したレビュー(G4)」「お知らせ(K1)」の行がない。→ 同日、ユーザーの指示で行を戻した(ポイント情報の下・友達を紹介の上。アイコン `message-edit-01` / `notification-01`)。モックと Figma の H1 の両方。
- [ ] Figma にない画面(A7・D2・D3・D7・E8・H6・H7・I10・I12・I16・C2 の空の状態)をどうするか(残す / 消す / Figma に足す)。ユーザーがあとで確認する(2026-12-01)。
- [x] C1・C2・D1・D4 は 2026-11-13 にリニューアルしたが、その後の Figma の変更(Button のサイズ・角丸 18・バッジの色・タブバー・TOP の Empty)を見直していない。→ 同日、C1・C2 のタブバーを浮いた形に、D1 のバッジを Fitness / Wellness にした。ほかは一致を確かめた(D4 の「利用方法」「こだわり」は 2026-11-04 の判断のとおりモックでは出さない)。
- [ ] I1'・I14 のライトプランの値(STG の値)と I11・I13(本番の値)の食い違い([2026-12-01-points-plans-from-production.md](2026-12-01-points-plans-from-production.md))。
