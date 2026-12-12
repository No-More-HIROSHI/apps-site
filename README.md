# apps-site

iPhone アプリの公開ページ（サポートとプライバシーポリシー）を、まとめて置く所です。
App Store の「サポート URL」「プライバシーポリシー URL」と、アプリの設定画面のリンクに使います。

- 公開先：GitHub Pages（main ブランチのルート）
- アプリごとにフォルダを分けています：`<フォルダ名>/support.html`、`<フォルダ名>/privacy.html`
- ページは手で書かず、アプリ工場（`app-factory`）の道具 `scripts/site.py` が、各アプリの原稿から作ります
