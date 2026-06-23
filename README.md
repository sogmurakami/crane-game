# クレーンゲーム（つかめ！ドリームUFOキャッチャー）

ブラウザだけで動く、自己完結型の3Dクレーンゲームです（GitHub Pages 配信用）。
Babylon.js + Havok を使用。各HTMLは単一ファイルで完結（画像・音は埋め込み、ライブラリはCDN）。

## ファイル
- `index.html` … 本編
- `rare-test.html` … レア／スーパーレア／シークレットの確認用
- `secret-test.html` … シークレット確認用

## 公開URL
GitHub Pages 有効化後： `https://<オーナー名>.github.io/crane-game/`

## 操作
- 移動：矢印/WASD（スマホは画面ボタン、アケコン対応）
- つかむ：スペース / Aボタン
- 視点：マウス/指ドラッグ、または右スティック
- F または アケコンのXボタンで「歩行⇄操作」切替

## 更新方法
このフォルダ内のHTMLを差し替えて `git push` すると、GitHub Pages が自動更新します。
（元データは別の業務モノレポで管理。最新版HTMLをここへコピーしてpush）
