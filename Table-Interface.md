# Table Interface
一つのテーブルに対するSQLとパラメータ配列を[SqlAndParameters](/Quarzy/SQLGenerator/wiki/SqlAndParameters-Interface)のインスタンスとして生成するインターフェイス。<br>
テーブルごとに継承して定義する。<br>
フィールドを保持する想定なので、コンポーネントとしては定義できない。<br>
[ToSqlAndParameters](/Quarzy/SQLGenerator/wiki/ToSqlAndParameters-Interface)インターフェイスを継承する。

| return type | method name | parameters | description | default |
|:--|:--|:--|:--|:--|
|`(this)`|`column`|`Consumer<Column>`|||
|`(this)`|`where`|`Consumer<Where>`||指定無|
|`(this)`|`groupBy`|`Consumer<GroupBy>`||指定無|
|`(this)`|`having`|`Consumer<Having>`||指定無|
|`(this)`|`orderBy`|`Consumer<OrderBy>`||指定無|
|`(this)`|`limit`|`Integer`|`null`の場合指定しない|`null`|
|`(this)`|`offset`|`Integer`|`null`の場合指定しない|`null`|
|`(this)`|`forUpdate`|`boolean`||`false`|
|`SqlAndParameters`|`toSqlAndParameters`|`-`|||
