# ドキュメント整理: デザインと開発を分ける(2026-10-15)

- 決定者: shiho-hoshina
- 状態: 決定。移行は進行中(下の「進め方」)

## 背景

デザインに関わる文書が `gyym-mockup/design-system/` と `gyym-design-system/` の2か所にあり、
次の問題があった。

- 「正」の記述が食い違っていた(mockup 側 README は「tokens.json が常に正、Figma は一次ソースとしない」、
  こちらの README は「値の正は Figma」)。
- 色の定義が3か所にあった(mockup の `tokens.json`・`DESIGN.md`、こちらの `tokens/tokens.json`)。
- `rules.md` の1つのルールの中に、デザインの意図とモックの実装方法(クラス名・属性)が混ざっていた。
- iOS の指針が2つに分かれていた(mockup の `docs/hig-native-checklist.md` と、こちらの `platform/native-app/ios/`)。
- このリポジトリが Git 管理されていなかった。

今後ネイティブアプリと Web 版を運営していく基盤にするため、デザインの文書を1か所にまとめる。

## 決めたこと

1. **正(Source of Truth)は Figma。** 値は Figma → `tokens/tokens.json` → 各実装の順に流す。
   `gyym-mockup/design-system/README.md` の「tokens.json が常に正」は移行時に改める。
2. **`gyym-design-system` は単独のリポジトリで管理する。** ネイティブアプリ・Web・モックアップの
   どこからも参照できるようにするため。
3. **分け方の基準**: 「モックアップの HTML を捨てて作り直しても必要なルールか?」
   - 必要 → デザイン(このリポジトリ)。何を・なぜ、を実装の言葉を使わずに書く。
   - 不要 → 開発(`gyym-mockup` など)。このコードでどう書くか、だけを書き、デザイン側へリンクする。
   - 両方を含むルールは2つに分け、両方に置く。
4. **`リニューアル/GYYM施設詳細` の仕様は今回の対象外。** 後で改めて検討する。
5. **`gyym-mockup/docs/designer_task.md` は削除する。** 内容は完了済みのため。

## 進め方

| フェーズ | 内容 | 状態 |
|---|---|---|
| 1. 土台を作る | このリポジトリの Git 化、骨組み、この記録 | 済(GitHub への作成は未) |
| 2. デザインを移す | rules / patterns / components / figma-library / iOS 指針を振り分けて移す。判断の理由を `decisions/` に抜き出す | 済(2026-10-15) |
| 3. モック側をスリムにする | 開発用文書に分け直し、CLAUDE.md・Issue テンプレート・CI・scripts のパスを同じ変更で直す。designer_task.md を削除 | 済(2026-10-15、gyym-mockup のブランチ `docs/split-design-and-dev-docs`。未マージ) |
| 4. トークンを一本化する | Figma → tokens.json → mockup の tokens.json / style.css の流れを作る。書き出し方法を決める | 未 |
| 5. 空白を埋める | Web、Android、部品の仕様、ダークモード、日本語タイポグラフィ | 継続 |

## 影響する文書

- `gyym-mockup/design-system/` 全体、`gyym-mockup/CLAUDE.md`、`gyym-mockup/docs/`
- `gyym-mockup/.github/ISSUE_TEMPLATE/design-change.md`、`.github/workflows/design-ci.yml`、
  `scripts/check-tokens.py`、`scripts/build-change-report.py`(`design-system/` のパスを参照している)
