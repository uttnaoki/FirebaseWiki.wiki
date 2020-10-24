# 簡易リストのクローン

## 概要
- Firebaseで外部公開するための適当なWebページをダウンロードし、ローカルでサーバを立てる

## 手順
- gitとnodeは多分もう入ってる
- モジュールをインストール
```
$ npm install
```
- アプリダウンロード
```
$ git clone https://github.com/uttnaoki/simple-vue-list.git
$ git checkout before-firebase
```
- アプリのディレクトリへ移動
```
$ cd simple-vue-list
```
- サーバが起動することを確認
```
$ npm run serve
```
- 起動したサーバにブラウザでアクセスしてみる（http://localhost:8080/）
<img src="https://github.com/uttnaoki/FirebaseWiki/blob/main/SimpleList/001.PNG" height="400">