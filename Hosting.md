# Hosting

## 概要
- クローンしたWebページをパブリックに公開（ホスティング）する手順を記載
- 前提として適当なWebページのソースを用意（今回は`https://github.com/uttnaoki/simple-vue-list`を使用）

## 事前準備

### アプリのディレクトリへ移動
```
$ cd <path>/simple-vue-list
```
### firebase-tools インストール
```
$ npm install -g firebase-tools
```
### ログイン
```
$ firebase login
```

## Firebaseのサイトでプロジェクト作成

### Firebaseにサインイン
- Firebaseのサイトにアクセスし、サインインします。
### プロジェクト作成
<img src="https://github.com/uttnaoki/FirebaseWiki/blob/main/Hosting/001.PNG" height="400">

### プロジェクト名を入力
<img src="https://github.com/uttnaoki/FirebaseWiki/blob/main/Hosting/002.PNG" height="400">

### Googleアナリティクスはアカウントがあれば追加でもしたらいいと思います。
<img src="https://github.com/uttnaoki/FirebaseWiki/blob/main/Hosting/003.PNG" height="400">

### 続行をクリック
<img src="https://github.com/uttnaoki/FirebaseWiki/blob/main/Hosting/004.PNG" height="400">

### Firebase上でプロジェクトが作成されました
<img src="https://github.com/uttnaoki/FirebaseWiki/blob/main/Hosting/005.PNG" height="400">

## ローカルのソースをFirebaseにデプロイ
### ローカルのプロジェクトにfirebaseの設定をします
```
$ firebase init
? Are you ready to proceed? (Y/n)
  [Enter]
( ) Hosting: Configure and deploy Firebase Hosting sites
  [space, Enter]
> Use an existing project
  [Enter]
> simple-vue-list (simple-vue-list)
  [Enter]
? What do you want to use as your public directory?
  dist [Enter]
? Configure as a single-page app (rewrite all urls to /index.html)? (y/N)
  y [Enter]
? Set up automatic builds and deploys with GitHub? (y/N)
  [Enter]
```
- 公開用にビルド（buildとdeployを一緒にしたコマンドをpackage.jsonに書いてもいい）
```
$ npm run build
```
### ビルドしたソースをfirebaseにデプロイ（公開）
```
$ firebase deploy
```
### 上記コマンドにより公開用URLが表示されるのでアクセスします（https://<プロジェクト名>.web.app/）
<img src="https://github.com/uttnaoki/FirebaseWiki/blob/main/Hosting/006.PNG" height="400">