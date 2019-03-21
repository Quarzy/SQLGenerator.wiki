# Where Interface
メソッドごとにシンプルな条件を生成しそれをANDで結合する。<br>
また自動的にインデックスに最適化する。<br>
メソッドはメソッドチェーンに対応している。

| return type | method name | parameters | parsed |
|:--|:--|:--|:--|
|`(this)`|`set[CNPa]`|`[CT]`| `[CNPr] = ?` |
|`(this)`|`set[CNPa]`|`SqlAndParameters`| `[CNPr] = ([SQL])` |
|`(this)`|`set[CNPa]`|`ToSqlAndParameters`| `[CNPr] = ([SQL])` |
|`(this)`|`set[CNPa]NotEquals`|`[CT]`| `[CNPr] != ?` |
|`(this)`|`set[CNPa]NotEquals`|`SqlAndParameters`| `[CNPr] != ([SQL])` |
|`(this)`|`set[CNPa]NotEquals`|`ToSqlAndParameters`| `[CNPr] != ([SQL])` |
|`(this)`|`set[CNPa]GreaterThan`|`[CT]`| `[CNPr] > ?` |
|`(this)`|`set[CNPa]GreaterThan`|`SqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`set[CNPa]GreaterThan`|`ToSqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`set[CNPa]Gt`|`[CT]`| `[CNPr] > ?` |
|`(this)`|`set[CNPa]Gt`|`SqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`set[CNPa]Gt`|`ToSqlAndParameters`| `[CNPr] > ([SQL])` |
|`(this)`|`set[CNPa]GreaterThanOrEquals`|`[CT]`| `[CNPr] >= ?` |
|`(this)`|`set[CNPa]GreaterThanOrEquals`|`SqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`set[CNPa]GreaterThanOrEquals`|`ToSqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`set[CNPa]Ge`|`[CT]`| `[CNPr] >= ?` |
|`(this)`|`set[CNPa]Ge`|`SqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`set[CNPa]Ge`|`ToSqlAndParameters`| `[CNPr] >= ([SQL])` |
|`(this)`|`set[CNPa]LessThan`|`[CT]`| `[CNPr] < ?` |
|`(this)`|`set[CNPa]LessThan`|`SqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`set[CNPa]LessThan`|`ToSqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`set[CNPa]Lt`|`[CT]`| `[CNPr] < ?` |
|`(this)`|`set[CNPa]Lt`|`SqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`set[CNPa]Lt`|`ToSqlAndParameters`| `[CNPr] < ([SQL])` |
|`(this)`|`set[CNPa]LessThanOrEquals`|`[CT]`| `[CNPr] <= ?` |
|`(this)`|`set[CNPa]LessThanOrEquals`|`SqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`set[CNPa]LessThanOrEquals`|`ToSqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`set[CNPa]Le`|`[CT]`| `[CNPr] <= ?` |
|`(this)`|`set[CNPa]Le`|`SqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`set[CNPa]Le`|`ToSqlAndParameters`| `[CNPr] <= ([SQL])` |
|`(this)`|`set[CNPa]IsNull`|`Boolean`| `[CNPr] IS NULL` or `[CNPr] IS NOT NULL` |
|`(this)`|`set[CNPaS]`|`Collection<[CT]>`| `[CNPr] IN (?, ?, ...)` |
|`(this)`|`set[CNPaS]`|`SqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`set[CNPaS]`|`ToSqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`set[CNPa]In`|`Collection<[CT]>`| `[CNPr] IN (?, ?, ...)` |
|`(this)`|`set[CNPa]In`|`SqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`set[CNPa]In`|`ToSqlAndParameters`| `[CNPr] IN ([SQL])` |
|`(this)`|`set[CNPaS]NotEquals`|`Collection<[CT]>`| `[CNPr] NOT IN (?, ?, ...)` |
|`(this)`|`set[CNPaS]NotEquals`|`SqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`set[CNPaS]NotEquals`|`ToSqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`set[CNPa]NotIn`|`Collection<[CT]>`| `[CNPr] NOT IN (?, ?, ...)` |
|`(this)`|`set[CNPa]NotIn`|`SqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`set[CNPa]NotIn`|`ToSqlAndParameters`| `[CNPr] NOT IN ([SQL])` |
|`(this)`|`set[CNPa]Like`|`String`| `[CNPr] LIKE ?` |
|`(this)`|`set[CNPa]NotLike`|`String`| `[CNPr] NOT LIKE ?` |


※ `[CNPa]` Column Name Pascal Case<br>
※ `[CNPaS]` Plural Column Name Pascal Case<br>
※ `[CT]` Column Type<br>
※ `[CNPr]` Primitive Column Name<br>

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
