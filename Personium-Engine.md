## Overview

Personium Engine は、簡単なサーバサイドロジックを登録しこれを走行させるための仕組みです。ロジック記述言語としては現在のところJavaScriptのみをサポートしています。EngineへのアクセスはBox内に作成した Engine Service Collection (ESC)を介して行います。

1. ESC内の__src/ ディレクトリへのJavaScriptファイル配置
1. ESCへのPROPPATCHメソッド発行でルーティング設定（どのパスでどのロジックを走行させるかという設定）を実施
1. ESCや親ディレクトリへのACLメソッド発行でexec権限を付与

上記3ステップの準備をすることで、指定パスでサーサイドロジックが走行するようになります。

サーバサイドロジックはJSGI仕様に従った関数として定義します。関数内では一般的なJavaScriptロジック記述に加えて、PersoniumのAPI呼出を行うための関数群であるPersonium Engine Library (PEL) をはじめとするいくつかのグローバルオブジェクトが使用可能です。

ユニットの管理者はEngine Extensionをユニットに設定することでPELを拡張することもできます。具体的にはJava言語で特定の方法で書かれたロジックをjarファイルとしてユニットに設定することで、PEL内に新たなJavaScriptクラスを追加して使用可能とすることができます。

## Engine Service Collection


## Personium Engine Library

## Engine Extension




