# うちのこマネー 法務文書

iOS アプリ「うちのこマネー - ペットの家計簿」のプライバシーポリシーと利用規約。

| | URL |
| --- | --- |
| プライバシーポリシー | https://kaedoit.github.io/uchinoko-money-legal/privacy |
| 利用規約 | https://kaedoit.github.io/uchinoko-money-legal/terms |
| 入口（サポート） | https://kaedoit.github.io/uchinoko-money-legal/ |

## このリポジトリを直接編集しないでください

本文の実体は、アプリ側リポジトリ（`kaedoit/uchinoko-money`）の
`constants/legal/*.json` にあります。**そこだけが正です。**

アプリ内に表示している本文と、この HTML は同じ JSON から作られます。
片方だけ直すと食い違います。

```
constants/legal/{privacy,terms}.json   ← 本文
constants/company.json                 ← 会社情報・最終更新日
        ↓ npm run legal:web
public/legal/*.html                    ← ここへコピーするもの
```

## 更新のしかた

1. アプリ側で `constants/legal/*.json` を直す
2. `constants/company.json` の `lastUpdatedOn` を直す
3. `npm run legal:web` を実行
4. `public/legal/*.html` をこのリポジトリへコピーして push

運営: 株式会社IQ200
