# Figma 色変数 Tailwind→GYYM 置換: 変更前の値(ロールバック用)

2026-10-06 に Figma「for GYYM_shadcn/ui kit」の `2. Theme` / `3. Mode` の色変数81箇所を置換した。
下記は置換前の値(`コレクション|変数|モード|旧値`)。`alias:` は変数参照、`#` は直書きの値。

方針(要約):
- neutral → GYYM grey(Darkは一段暗い側にずらす: 950→900, 900→800, 800→700, 700→600, 600→500、他は同番号)
- red → Error、blue → Primary/400(sidebar-primary-dark)・Info(custom/blue-500)
- amber → Warning(Dark: 50→50, 950→900, 900→800)
- chart-1〜5 → Primary の明暗(Light: 800/600/400/300/200、Dark: 200/300/400/500/600)
- 直書きのTailwind値は GYYM の色に置き換え(透明度は維持)

## 変更前

```
2. Theme|colors/accent-dark|Default|alias:tailwind colors/neutral/700
2. Theme|colors/accent-foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/background-dark|Default|alias:tailwind colors/neutral/950
2. Theme|colors/card-dark|Default|alias:tailwind colors/neutral/900
2. Theme|colors/card-foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/destructive-dark|Default|alias:tailwind colors/red/400
2. Theme|colors/destructive-foreground-light|Default|alias:tailwind colors/red/50
2. Theme|colors/destructive-foreground-dark|Default|alias:tailwind colors/red/50
2. Theme|colors/foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/muted-dark|Default|alias:tailwind colors/neutral/800
2. Theme|colors/muted-foreground-dark|Default|alias:tailwind colors/neutral/400
2. Theme|colors/popover-dark|Default|alias:tailwind colors/neutral/800
2. Theme|colors/popover-foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/primary-dark|Default|alias:tailwind colors/neutral/200
2. Theme|colors/primary-foreground-dark|Default|alias:tailwind colors/neutral/900
2. Theme|colors/ring-dark|Default|alias:tailwind colors/neutral/500
2. Theme|colors/secondary-dark|Default|alias:tailwind colors/neutral/800
2. Theme|colors/secondary-foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/chart-1-light|Default|alias:tailwind colors/orange/600
2. Theme|colors/chart-1-dark|Default|alias:tailwind colors/blue/700
2. Theme|colors/chart-2-light|Default|alias:tailwind colors/teal/600
2. Theme|colors/chart-2-dark|Default|alias:tailwind colors/emerald/500
2. Theme|colors/chart-3-light|Default|alias:tailwind colors/cyan/900
2. Theme|colors/chart-3-dark|Default|alias:tailwind colors/amber/500
2. Theme|colors/chart-4-light|Default|alias:tailwind colors/amber/400
2. Theme|colors/chart-4-dark|Default|alias:tailwind colors/purple/500
2. Theme|colors/chart-5-light|Default|alias:tailwind colors/amber/500
2. Theme|colors/chart-5-dark|Default|alias:tailwind colors/rose/500
2. Theme|colors/sidebar-dark|Default|alias:tailwind colors/neutral/900
2. Theme|colors/sidebar-foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/sidebar-primary-dark|Default|alias:tailwind colors/blue/700
2. Theme|colors/sidebar-primary-foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/sidebar-accent-dark|Default|alias:tailwind colors/neutral/800
2. Theme|colors/sidebar-accent-foreground-dark|Default|alias:tailwind colors/neutral/50
2. Theme|colors/sidebar-ring-dark|Default|alias:tailwind colors/neutral/600
3. Mode|alpha/5|Dark|#0A0A0AF2
3. Mode|alpha/10|Dark|#0A0A0AE5
3. Mode|alpha/20|Dark|#0A0A0ACC
3. Mode|alpha/30|Dark|#0A0A0AB2
3. Mode|alpha/40|Dark|#0A0A0A99
3. Mode|alpha/50|Dark|#0A0A0A80
3. Mode|alpha/60|Dark|#0A0A0A66
3. Mode|alpha/70|Dark|#0A0A0A4D
3. Mode|alpha/80|Dark|#0A0A0A33
3. Mode|alpha/90|Dark|#0A0A0A1A
3. Mode|custom/input\50 dark:input\80|Light|#E5E5E580
3. Mode|custom/input\30 dark:transparent|Light|#E5E5E54D
3. Mode|custom/input\30 dark:input\30|Light|#E5E5E54D
3. Mode|custom/destructive dark:destructive\60|Dark|#F8717199
3. Mode|custom/destructive dark:destructive\70|Dark|#F87171B2
3. Mode|custom/destructive dark:destructive\90|Dark|#F87171E5
3. Mode|custom/destructive\10 dark:destructive\20|Light|#DC26261A
3. Mode|custom/destructive\10 dark:destructive\20|Dark|#F8717133
3. Mode|custom/destructive\20 dark:destructive\40|Light|#DC262633
3. Mode|custom/destructive\20 dark:destructive\40|Dark|#F8717166
3. Mode|custom/destructive\20 dark:destructive\30|Light|#DC262633
3. Mode|custom/destructive\20 dark:destructive\30|Dark|#F871714D
3. Mode|custom/destructive\40 dark:destructive\60|Light|#DC262666
3. Mode|custom/destructive\40 dark:destructive\60|Dark|#F8717199
3. Mode|custom/destructive\40 dark:destructive\40|Light|#DC262666
3. Mode|custom/destructive\40 dark:destructive\40|Dark|#F8717166
3. Mode|custom/amber\900 dark:amber\50|Light|alias:tailwind colors/amber/900
3. Mode|custom/amber\900 dark:amber\50|Dark|alias:tailwind colors/amber/50
3. Mode|custom/amber\50 dark:amber\950|Light|alias:tailwind colors/amber/50
3. Mode|custom/amber\50 dark:amber\950|Dark|alias:tailwind colors/amber/950
3. Mode|custom/amber\200 dark:amber\900|Light|alias:tailwind colors/amber/200
3. Mode|custom/amber\200 dark:amber\900|Dark|alias:tailwind colors/amber/900
3. Mode|custom/neutral\800 dark:neutral\300|Light|alias:tailwind colors/neutral/800
3. Mode|custom/neutral\800 dark:neutral\300|Dark|alias:tailwind colors/neutral/300
3. Mode|custom/outline|Light|#A3A3A380
3. Mode|custom/outline|Dark|#73737380
3. Mode|custom/outline\10 dark:outline\20|Light|#A3A3A31A
3. Mode|custom/outline\10 dark:outline\20|Dark|#73737333
3. Mode|custom/blue-500 dark:blue-600|Light|alias:tailwind colors/blue/500
3. Mode|custom/blue-500 dark:blue-600|Dark|alias:tailwind colors/blue/600
3. Mode|custom/popover\70|Dark|#262626B2
3. Mode|custom/foreground\10|Light|#0A0A0A1A
3. Mode|custom/foreground\10|Dark|#FAFAFA1A
3. Mode|custom/bg-background\20 dark:bg-background\10|Dark|#0A0A0A1A
3. Mode|custom/bg-primary\5 dark:bg-primary\10|Light|#1717170D
3. Mode|custom/alpha-30 dark:alpha-20|Dark|#0A0A0ACC
```
