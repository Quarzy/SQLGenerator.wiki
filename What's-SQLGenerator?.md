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

### Whereクラス/インターフェイス
メソッドごとにシンプルな条件を生成しそれをANDで結合する。<br>
また自動的にインデックスに最適化する。<br>
メソッドはメソッドチェーンに対応している。

| return type | method name | parameters | parsed |
|:--|:--|:--|:--|
|`(this)`|`set[CNPa]`|`[CT]`| `[CNPr] = ?` |
|`(this)`|`set[CNPa]`|`SqlAndParameters`| `[CNPr] = ([SQL])` |
|`(this)`|`set[CNPa]`|`ToSqlAndParameters`| `[CNPr] = ([SQL])` |
|`(this)`|`set[CNPa]NotEquals`|`[CT]`| `[CNPr] != ?` |
|`(this)`|`set[CNPa]GreaterThan`|`[CT]`| `[CNPr] > ?` |
|`(this)`|`set[CNPa]Gt`|`[CT]`| `[CNPr] > ?` |
|`(this)`|`set[CNPa]GreaterThanOrEquals`|`[CT]`| `[CNPr] >= ?` |
|`(this)`|`set[CNPa]Ge`|`[CT]`| `[CNPr] >= ?` |
|`(this)`|`set[CNPa]LessThan`|`[CT]`| `[CNPr] < ?` |
|`(this)`|`set[CNPa]Lt`|`[CT]`| `[CNPr] < ?` |
|`(this)`|`set[CNPa]LessThanOrEquals`|`[CT]`| `[CNPr] <= ?` |
|`(this)`|`set[CNPa]Le`|`[CT]`| `[CNPr] <= ?` |
|`(this)`|`set[CNPa]IsNull`|`Boolean`| `[CNPr] IS NULL` or `[CNPr] IS NOT NULL` |
|`(this)`|`set[CNPaS]`|`Collection<[CT]>`| `[CNPr] IN (?, ?, ...)` |
|`(this)`|`set[CNPaS]`|`SqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`set[CNPa]In`|`Collection<[CT]>`| `[CNPr] IN (?, ?, ...)` |
|`(this)`|`set[CNPa]In`|`SqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`set[CNPaS]NotEquals`|`Collection<[CT]>`| `[CNPr] NOT IN (?, ?, ...)` |
|`(this)`|`set[CNPaS]NotEquals`|`SqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`set[CNPa]NotIn`|`Collection<[CT]>`| `[CNPr] NOT IN (?, ?, ...)` |
|`(this)`|`set[CNPa]NotIn`|`SqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`set[CNPa]Like`|`String`| `[CNPr] LIKE ?` |
|`(this)`|`set[CNPa]NotLike`|`String`| `[CNPr] NOT LIKE ?` |


※ `[CNPa]` Column Name Pascal Case<br>
※ `[CNPaS]` Plural Column Name Pascal Case<br>
※ `[CT]` Column Type<br>
※ `[CNPr]` Primitive Column Name<br>

※※ `[CT]` はOptionalとしたほうがいいか？<br>
※※ `SqlAndParamters` を引数にすると単一カラムの制限ができない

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
