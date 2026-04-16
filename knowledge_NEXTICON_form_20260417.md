# ナレッジ：NEXT ICON PROJECT エントリーフォーム構築

## 2026/04/17 tabiOS エントリーフォーム作成・公開

### やったこと
- .pagesファイルから規約・プライバシーポリシーをOCRで抽出
- HTMLエントリーフォームを作成（デザイン込み）
- Google Apps Scriptでスプレッドシート連携
- GitHub Pagesで公開

### 使った指示（プロンプトのパターン）
- 「Googleフォームの作成をして」→HTMLフォームで代替
- 「Googleスプレッドシートに集めたい」→Apps Script連携
- 「VPSでURL化したい」→SSH接続トラブル→GitHub Pagesに切り替え

### 成果物
- HTML：https://daxto0817-maker.github.io/entry-form/entry.html
- スプレッドシート：https://docs.google.com/spreadsheets/d/1-6kNHig_S2VcOJwZN1roW9KaL2u7TfxhPhdxKpPQfsc/edit
- Apps Script URL：https://script.google.com/macros/s/AKfycbyg3vf7CK98YigP9dYkn9GIa_NQBkBBMScHpv9bFneMvN6oAc3AdVxVKPpV6CMHeam8/exec

### 気づき・改善点
- VPSはnginxインストール後にufwがSSH（22番）を閉じるトラブルあり→ConoHaコンソールで対応必要
- .pagesファイルはZIP解凍→preview.jpgをOCRで読むのが最速
- scpは日本語ファイル名が文字化けするので英語名にリネームが必須
- GitHub Pagesはコマンド不要でブラウザだけで完結、初心者向けに最適

### 再利用できる型
- HTMLフォーム + Apps Script + GitHub Pagesの三点セット
- .pagesファイル読み取り：unzip → preview.jpg → pytesseract OCR
- VPSのSSH閉塞時はConoHaコンソールでufw allow 22 && ufw reload

### タグ
#フォーム #GoogleAppsScript #GitHubPages #HTML #VPS #ConoHa #NEXTICON
