# Where Interface
メソッドごとにシンプルな条件を生成しそれをANDで結合する。<br>
また自動的にインデックスに最適化する。<br>
メソッドはメソッドチェーンに対応している。

| return type | method name | parameters |
|:--|:--|:--|
|`(this)`|`[CNC]`|`Consumer<WhereColumn<[CT]>`|

※ `[CNC]` Column Name Camel Case<br>
※ `[CT]` Column Type<br>

※※ `[CT]` はOptionalとしたほうがいいか？<br>
※※ `SqlAndParamters` を引数にすると単一カラムの制限ができない

# WhereBuilder Interface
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

# WhereColumn Interface
`Where` `WhereBuilder` インターフェイスの各カラム。

| return type | method name | parameters | parsed |
|:--|:--|:--|:--|
|`(this)`|`setEquals`|`[CT]`| `[CNPr] = ?` |
|`(this)`|`setEquals`|`SqlAndParameters`| `[CNPr] = ([SQL])` |
|`(this)`|`setEquals`|`ToSqlAndParameters`| `[CNPr] = ([SQL])` |
|`(this)`|`setNotEquals`|`[CT]`| `[CNPr] != ?` |
|`(this)`|`setNotEquals`|`SqlAndParameters`| `[CNPr] != ([SQL])` |
|`(this)`|`setNotEquals`|`ToSqlAndParameters`| `[CNPr] != ([SQL])` |
|`(this)`|`setGreaterThan`|`[CT]`| `[CNPr] > ?` |
|`(this)`|`setGreaterThan`|`SqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`setGreaterThan`|`ToSqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`setGt`|`[CT]`| `[CNPr] > ?` |
|`(this)`|`setGt`|`SqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`setGt`|`ToSqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`setGreaterThanOrEquals`|`[CT]`| `[CNPr] >= ?` |
|`(this)`|`setGreaterThanOrEquals`|`SqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`setGreaterThanOrEquals`|`ToSqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`setGe`|`[CT]`| `[CNPr] >= ?` |
|`(this)`|`setGe`|`SqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`setGe`|`ToSqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`setLessThan`|`[CT]`| `[CNPr] < ?` |
|`(this)`|`setLessThan`|`SqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`setLessThan`|`ToSqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`setLt`|`[CT]`| `[CNPr] < ?` |
|`(this)`|`setLt`|`SqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`setLt`|`ToSqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`setLessThanOrEquals`|`[CT]`| `[CNPr] <= ?` |
|`(this)`|`setLessThanOrEquals`|`SqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`setLessThanOrEquals`|`ToSqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`setLe`|`[CT]`| `[CNPr] <= ?` |
|`(this)`|`setLe`|`SqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`setLe`|`ToSqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`setIsNull`|`Boolean`| `[CNPr] IS NULL` or `[CNPr] IS NOT NULL` |
|`(this)`|`setIn`|`Collection<[CT]>`| `[CNPr] IN (?, ?, ...)` |
|`(this)`|`setIn`|`SqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`setIn`|`ToSqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`setNotIn`|`Collection<[CT]>`| `[CNPr] NOT IN (?, ?, ...)` |
|`(this)`|`setNotIn`|`SqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`setNotIn`|`ToSqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`setLike`|`String`| `[CNPr] LIKE ?` |
|`(this)`|`setNotLike`|`String`| `[CNPr] NOT LIKE ?` |
|`(this)`|`and`|| `AND` |
|`(this)`|`or`|| `OR` |


※ `[CNC]` Column Name Camel Case<br>
※ `[CT]` Column Type<br>
※ `[CNPr]` Primitive Column Name<br>

※ `set` は要らないか？