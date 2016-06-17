
# OpenID Connect 対応 仕様Draft

* __本項は実装検討中のAPI仕様をまとめるものです。未実装の情報となりますのでご注意ください__


## Code Flowの仕様 
1. PersoniumでStateの発行

1. Authorizationエンドポイントへのリクエスト

````
★Yahoo
  GET ｛Endpoint_URL｝?response_type=code&client_id=[Unit登録値]&redirect_uri=【code/state受け取りエンドポイント】&scope=openid+email+profile+address【任意】&state=[発行値]
```
```
  ★Google
  GET ｛Endpoint_URL｝?response_type=code&client_id=[Unit登録値]&redirect_uri=【code/state受け取りエンドポイント】&scope=openid%20email%20profile【任意】&state=[発行値]
```
  
1. 302が返ってくる（認証・認可許諾画面）のでリダイレクト（LocationHeader）
1. ユーザーがscope確認、ユーザーIDとパスワードの入力（302でそのまま返す）
1. リダイレクトURLに指定されたURLでの?パラメータから、code,state受け取り
1. stateの検証（違っていたら中断）
1. Tokenエンドポイントへのリクエスト

```
  ★Yahoo
  POST ｛Endpoint_URL｝
  Authoriziation: Basic {Base64_id:secret}
  Content-Type： application/x-www-form-urlencoded
  grant_type=authorization_code（固定）&code=【受け取ったコード】&redirect_uri=【↑と同じ】
```
```  
  ★Google
  POST ｛Endpoint_URL｝
  Content-Type： application/x-www-form-urlencoded
  code=【受け取ったコード】&client_id=[Unit登録値]&client_secret=[Unit登録値]&redirect_uri=【↑と同じ】&grant_type=authorization_code
```

1. ID_tokenの内容・署名検証
 * Yahoo HS256
 * Google RS256

1. Account検証、Personium Tokenの発行、返却

## ImplicitFlow仕様

1. State/nonceの発行※nonceはYahooのみ
1. Authorizationエンドポイントへのリクエスト

```
  ★Yahoo
  GET ｛Endpoint_URL｝?response_type=code+id_token&client_id=[Unit登録値]&redirect_uri=【code/state受け取りエンドポイント】&scope=openid+email+profile+address【任意】&state=[発行値]&nonce=[発行値]

```
```
  ★Google
  GET ｛Endpoint_URL｝?response_type=token+id_token&client_id=[Unit登録値]&redirect_uri=【code/state受け取りエンドポイント】&scope=openid%20email%20profile【任意】&state=[発行値]
```

1. 302が返ってくる（認証・認可許諾画面）のでリダイレクト（LocationHeader）
1. ユーザーがscope確認、ユーザーIDとパスワードの入力（入力画面を返す？）

1. リダイレクトURLに指定されたURLでの#フラグメントから、id_token,state,access_token受け取り
1. stateの検証（違っていたら中断）

1. ID_tokenの内容・署名検証

 * Yahoo CheckTokenエンドポイントへのリクエスト →nonce検証
 * Google RS256 

1. Account検証、Personium Tokenの発行、返却

## エンドポイントまとめ

### Yahooエンドポイント

* Authz:      https://auth.login.yahoo.co.jp/yconnect/v1/authorization
* Token:      https://auth.login.yahoo.co.jp/yconnect/v1/token
* CheckToken: https://auth.login.yahoo.co.jp/yconnect/v1/checktoken?id_token=

### Googleエンドポイント

* Discovery: https://accounts.google.com/.well-known/openid-configuration

 * ↓動的に取得する

* Authz: https://accounts.google.com/o/oauth2/v2/auth
* Token: https://www.googleapis.com/oauth2/v4/token
* Jwks_url: https://www.googleapis.com/oauth2/v3/certs

# 実装内容(随時変更)

##  /\_\_authzの機能追加
```
GET 
?response_type=token (token id_token)
&client_id=(アプリ設定時に指定された値・必須)
&redirect_uri=（任意値・必須）
```
* ①IdPの選択をユーザーから受け付ける(Yahoojp / Google)
* ②Stateを発行して、IdPに送信する
* ③code受け取りエンドポイント（なぞ）をredirect_uriとして指定する
* ④codeフローを指定する
* ⑤IdP（Yahoo,Google）から受けた302をそのまま返す

### 検討事項：ユーザーがIdpを指定する方法

案①→難しいかも
* client_idにIdpを識別する文字列を入れておく。
* アプリ登録画面でIdpを選ぶとそれに対応したClientIDが指定される
* OAuth規定上ClientIDに関する制約はない
* ※現状はClientIDはAppCellのURL(=該当するBoxのSchema属性値)である


案②→OAuth ユーザー固有パラメータ
* Idpを指定  dc_id_provider=(yahoojp / google)
* それ以外はPersoniumの通常処理とする



### 検討事項：Stateの発行ロジック

(検討中)

## 新Endpointの追加

①?code=XXXXXXX&state=YYYYYYYを受け取る
②stateを検証する
③Tokenエンドポイントにcode/ClientID/ClientSecretをPOSTする
④IDTokenを受け取る
⑤IDTokenを検証する
⑥Accessトークンを発行する


### 検討事項：名前候補

```
【/__redirect】
【/__callback】
【/__grant】←良さげ
【/__code】
https://demo.personium.io/oidcTest/__grant?code=XXXXX&state=YYYYYY

```

### 検討事項：IdPに登録しているClientID（PersoniumがRPの立場）が複数の場合の挙動

（検討中）
