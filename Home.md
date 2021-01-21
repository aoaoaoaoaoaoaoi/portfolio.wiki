## 環境
elm 0.19.1 + [elm-live](https://github.com/wking-io/elm-live) 4.0.2

## [elm-live](https://github.com/wking-io/elm-live)の使用
ReadMeに書いてあることをそのまま実行する
1. ```npm install --save-dev elm elm-live```
2. ```elm-live src/Main.elm --open```

2のコマンドでelm-liveコマンドがないと言われたが、パスが通っていなかった<br>
以下のようにパスを指定したりして解決する<br>
```.\node_modules\.bin\elm-live src\Main.elm --open```

## 参考
[エンジニアでポートフォリオ作りました](https://qiita.com/turmericN/items/76559f0b70983469e7c7)<br>
[HTML to Elm](http://mbylstra.github.io/html-to-elm/)<br>
[npm でローカルインストールしたパッケージを CLI でコマンド実行する方法（npm-srcipts, npx）](https://qiita.com/sugurutakahashi12345/items/b814a09b65d8852226ad)
