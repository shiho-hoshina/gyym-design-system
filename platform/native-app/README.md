# Native App(Flutter / iOS・Android)

## 方針

- **UIは極力揃える**: 色・タイポ・余白・角丸などは shadcn デザインシステム(`../../tokens/`)を正とし、iOS/Android/Webで同じ見た目にする。
- **UXはOS固有の挙動を尊重する**: iOS は Apple HIG、Android は Material に従う(`ios/`、`android/` 参照)。
- Flutter では shadcn のコードを直接使えないため、shadcn のデザインルールを Flutter のテーマ/ウィジェットで再現する。
  コンポーネント対応表は `../../components/_mapping.md`。

## 未決事項(`../../decisions/` に記録する)

- Flutter側の実装方式: Material をテーマで寄せる / 独自ウィジェットを作る / コミュニティ製 shadcn 風パッケージを使う
- iOS と Android で分岐させるUX要素の一覧(ナビゲーション、戻る操作、ダイアログ、ピッカー等)
