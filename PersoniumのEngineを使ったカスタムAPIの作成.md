# PersoniumのEngineを使ったカスタムAPIの作成

## スクリプトのUPLOADと実行設定

Hello World !! と返すだけのスクリプトをつくって実行させてみましょう。

### Engine Service Collectionの作成

Cellマネージャでやったことをかく

### スクリプトファイルの作成と登録

hello.js
```
function(request) {
  return {
        status: 200,
        headers: {"Content-Type":"text/plain"},
        body: ["Hello World !!"]
  };
}
```

### スクリプトファイルのアップロード

Cellマネージャで__srcディレクトリにアップロード

### スクリプトの実行設定

#### Cellマネージャで実行設定

#### API操作で実行設定

## リクエストの受取とレスポンス送信

### レスポンス送信内容を変えてみる

#### HTMLでのレスポンス

#### JSONでのレスポンス

#### ステータスコードを変えてみる

301にして http://personium.ioにリダイレクト

### リクエストの受取

リクエストの情報は関数の引数で受け取ることができます。

#### リクエストボディのパース

    var bodyString = request.input.readAll();
