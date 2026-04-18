# Vercel公開手順

## 事前準備

1. GitHubアカウントを作成
   https://github.com → 「Sign up」
   メールアドレスとパスワードを設定するだけ

2. Vercelアカウントを作成
   https://vercel.com → 「Sign Up」→「Continue with GitHub」
   GitHubアカウントで連携するのが一番簡単

---

## フォルダをGitHubにアップロード

### 方法A：GitHub Desktopを使う（推奨・操作が簡単）

1. https://desktop.github.com からGitHub Desktopをインストール
2. 「Add an Existing Repository」→ unso-checkerフォルダを選択
3. 「Publish repository」ボタンをクリック
4. Repository nameを「unso-checker」に設定→「Publish Repository」

### 方法B：ブラウザだけで行う

1. https://github.com/new でリポジトリを作成
   Repository name: unso-checker
   Public にチェック → 「Create repository」
2. 「uploading an existing file」をクリック
3. unso-checkerフォルダの中身を全部ドラッグ＆ドロップ
4. 「Commit changes」をクリック

---

## VercelにデプロイRecipe

1. https://vercel.com/dashboard を開く
2. 「Add New」→「Project」をクリック
3. GitHubのunso-checkerを選んで「Import」
4. 設定はそのままで「Deploy」ボタンをクリック
5. 2〜3分待つと「Congratulations!」が表示される
6. URLが発行される例：https://unso-checker.vercel.app

これでスマホからアクセスできる状態になります！

---

## 独自ドメインの設定（任意・年額1,500円程度）

1. お名前.com や Value Domain でドメイン取得
   例：unso-checker.jp（年額1,000〜2,000円）
2. Vercelのプロジェクト設定→「Domains」→ドメインを追加
3. DNSの設定をドメイン会社のサイトで変更（サポートに聞けばやってくれます）
