# ログイン前もタブバーを出し、探す以外のタブはアラートで止める(2026-10-30)

- 決定者: shiho-hoshina。アラートの文言の案は Claude
- 影響: [patterns/navigation.md](../patterns/navigation.md)、[patterns/auth.md](../patterns/auth.md)、[patterns/home.md](../patterns/home.md)、[patterns/search-filter.md](../patterns/search-filter.md)
- 以前の判断: navigation.md の「ログイン前はタブバーを出さない」(移行元は gyym-mockup の rules.md)

## 決めたこと

1. ログイン前(C1、ログイン前の D1・D2)もタブバーを出す。
2. ログイン前に「探す」以外のタブを押したときは、画面を切り替えずに「ログインが必要です」という内容のアラートを出す(「キャンセル」+「ログイン」)。
3. TOP 画面の最終チェックで見つかった、仕様書と Figma の食い違いを次のように揃えた。
   - 予約中の施設が 0 件のときの表示は **Figma を正**にする(「現在、予約はありません。」だけで、ボタンなし)。
   - ホームのセクション構成は Figma に合わせて仕様書を更新する。
   - 「C1_Scrolled」フレームは、ヘッダーの色の変化だけを見せるもの。本文の中身は HTML でログイン前・後それぞれに作る。
   - C2(予約あり)のヘッダーが `State=LoggedOut` のままだったので、`LoggedIn` に直した(Figma)。

## 理由

- タブバーを隠していたのは、ログイン前に各タブへ入れてしまうのを防ぐためだった。アラートで止めれば同じ目的を果たせるうえ、ログイン前でもアプリの全体像(タブの構成)が分かる。

## 未決

- [ ] アラートの文言(navigation.md の表は案)
- [ ] ログインした後に、押したタブを開くか C2 に戻すか
