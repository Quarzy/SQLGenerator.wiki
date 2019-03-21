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


### WhereBuilderクラス/インターフェイス
Whereクラス/インターフェイスでは実現できない複雑な条件を生成する場合に使用する。
Whereクラス/インターフェイスとは異なり自動インデックス最適化は行われない。
メソッドはメソッドチェーンに対応している。

| return type | method name | parameters | description |
|:--|:--|:--|:--|
|`(this)`|`and`|`-`| 前後の条件をANDで結合 |
|`(this)`|`or`|`-`| 前後の条件をORで結合 |
|`(this)`|`bracket`|`Consumer<WhereBuilder>`| カッコ |

※※ `and` `or` `bracket` を使用しなければ `Where` として扱うようにできないか<br>

※※ `and` `or` とそれ以外で返却する値を変え `AND AND` のようなパースを防ぐことはできないか<br>
