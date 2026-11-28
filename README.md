# まわり道ノート（yorimichi-note）

遠回りした経歴を「路線図」にして、前向きに投稿・応援し合う Android アプリです。

- 画面: `www/index.html`（HTML + CSS + JavaScript）
- Android 化: [Capacitor](https://capacitorjs.com/) 8
- データ保存: Supabase（プロジェクト `onstayly` 内の `ym_` で始まるテーブル。アプリからは `ym_` で始まる関数だけを呼ぶ）
- ビルド: GitHub Actions（`.github/workflows/android.yml`）

## ビルドの流れ

`main` に push するたびに GitHub Actions が動き、Actions の実行結果ページの「Artifacts」に次のファイルができます。

| ファイル | 使い道 |
| --- | --- |
| `test-apk-番号` | スマホに直接入れて試す用（zip の中の `app-debug.apk`） |
| `play-aab-番号` | Google Play に提出する用（署名鍵のシークレットを登録したときだけ作られる） |

バージョン番号は Actions の実行番号が自動で入ります。

## 署名鍵のシークレット

Settings → Secrets and variables → Actions に次の4つを登録します。

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

署名鍵（`upload-keystore.jks`）はリポジトリに入れないでください。

## プライバシーポリシー

`docs/privacy.html` を GitHub Pages で公開します（Settings → Pages → Branch: `main` / フォルダ: `/docs`）。
公開先: https://arimadevlab.github.io/yorimichi-note/privacy.html

## Google Play 向けの対応

- 利用規約への同意（初回起動時）
- 投稿の通報（3人以上で自動非表示）
- ユーザーのブロック／解除
- 自分の投稿の削除、自分のデータの一括削除
- 1端末あたり1時間に5件までの投稿制限

## 画面を変更したとき

`www/index.html` を編集して push するだけで、Actions が Android 用に組み込み直します。
