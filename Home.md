# What's SQLGenerator?

## Purpose
使用者は、定義時以外一切の文字列を使用することなく、オブジェクトとメソッドの組み合わせだけで、SQL文字列とパラメータ配列(=JDBCの引数)を得ることができる。<br>
定義はツールによって自動生成、または実行時に動的に生成される。<br>
Spring Frameworkのコンポーネントとして実装する。<br>
<br>
まずはMySQL特化として実装を進める。
JPA Query対応とするか。

## [SqlAndParameters](/Quarzy/SQLGenerator/wiki/SqlAndParameters-Interface)
各種SQLGeneratorの処理結果。<br>
JDBCやJPAに流し込めるSQL文字列とパラメータ配列を返却する。

## [Table](/Quarzy/SQLGenerator/wiki/Table-Interface)
1テーブルに対するSQL生成インターフェイス。
