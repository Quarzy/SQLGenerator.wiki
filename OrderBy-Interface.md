# Named OrderBy Interface
メソッドの呼び出し順でORDER BY句を生成するためのインターフェイス。

| return type | method name | parameters |
|:-|:-|:-|
|`(this)`|`[CNC]`|`-`|

※ `[CNC]` Camel Case Column Name

# Numbered OrderBy Interface
ORDER BY句の生成順を数値で指定するためのインターフェイス。

| return type | method name | parameters |
|:-|:-|:-|
|`(this)`|`set[CNPa]`|`int`|
|`(this)`|`clear[CNPa]`|`-`|
|`int`|`nextNumber`|`-`|

※ `[CNPa]` Pascal Case Column Name<br>

# OrderBy Interface
`Named Order Interface` と `Numbered Order Interface` を継承したインターフェイス。
