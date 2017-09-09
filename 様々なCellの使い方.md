PersoniumのCell は**Personal** Data Store （個人のためのデータストア）としてのみならず、あらゆる人・モノ・組織などのためのデータストアとして利用できる。ここでは様々なCellの使い方について解説する。<br>

* [システムCell](#%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0cell)
 1. Unit Admin Cell
 1. Schema(App) Cell
* [用途別Cell](#%E7%94%A8%E9%80%94%E7%89%B9%E5%8C%96%E5%9E%8B)
 1. 組織Cell
 1. モノCell
 1. 受動的主体(Passive User) Cell

## システムCell
### Unit Admin Cell
Unitの管理権限を持つトークン（Unit User Token）を発行するためのCell

#### 条件
* Personium のConfiguration FileでIssuerとして設定されている
* Unit証明書内のCommon　NameのURLが一致している

### Schema(App) Cell
#### 機能
* Boxのデータ構造（Schema) を決定する主体としてのCellであるためSchema Cellと呼ぶが、多くの場合はアプリケーションソフトウェアのためのデータストアでもあるため、App Cellとも呼ぶ。
* Cell内のアプリケーション毎のデータ領域であるBoxに対応する。
* アプリの共通リソース（HTML・画像ファイルなど）を保持・公開する場所などとして使用することを推奨。
* OAuth2.0 におけるClient認証の枠組みに対応するSchema認証のためのClient Secretを発行する（Client IDはこのCellのURL自体）

#### 条件
* OAuth2.0 におけるClient Secret(TransCell Token)を発行するためのAccount/Passwordが設定、あるいは動的発行が可能
* Homeからアプリを立ち上げる際にToken取得が可能である
* Box SchemaとしてCell のURLが登録されている
* アプリ提供者（サービスオーナー）が管理する

> 将来構想として、必ずしもCellである必要が無いようにSchema認証の枠組みを拡張することを検討している。（その場合、Tokenの検証ができてしまえば、単なる認証機能つきのWebサーバでもSchema認証が可能になる）

## 用途特化型
特別な操作フローを必要としないが、通常のひと1人に紐づく場合とはアクセス権限などの設計上、意識を分けて行う必要があるもの。

### 組織Cell
業務アプリケーションなど組織単位で共通のデータを扱う場合

* 外部Cellが組織Cellであり、そのRole毎にアクセス権限を設定したい場合は、外部ロール（ExtRole）を用いる。

### モノCell
IoT システムである特定の機器から発行されるデータを格納したい場合

### 受動的主体(Passive User) Cell
乳児や高齢者、ペットなど、ITを操作することが難しいデータ主体に対するデータ領域を規定する場合。<br>

