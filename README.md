# SensorsMeetVision — series landing page

Repository: **`SensorsMeetVision/SensorsMeetVision.github.io`**
URL: **<https://sensorsmeetvision.github.io/>**

このリポジトリは中身がほぼ空の「入口」です。訪問者を**常に最新開催回**へ自動転送します。
本体のコンテンツは各開催回のリポジトリ側にあります。

```
現在の構成

  https://sensorsmeetvision.github.io/          ← このリポジトリ（転送のみ）
                    │
                    └─ 自動転送 ─→  https://sensorsmeetvision.github.io/smv2026/
                                     ← リポジトリ smv2026（2026年版の本体・永久保存）
```

対外的に案内する URL は `https://sensorsmeetvision.github.io/` の1つだけで済み、
`/smv2026/` は 2026 年版のアーカイブとして将来もそのまま生き続けます。

---

## 公開手順（初回のみ）

1. <https://github.com/organizations/SensorsMeetVision/repositories/new> で作成
   - Repository name: **`SensorsMeetVision.github.io`**（この名前でないとルート URL にならない）
   - **Public**
   - README / .gitignore / license は追加しない

2. push

   ```bash
   cd "C:\Users\tsuyo\Documents\Claude\Projects\ACCV WS\website-root"
   git init
   git add .
   git commit -m "Series landing page redirecting to SMV 2026"
   git branch -M main
   git remote add origin https://github.com/SensorsMeetVision/SensorsMeetVision.github.io.git
   git push -u origin main
   ```

3. **Settings → Pages** で Source = `Deploy from a branch`、Branch = `main` / `/ (root)`

---

## 次回開催時にやること

`index.html` の中の転送先 URL を **4 箇所**（コメントで `(1)`〜`(4)` と印を付けてある）
新しい開催回に書き換え、あわせて日付・会議名の表示を更新するだけ。

さらに `index.html` 末尾付近の「Past editions」ブロックのコメントを外して、
過去回へのリンクを並べておくと親切です。

```html
<li><a href="https://sensorsmeetvision.github.io/smv2026/">SMV 2026 — ACCV 2026, Osaka</a></li>
```

2026 年版のリポジトリ `smv2026` は**触らない**。そのまま残すことでアーカイブになります。

---

## 転送のしくみ

サーバ側の 301 リダイレクトは GitHub Pages では設定できないため、以下を併用しています。

| 手段 | 役割 |
|---|---|
| `<meta http-equiv="refresh">` | JavaScript 無効環境でも転送される |
| `<link rel="canonical">` | 検索エンジンに「本体は転送先」と伝え、重複扱いを避ける |
| `location.replace()` | 最速で転送。履歴を残さないので「戻る」で往復しない |
| 画面上のリンクボタン | 上記すべてが効かなかった場合の手動フォールバック |
