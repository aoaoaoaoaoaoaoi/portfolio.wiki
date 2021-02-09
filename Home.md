# 現在の起動コマンド
```.\node_modules\.bin\elm-live src\Main.elm --start-page=index.html -- --output=elm.js```

## 環境
elm 0.19.1 + [elm-live](https://github.com/wking-io/elm-live) 4.0.2

## [elm-live](https://github.com/wking-io/elm-live)の使用
ReadMeに書いてあることをそのまま実行する
1. ```npm install --save-dev elm elm-live```
2. ```elm-live src/Main.elm --open```

2のコマンドでelm-liveコマンドがないと言われたが、パスが通っていなかった<br>
以下のようにパスを指定したりして解決する<br>
```.\node_modules\.bin\elm-live src\Main.elm --open```

## cssの使用
以下を参考にした<br>
[Elmで外部cssを読み込みつつ、ホットリローディングしたい](https://scrapbox.io/esaka-sandbox/Elm%E3%81%A7%E5%A4%96%E9%83%A8css%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E3%81%A4%E3%81%A4%E3%80%81%E3%83%9B%E3%83%83%E3%83%88%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%97%E3%81%9F%E3%81%84)<br>
<br>
Main.htmlを作成して、その中でcssとelmファイルをビルドしたものを読み込む

## アイコンの使用
Google Material Iconsを使用した<br>
[Material Icons Guide](https://google.github.io/material-design-icons/)<br>
[Icons](https://material.io/resources/icons/?icon=account_circle&style=baseline)<br>
<br>
疑似属性での使用方法<br>
[Google Material Iconsを疑似要素（before/after）に文字コードを指定して使う](https://yamatonamiki.com/blog/196/)

## 競技プログラミングのレート取得
以下を使用した<br>
[Kyopro-Ratings](https://github.com/algon-320/Kyopro-Ratings)

## HTTP通信
Taskを使用<br>
レート取得とリポジトリ情報を同時に取得することと、リポジトリ情報を再帰で取得することを考慮してTaskにした<br>
同時に取得するには```Cmd.batch```を使用する<br>

## 参考
[エンジニアでポートフォリオ作りました](https://qiita.com/turmericN/items/76559f0b70983469e7c7)<br>
[HTML to Elm](http://mbylstra.github.io/html-to-elm/)<br>
[npm でローカルインストールしたパッケージを CLI でコマンド実行する方法（npm-srcipts, npx）](https://qiita.com/sugurutakahashi12345/items/b814a09b65d8852226ad)<br>
[Elmで外部cssを読み込みつつ、ホットリローディングしたい](https://scrapbox.io/esaka-sandbox/Elm%E3%81%A7%E5%A4%96%E9%83%A8css%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E3%81%A4%E3%81%A4%E3%80%81%E3%83%9B%E3%83%83%E3%83%88%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%97%E3%81%9F%E3%81%84)<br>
[ブログに競プロのレーティングを表示するようにした(その2)](https://algon-320.hatenablog.com/entry/2019/04/06/011234)<br>
[ElmでHttpをわかってしまおう](https://qiita.com/ababup1192/items/b03fce202e1018bc4992)<br>
[ElmのHttpとJson.Decode、Taskの実践的な使い方](https://qiita.com/sand/items/63a0d9200b7139b8ab61)<br>
[Decoding a list of records](https://riptutorial.com/elm/example/22243/decoding-a-list-of-records)<br>
