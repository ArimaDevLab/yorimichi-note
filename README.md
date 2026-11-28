# まわり道ノート（yorimichi-note）

遠回りした経歴を「路線図」にして、前向きに投稿・応援し合うウェブアプリです。

- 公開URL: https://arimadevlab.github.io/yorimichi-note/
- 画面: `index.html`（HTML + CSS + JavaScript の1ファイル）
- データ保存: Supabase（プロジェクト `onstayly` 内の `ym_` で始まるテーブル。画面からは `ym_` で始まる関数だけを呼ぶ）
- スマホのホーム画面に追加できます（`manifest.webmanifest`）

## 公開のしかた

Settings → Pages → Source: 「Deploy from a branch」、Branch: `main`、フォルダ: `/ (root)` → Save。
数分で公開URLにアクセスできるようになります。以後は `index.html` などを変更して push するだけで反映されます。

## 入っている機能

- 経歴を路線図にして投稿、「わかる」「いい寄り道」「応援してる」で反応
- 初回の利用規約への同意
- 投稿の通報（3人以上で自動非表示）、ユーザーのブロック／解除
- 自分の投稿の削除、自分のデータの一括削除
- 1ブラウザあたり1時間に5件までの投稿制限

## メモ

Android アプリ版（Capacitor）は最初の2コミットの履歴に残っています。
