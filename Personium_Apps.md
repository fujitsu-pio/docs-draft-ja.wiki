# Personium App  
## Overview  
Personium interface is basically REST API based and does not provide any GUI tools.  However, it is better to provide GUI tools to end-users.  

Personium Project has implemented several sample GUI tools to demonstrate the functions of Personium. App developers are free to modify the published sample GUI tools.  

However, Personium App developer should note that other Personium App developers are involved in this open ecosystem. Therefore, it is inevitable that all of us should follow certain basic developer guidelines (Likewise for any other OSS communities).  

![Diagram](https://github.com/personium/Hands-on-Demo/blob/master/doc/app_overview.png)  

## Video Demonstrations  
1. Data Synchronization  
[![Data Synchronization](https://i.ytimg.com/vi/gv0p2jfn2kw/2.jpg?time=1514274465341)](https://youtu.be/gv0p2jfn2kw)  

1. Data ACL Management  
[![Data ACL Management](https://i.ytimg.com/vi/indyfGp4KJQ/2.jpg?time=1514274599855)](https://youtu.be/indyfGp4KJQ)  

## Types of Personium App  
In Personium, App is categorized according to the level of permission of APIs the App can use. There are basically 3 types of Apps. For details on how APIs are categorized, please refer to the [Personium Concepts](../user_guide/001_Personium_Concepts.md).  

1. [General Apps](#1-general-apps)
1. [Cell Management Clients](#2-cell-management-clients)
1. [Unit Management Clients](#3-unit-management-clients)

In the following sections, definitions and deployment procedures for the above GUI types will be explained.  

### 1. General Apps  
General App is a Box level GUI that can perform operation on data contained in a dedicated Box which is only accessible to the corresponding App.  

App developer designs what kind of data (files, DB, etc.) must be installed onto the user's Cell to provide services on the Personium Platform.  
Most App developers implements Apps in this category.  

#### Merits  
Both App users and developers can benefit from this arrangement.  

* **App user (data subject)**  
    * All data is contained in the App user's PDS (Personium Cell) while a variety of services can be used.  
    * The user can reduce the risk of information leakage by customizing the access control configurations of the data provided to the service provider.  

* **App developer (service provider)**  
    * Since data management and access control are already performed by the App user, the App developer only need to provide minimal data management on the service side.  
    * The App developer can ask for permission to access data which is created by other Apps.  
    > An easy way to conduct marketing research or survey.

##### Examples  
All source codes are available on GitHub.  

* [Minimal App](https://github.com/personium/template-app-cell) - Personium's Hello World App  
* [MyBoard](https://github.com/fujitsu-pio/myboard-app) - Provide data access control using Role only  
	* Demo available on YouTube  
	[![MyBoard on YouTube](https://i.ytimg.com/vi/X_djQih94tU/1.jpg)](https://youtu.be/X_djQih94tU)  
* [Calorie Smile Sync](https://github.com/fujitsu-pio/calorie-smile-app) - Synchronize data from another Web service and provide data access control using Relation and Role  
* [Personal Data Brokering (Wakaba Municipal Information Bank)](https://github.com/fujitsu-pio/wakaba-user-app)  
etc  

##### Folder structure  
The following is the folder structure of the simplest App. [Calorie Smile Sync](https://github.com/fujitsu-pio/calorie-smile-app) has a more complicated bar folder.  

We will explain the basic rules and recommendations in this section.  

    │  launch.json
    │  profile.json
    │  relations.json
    │  roles.json
    │  
    ├─bar
    │  └─00_meta
    │          00_manifest.json
    │          90_rootprops.xml
    │          
    ├─doc
    │      
    ├─icon
    │      
    ├─locales
    │  ├─en
    │  │      profile.json
    │  │      
    │  └─ja
    │          profile.json
    │          
    └─src
        └─html
            │  app.html
            │  
            ├─css
            │      common.css
            │      
            ├─Engine
            │      getAppAuthToken.js
            │      
            ├─img
            │      github.png
            │      
            ├─js
            │      app.js
            │      common.js
            │      common_personium.js
            │      
            └─locales
                ├─en
                │      common.json
                │      glossary.json
                │      
                └─ja
                        common.json
                        glossary.json

GitHubで公開している各種アプリのアプリリソースは、フォルダ構成は一定のルールで格納されており、このアプリリソースをPersoniumのCell（**アプリCell**）にデプロイすることで、ユーザーがインストールし、利用することが可能となる。<br>
> アプリCellは通常の「人」に対応しない、「アプリ」というオブジェクトに対応する特殊なCellの一つである。

以下にGitHubで公開しているアプリリソースの構造と、デプロイ方法をまとめる。<br>

|#|フォルダ、ファイル|用途|
|:--|:-------|:---|
|1|bar     |各ユーザーの[box内にデータ構造を展開するarchiveファイル](../user_guide/006_Box_install.md)のソース。.bar形式にZip圧縮してデプロイする（[barファイル詳細](https://github.com/personium/api-references/blob/master/api/en/301_Bar_File.md)）|
|2|icon    |Homeアプリ内で表示されるicon|
|3|launch.json|アプリの起動URIを記述したドキュメント。URLスキームをカスタムすることにより、ネイティブアプリを起動することが可能となる予定|
|4||アプリのDefaultファイル|
||profile.json|アプリのDefault言語アプリの概要を記載したドキュメント。インストール画面で表示|
||relations.json|アプリで定義したRelationの表示名・説明・アイコン（Default言語向け）を記載したドキュメント。<br>Relationを定義していないの場合、[JSONファイルに空のHash](https://github.com/personium/template-app-cell/blob/master/relations.json)を記載して置いてください。|
||roles.json|アプリで定義したRoleの表示名・説明・アイコン（Default言語向け）を記載したドキュメント。<br>Roleを定義していないの場合、[JSONファイルに空のHash](https://github.com/personium/template-app-cell/blob/master/roles.json)を記載して置いてください。|
|5||アプリの多言語対応向けファイル|
||locales/en/*.json|英語版のファイル|
| |locales/ja/*.json|日本語版のファイル|
|6|src/android|Androidアプリソース。|
|7|src/html|一般もしくはMobile browser向けアプリソース。直接アクセスする|
|8|src/ios|iOSアプリソース。|

##### Schema認証（アプリ認証）

Personiumのアプリエコシステムにおいて、PDSに対する不正なフィッシングアプリからの防衛のため、アプリが定義するBoxにはSchema認証を有効にしなければならない。<br>
Schema認証とは、リソースにアクセスする主体が、個人のCell認証に加えて、サービサーが管理するアプリCellによって認証する枠組みであり、詳細に関しては[ここ](https://personium.github.io/ja/app-developer/schema_auth.html)を参照されたい。<br>
開発作業者が、デバッグ等で一般アプリをHomeアプリから起動しない場合、Box内にアクセスするためにはSchema認証後トークンを別途取得する必要がある。

> 補足:
> 今後、このSchema認証においては、URLハッシュなどを用いて複数Schemaを定義することを可能とする予定である。


### 2. Cell Management Clients  

Cell管理クライアントは、Cellの所有者であるユーザーがCellの管理権限相当の操作を行うためのGUIのことを指す。
Cellの管理権限相当の操作はCellレベルAPIで
詳細は[ここ](https://personium.github.io/ja/user_guide/001_Personium_Concepts.html)を参照。

#### 機能
 Cell管理クライアントはおおまかに以下の機能を有しています。

1. Cell管理権限（root）によるデータ全体管理
1. AccountやRoleなどのCell制御オブジェクトや、ユーザープロフィールの登録・変更
1. 他Cellとの関係登録、メッセージによる登録依頼 (いわゆる友達登録のようなもの)
1. 関係登録後、アクセス許可された他Cell内データの参照
1. アプリに紐づくBox(データ構造）のインストール
1. アプリの起動（ランチャー）

また以下の機能は計画中です
1. アプリ利用データ権限管理、BOXアンインストール
1. Boxに紐づかないメッセージの送受信
1. Cell内データのエクスプローラ
1. ネイティブアプリ実装
1. QRコード、NFC等によるCell URLの入力不要化
1. ユーザー定義Eventの設定、発火ログの閲覧 

#### サンプル実装

 [Homeアプリ](http://personium.io/demo/home-app/box-resources/ja/login.html?mode=global)

#### デプロイ方法

サンプルHomeアプリの関しては、現状の実装においては特別なCellに置く必要は無く、一般的なWebサーバにデプロイすることで使用可能である。
その場合は、URLクエリにてmode=globalを設定し、続いてtarget=[CellURL]を指定することで、ログイン対象Cellを指定することができる。
また、PersoniumのWebDAVコレクション内に配備し、疑似Webサーバとしてアプリをデプロイする場合は、mode=localを指定することで、そのCellの特化した形で利用可能である（ローカルモード）。

### How HomeApp Launches Personium App  
#### launch.json  
> TBD

#### How to get schema authenticated token  
Please refer to [Schema authentication](schema_auth.md).  

### 3. Unit Management Clients  
Unit management clients are Unit level management tools that helps you manage Personium cell(s).

1. [Unit/Cell Manager](https://github.com/personium/app-uc-unit-manager)  
[![Unit/Cell Manager YouTube](https://i.ytimg.com/vi/d1_pET0M-YA/1.jpg?time=1514263611186)](https://youtu.be/d1_pET0M-YA)  
1. [Cell Creator Wizard](https://github.com/personium/app-uc-cell-creator-wizard)  
[![Cell Creator Wizard YouTube](https://i.ytimg.com/vi/M4cYLFYRyEk/1.jpg)](https://youtu.be/M4cYLFYRyEk)  
1. [PCUI](https://github.com/personium/pcui)  

The above management tools require a special token (issued by the corresponding UnitAdmin Cell) which possesses Unit management permission. Therefore, the following information is required during user authentication.  

1. Personium Unit URL  
1. UnitAdmin Cell name (Specified in the Personium Unit's UnitConfig file)  
1. UnitAdmin account name  
1. UnitAdmin account password  


#### How to deploy  
Please check out each repository's "How to deploy" procedures for details.  
Similar to HomeApp, Unit/Cell Manager can also be deployed on a normal Web server instead of a Personium Cell.  
> We are also considering to build our next version of management tool in [Electron](https://electronjs.org/).  
