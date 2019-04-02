# Table Interface
テーブルごとに定義するインターフェイス。<br>
ToSqlAndParametersインターフェイスを継承する。

| return type | method name | parameters |
|:--|:--|:--|
|`(this)`|`columns`|`Consumer<Columns>`|
|`(this)`|`where`|`Consumer<Where>`|
|`(this)`|`orderBy`|`Consumer<OrderBy>`|
|`(this)`|`limit`|`int`|
|`SqlAndParameters`|`toSqlAndParameters`|`-`|