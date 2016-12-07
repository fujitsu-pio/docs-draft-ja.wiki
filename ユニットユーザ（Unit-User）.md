ユニットユーザとはセルのCRUD等ユニットレベルのAPIを操作する主体のこと。ユニットユーザは、ユニットユーザトークン（Unit User Token (UUT)）またはユニットマスタートークン（Unit Master Token (UMT)）を用いてAPIアクセスを行う。

UUTはpersoniumをサービスとして提供するときに大きな役割を担うが、PersoniumはUUTを使わずUMTのみを使って運用することもできる。サービス・プロバイダがUUTを使う最大の動機は、セルの課金先をまとめて管理することである。すなわち、サービス・プロバイダが自身の顧客それぞれに異なるUUTを発行し、これをつかってセル CRUD APIアクセスをしてもらうことで以下が実現する。

1. セル作成時、自身が持ち主であるという情報とともにセルが作成される。
2. セル検索時、自身が作成したセル以外は検索されない。
3. セル削除時、自身が作成したセル以外の削除は失敗する。

一方で、一つの個人・組織が自身専用ユニットを持っている場合は、そのユニットに作られるセルはすべて自身の管理となるため、上記のような機能は不要である。その場合はUUTのかわりにUMTを用いて運用を行っても問題はない。

ユニットユーザは識別子を持ち、それをユニットユーザ名と呼ぶ。
ユニットはユニットユーザ名の管理機構を持たず、外部の管理機構の存在を前提とする。

![unituser](https://github.com/fujitsu-pio/docs-draft-ja/wiki/images/unituser.png)

## ユニットレベル制御エンティティ（セル）のオーナー属性

セルにはオーナー（owner）という隠し属性が存在する。 隠し属性というのはOData形式のAPIから内容を確認することはできないが、すべてのセルに一つ存在する属性である。隠し属性の他の例としてはセル制御エンティティのaccountが挙げられる。accountはhashedCredentialという名前のパスワードハッシュを格納する属性が定義されている。

オーナーはセル作成時に設定したら変更は行えない。

## ユニットユーザの種類

### ユニットアドミン（Unit Admin）

ユニットに対して全操作が可能なユーザ

### ユニットユーザ（Unit User）

オーナーが一致するセルに対して全操作が可能なユーザ。
セルの検索を実施するとオーナーが一致するセルのみ検索可能

## ユニットトークンの種類

### ユニットマスタートークン（Unit Master Token (UMT)）

ユニット内で一意のトークンで、このトークンでアクセスするとUnit Adminとして扱われる。
dc-config-default.propertiesの「io.personium.core.masterToken=」に任意の文字列を設定する。
X-Dc-Unit-Userヘッダに任意の文字列を指定することで、その文字列をユニットユーザ名とするユニットユーザとして動くことも可能

例

https://demo.personium.io/adm#pds というユニットユーザ名をオーナーとするセル作成

```
curl localhost:8080/dc1-core/__ctl/Cell -X POST -v -k \
-H "Authorization: Bearer token" \
-H "X-Dc-Unit-User: https://demo.personium.io/adm#pds" \
-d '{"Name":"cell1"}'
```


https://demo.personium.io/adm#pds というユニットユーザ名をオーナーとするセル一覧を取得

```
curl localhost:8080/dc1-core/__ctl/Cell -X GET -v -k \
-H "Authorization: Bearer token" \
-H "X-Dc-Unit-User: https://demo.personium.io/adm#pds" 
```

## ユニットユーザトークン（Unit User Token (UUT)）

UUTは以下の情報をつめたSAML Assertionに基づくOAuth2のBearerトークンである。

|IssueInstant|認証した時刻|
|:--|:--|
|issuer|ユニットが認めたURL。dc-config(-default).propertiesの「io.personium.core.unitUser.issuers=」に認める任意のURLを記述|
|Subject\NameID|	ユニットユーザ名。任意の文字列。|
|audience|ユニットルートURL|
|attribute|Unit User Role|

このようなトークンを発行されたアクセス主体をユニットユーザとよび、このようなSAMLアサーションを発行する認証プロセスをユニットユーザ認証と呼ぶ。ユニットユーザ認証はDC1仕様の範囲外とし、参照実装にもこの機能は含めない。

これはサービス・プロバイダが既に持っている顧客管理システムがUUTの発行主体となることを想定しているためである。

(poc-sample-portalプロジェクトとしてUUT発行システムのサンプル実装を提供する。)

ただし、セルでのAccount認証でdc_targetにユニットのルートURLを与えることで発行されるトランスセルトークンは、UUTの要件を満たしており、ユニットの設定に特定のセルのURLを含めることでそのセルはUUT発行者となりうる。

* 例
* セルでUUTを発行する場合
* dc-config-default.propertiesの`io.personium.core.unitUser.issuers=https://demo.personium.io/testCell/`を設定

```shell
curl https://demo.personium.io/testCell/__auth -X GET -v -k \
-d 'grant_type=password&username=user&password=pass&dc_target=https://demo.personium.io/'
```
io.personium.core.unitUser.issuers は複数URL設定可能

### ユニットユーザロール（Unit User Role）

dc1-coreはユニットユーザのロールとして以下を認識する。Token内でその他のロールが付与されていたとしてもこれを認識はしない。（無視する）

|{issuerUrl}/\_\_role/\_\_/unitAdmin|ユニット管理者|
|:--|:--|

```
https://demo.personium.io/testCell1/__role/__/unitAdmin
```


このロールが付与されている場合、マスタートークン同様にそのユニットに対するあらゆる処理が許可されるのがユニット管理者ロールである。
V0では各種ユニット管理業務にマスタートークンが乱用されたが、このような運用はセキュリティ上望ましくない。
各種ユニット管理業務は、このロールのトークンを用いてAPI呼び出しを行うべきである。


## ユニットローカルユニットユーザトークン（Unit Local Unit User Token (ULUUT)）

ULUUTは以下のような情報をつめた暗号化した（Personiumローカルトークンと同様）トークンである。
このトークンはセルのオーナーとしての操作をするため、昇格をした時に発行されるトークンであり、昇格した場合トークンのユニットユーザ名はセルのオーナーの値になる。
この際、セルのオーナーが未設定であれば昇格は失敗し401エラーになる。

|issuerAt|認証した時刻|
|:--|:--|
|expires_in|有効な秒数|
|Unit User Name|ユニットユーザ名|
|Issuer|ユニットのホスト名。Hostヘッダ（マルチドメイン対応前）、X-Unit-Hostヘッダ（マルチドメイン対応後）|

※V1ではセルオーナーへの昇格時にユニットユーザロールの付与は行わないため本トークンにはロール情報を格納しない。
※暗号化のイニシャルベクタ（IV）はHostヘッダの値（マルチドメイン対応前）、X-Unit-Hostヘッダの値（マルチドメイン対応後）

なお、ユニットローカルユーザトークンの払い出しを行えるのは以下の条件を満たす認証を実施した場合である。

* ULUUT発行候補のアカウントが属するセルに対してPROPPATCHで設定を行う。
* セルへのPROPPATCHはオーナーのみ実行可能
* 上記アカウントに対して認証(パスワード認証、自分リフレッシュ認証が可能、トランスセル認証、他人リフレッシュ認証の場合は401エラー)を実施。その際、「dc_owner=true」クエリを送信する。
* dc_owner=true を指定した場合 dc_target クエリは無視する。（トランスセルトークンよりULUUT発行が優先される）
* ULUUT発行候補ではないアカウントへ認証が行われた場合は４０１とする。

例：ULUUT発行許可設定

```
curl http://localhost:8080/dc1-core/cell -X PROPPATCH -v -k \
-H "Authorization: Bearer token" \
-H "X-Dc-Unit-User: username" \
-d '<?xml version="1.0" encoding="utf-8" ?>
<D:propertyupdate xmlns:D="DAV:" xmlns:dc="urn:x-dc1:xmlns"><D:set><D:prop><dc:ownerRepresentativeAccounts><dc:account>engine</dc:account><dc:account>muto</dc:account></dc:ownerRepresentativeAccounts></D:prop></D:set></D:propertyupdate>'
```

ULUUT認証
```
curl localhost:8080/dc1-core/cell1/__auth -X POST -v -k \
-d 'grant_type=password&username=engine&password=pass&dc_owner=true'
```