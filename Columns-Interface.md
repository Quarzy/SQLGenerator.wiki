# Columns Interface

| return type | method name | parameters | |
|:--|:--|:--|:--|
|`(this)`|`set[CNPa]`|`boolean`|`true`の場合フェッチ対象(`default true`)|
|`(this)`|`set[CNPa][Func]`|`-`|`[Func]([CN])`|
|`(this)`|`set[Pa]`|`SqlAndParameters`||

## Func
以下の表に記載する関数を除き、パスカルケースをスネークケースに変換する。
Ex.
`setScoreSum` -> `SUM(score)`
グループ化関数のチェックは行われないので、グループ化関数を使用した場合適切にTable::groupByを使用する必要がある。

| name | sql |
|:--|:--|
|`CountDistinct`|`COUNT(DISTINCT [CN])`|
