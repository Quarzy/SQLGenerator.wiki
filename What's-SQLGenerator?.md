# SQLGenerator

## Purpose
使用者は、定義時以外一切の文字列を使用することなく、オブジェクトとメソッドの組み合わせだけで、SQL文字列とパラメータ配列(=JDBCの引数)を得ることができる。<br>
Spring Frameworkのコンポーネントとして実装する。<br>
<br>
まずはPostgreSQL特化として実装を進める。

## 設計

### SqlAndParametersクラス/インターフェイス

SQL文字列とパラメータ配列を保持するクラス/インターフェイス。

| return type | method name | parameters |
|:--|:--|:--|
|`String`|`getSql`|-|
|`Object[]`|`getParameters`|-|

### ToSqlAndParametersインターフェイス

`SqlAndParameters` クラス/インターフェイスに変換するインターフェイス。

| return type | method name | parameters |
|:--|:--|:--|
|`SqlAndParameters`|`toSqlAndParameters`|-|

### SingleColumnSqlAndParametersクラス/インターフェイス
※どうやって単一カラムを保証するか


