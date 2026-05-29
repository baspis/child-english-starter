# Child English Starter

小学生向け「家でできる英語スタート」プランの公開用Webページ（GitHub Pages 用）。

## Files

- `index.html`: 単一ファイルで完結する公開ページ。ビルド不要。フォントのみ Google Fonts をCDNから読み込みます。

## できること

- フェーズ（立ち上げ期／定着期）と曜日を選ぶと「今日やること・時間・使うもの・親の役割」が表示されます。
- 「今日のステップ」（Listen → Point → Together → One line → Replay）を押してチェックできます。
- 「今日できた！」でごほうびスタンプ（星）がたまります。週ごとにブラウザ内（localStorage）へ保存されます。
- 使う教材、1週間のながれ、はじめかた（3分チェック→スタート地点）、週1ログの項目を一覧できます。

## Privacy Policy

公開前提のため、以下は載せていません。

- 子どもの名前
- 家族構成の詳細
- 居住地・学校名
- 親の健康・生活事情
- 非公開メモリ由来の個別情報

## ローカルで開く

`index.html` をブラウザで直接開くか、簡易サーバーで確認できます。

```bash
cd child-english-starter
python3 -m http.server 8000
# http://localhost:8000/ を開く
```

## GitHub Pages

このフォルダを公開リポジトリにし、Pages の公開元（Source）をブランチの root に設定すれば `index.html` が表示されます。ビルド設定は不要です。
