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

```
function(request) {
  return {
        status: 200,
        headers: {"Content-Type":"text/html"},
        body: ["<html><body><h2>Hello World !!</h2></body></html>"]
  };
}
```

#### JSONでのレスポンス

```
function(request) {
  var res = { 
    key: "helloWorld",
    message: "Hello World !!"
  }; 
  return {
        status: 200,
        headers: {"Content-Type":"application/json"},
        body: [JSON.stringify(res)]
  };
}
```


#### ステータスコードを変えてみる

301にして http://personium.ioにリダイレクト

```
function(request) {
  return {
        status: 301,
        headers: {"Location":"http://personium.io"}
  };
}
```


### リクエストの受取

リクエストの情報は関数の引数で受け取ることができます。
```
function(request) {
  // request これです
　.... 
}
```

requestオブジェクトのプロパティとして以下のとおり情報が取得可能です。

|キー|用途|
|:--|:--|
|method|メソッドが取得できます。|
|headers|ヘッダ情報が取得できます。|



#### メソッドに応じて処理を振り分ける

GETメソッド以外はエラーとする

```
function(request) {
  if (request.method !== 'GET') {
    return {
      status: 405,
      body: ['Method Not Allowed']
    };
  }
  return {
        status: 200,
        body: ["GET method is fine"]
  };
}
```


#### リクエストボディの読み取り

##### 短いテキストの場合

    var reqString = request.input.readAll();

##### バイナリや長大なテキストの場合

未稿

#### リクエストボディのパース

##### x-www-formurlencodedの場合

Personium Engineが提供しているユーティリティ関数を用いてパース可能です。

```
    var params = _p.util.queryParse(reqString);
```

##### JSONの場合

標準のJSONオブジェクトを使ってパースが可能です。

```
    var req = JSON.parse(reqString);
```
