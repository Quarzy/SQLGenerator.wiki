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


