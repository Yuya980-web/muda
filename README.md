# 無駄遣いノート

買ったものを「無駄」「必要」「我慢」に仕分けて記録する個人用ツール。
Cloudflare Workers（静的アセット）で公開する。

## 構成
- public/ … 公開するファイル一式（index.html が本体）
- wrangler.jsonc … Workers の設定（name: muda-note / assets: ./public）

## 更新方法
public/ 内のファイルを差し替えて main に Commit すると、Cloudflare が自動で再公開する。

## データについて
- 記録は端末・ブラウザごとに保存される（サーバーには送られない）
- 機種変更などに備えて、画面下の「バックアップを保存」でときどき書き出す
