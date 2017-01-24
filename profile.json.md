profile.jsonファイルはPDSの公開プロフィール情報を配置するためのJSONファイルです。

このファイルを置かないでPDSを運用することもできます。また、PersoniumのPDS(Cell)のAPI振舞としてこのファイルを特別に扱うということはありません。しかし、PersoniumのCellの相互接続運用のために、Personiumプロジェクトでは以下形式のjsonファイルをメインボックスの直下に配置し、これを匿名アクセス(Authorizationヘッダなしアクセス)可能することを推奨しています。


~~~
{
  "DisplayName": "John Doe",
  "Description": "Senior Director, Personium Project",
  "Image": "https://demo.personium.io/john.doe/__/profile.jpg"
}
~~~
