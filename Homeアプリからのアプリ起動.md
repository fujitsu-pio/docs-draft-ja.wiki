# Homeアプリからのアプリ起動

Personiumアプリには様々な形態がありますが、ここでは最も標準的なHomeアプリから起動されるアプリについて、以下を説明します。

+ アプリ起動時に渡されるパラメタ
+ アプリ起動後に行うべき処理

## アプリ起動時に渡されるパラメタ

ホームアプリのアプリランチャは以下のURLを呼び出すことでアプリ起動を行います。

    {AppUrl}#cell={cellUrl}&refresh_token={refreshToken}

例
    myapp-custom-scheme://#cell=https://demo.personium.io/john.doe/&refresh_token=RA~egJWZ....FQ
    https://some.svr.example/my-app/index.html#cell=https://pds.personium.example/john.doe/&refresh_token=RA~egJ....FQ

## アプリ起動後に行うべき処理

1. Cell URLとRefresh Tokenを受け取る
1. アプリ認証トークンを取得する
1. アクセストークンを受け取る
1. BoxのURLを取得する
1. Box配下の各種リソースにアクセスする。

### Cell URLとRefresh Tokenを受け取る

この部分はアプリケーションの実装手段(Androidアプリ、HTML5アプリ、iOSアプリ, etc.)や実装言語によります。
一般的にカスタムスキームURIで起動されたアプリは自分がどのようなURLで起動されたかを取得可能です。まず、それぞれの実装において起動URLを取得してください。

次に取得できた起動URLから#以下をパースして、cell, refresh_tokenパラメタを取得してください。

### アプリ認証トークンを取得する

{未稿}

### アクセストークンを受け取る
{未稿}

### BoxのURLを取得する
{未稿}

### Box配下の各種リソースにアクセスする
{未稿}


