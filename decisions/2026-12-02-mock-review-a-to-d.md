# モックの A〜D の確認で出た指摘への対応(2026-12-02)

- 決定者: ユーザー(指摘と方針)。細かい当て方は Claude(モックの判断)。
- 影響: [patterns/auth.md](../patterns/auth.md) 1 章、[patterns/navigation.md](../patterns/navigation.md) 3・4 章、[patterns/home.md](../patterns/home.md) 6-6、[patterns/search-filter.md](../patterns/search-filter.md) 3-4、[patterns/reservation.md](../patterns/reservation.md)、[components/selection.md](../components/selection.md)、gyym-mockup の `docs/CHANGELOG.md`(2026-12-02)

## 決めたこと

| 項目 | 決めたこと | 理由 |
|---|---|---|
| A3 新規登録 | 必須の入力(メールアドレス・パスワード・パスワード(確認))がすべて入り、規約への同意にチェックするまで「登録する」を押せない(Disabled)。 | 同意のチェックは「最初は OFF(明示的に同意してもらう)」の決まりなので、同意なしで進めるのは仕様に合わない。入力についても、必須の項目がそろうまで押せない B3 と同じにする(ユーザーの判断)。 |
| A4・A5・A8〜A10 | ボタンは画面下に固定せず、入力欄のすぐ下に置く(Figma どおり)。 | ユーザーの指示。Figma の Footer は Main の直後に続く。 |
| Drawer | 上部(ハンドル・見出し)を押したまま下へ引くと、シートが指についてきて閉じる。高さの 1/4 以上か、速く引いたときに閉じ、足りなければ元に戻る。全画面の Drawer に当てる。 | ユーザーの指示(B3-5 の Drawer で気づいた)。iOS のシートと同じ操作で閉じられるようにする。1/4・速さのしきい値はモックの判断。 |
| C のお知らせ・キャンペーン枠 | いったん出さない。 | 今表示する画像がないため(ユーザーの判断)。枠の仕様(6-6)は残す。 |
| D1 の入場チケットのプラン | `GYYM/PlanItem` の Type=Ticket(「残n席」+「入場チケットを購入する」)はいったん使わず、時間の枠(Type=Schedule)のスタイルだけで出す。 | 今の仕様では入場チケットのプログラムを見分けられないため(ユーザーの判断)。 |
| D5・D6 のスケジュール | 日付のチップは「今日」から並べる(最初に選ばれているのも今日)。 | ユーザーの指示。Figma の D5-3・D6・D6-2・D6-6 も「今日 9/28」を先頭(Pressed)に足し、「明日 9/29」を Default にした。 |
| スクロール中のヘッダー | スクロールできる画面はすべて、スクロール中にヘッダーを白にする(AppBar Sub・Scrolled + StatusBar Default)。一番上に戻したら Brand に戻す。 | ユーザーの指示。これまでは C・D5・D6 だけだった。[navigation.md](../patterns/navigation.md) 3 章。 |
| 画面内タブ(Tabs Line)の列の外の余白 | 列の外に余白を足さない(列の内側は Figma どおり 4px)。 | ユーザーの指摘(キャプチャ)。モックの D5・D6 のタブに、古い共通のスタイルの外側の余白(上下 12px・左右 16px)が残り、Figma より内側・上下に広く出ていた。仕様の変更ではなく、モックの直し。 |
| フォント | モックの文字を Noto Sans JP にした(これまでは Mac では Hiragino Sans で表示されていた)。 | ユーザーの指摘(数字の形が Figma と違う)。Figma の文字はすべて Noto Sans JP で、Web の基準も Noto Sans JP([typography.md](../foundations/typography.md))。 |
| 実機のステータスバー | モックは幅 500px 以下・ホーム画面から起動したときダミーのステータスバーを出さない。そのとき実機のステータスバー(ブラウザのツールバー・Android の PWA)の色は、上に見えているヘッダーの色(Primary / スクロール後の白 / 写真の上は暗い灰)に合わせる。 | ユーザーの確認依頼。背景色とスクロール時の変化が実機でも分かるようにする。 |

## 確かめたこと(仕様の変更なし)

- A6-1(メールアドレス確認中)はモックにある(`a6_email_verify.html`)。1.8 秒で A6-3 へ進むので見えにくかった。中身は Figma の A6-1_v2 と同じ。
- HugeIcons: Figma(old・検討・参考を除く)の HugeIcon とモックの SVG を見比べ、違うものを Figma のアイコンに差し替えた(A2 の指紋など)。D4 のキーワードのクリアは Figma では HugeIcon ではなく Remix の close-fill(12px)なので、そのとおりにした。
- D1 の評価の星は塗り・base/secondary、バッジは名前だけ、最後のプランの下に線なし、プランの上段の高さ(写真 100×112 固定・最小 112px)は、どれも既存の決まり(search-filter.md 3-3・3-4、[2026-11-19](2026-11-19-planitem-height.md))どおりに直した。

## 残っていること

- [x] Figma の D5-3・D6 の日付のチップを「今日」からに直した(2026-12-02)。
- [x] A3 の「登録する」を、入力と同意がそろうまで押せなくした(2026-12-02)。
