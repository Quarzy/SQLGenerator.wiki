# TableGenerateComponent Interface
Tableインターフェイスのインスタンスを生成し返却するコンポーネント。<br>
同一リクエスト内で同一インターフェイスで複数回呼び出されても毎回異なるインスタンスを返却する。

| return type | method name | parameters |
|:--|:--|:--|
|`T`|`invoke`|`Class<T>`|

# BasicTableGenerateComponent Class
TableGenerateComponentインターフェイスを実装する基本クラス。<br>
Tableインターフェイスと実装クラスのマップをキャッシュとして保持する。<br>
継承可能なように定義されている。

| return type | method name | parameters | description |
|:--|:--|:--|:--|
|`-`|`<constructor>`|`String`|Tableインターフェイスの実装クラスが格納されたパッケージ名を引数とする|