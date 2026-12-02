# MONO — coffee & cake

静的Webサイトです。ビルド手順やフレームワークは不要です。

## 公開方法

リポジトリ直下のファイルとフォルダーを、ホスティングサービスの公開ルートへそのままアップロードしてください。公開ルートに `index.html` がある状態にします。

```text
index.html
menu.html
reservation.html
access.html
contact.html
css/site.css
js/site.js
assets/images/...
```

HTML内のCSS・JavaScript・画像参照は相対パスです。公開時は上記の階層を保ってください。

## ローカル確認

`index.html` をブラウザーで開くと表示できます。ページ間リンクは新しいタブで開きます。

予約・お問い合わせフォームの送信先と店舗の住所・営業時間は、実情報の設定後に利用できます。
