# OpeLa コンパイラの内部設計

[OpeLa メインページ](./uchan-OpeLa)

以下は V1 の設計です。V2 ではデータ構造が変わるかもしれません。

## Type 構造体の仕様

直感的に分かるように、具体例により仕様を記述します。

### 配列型 kArray

配列型（kind: kArray）は、base に要素の型、num に要素数が設定される。

[[images/opela_type_spec_kArray.png]]

### 関数型 kFunc

関数型（kind: kFunc）は、next に引数型のリストの先頭要素、base に戻り値型が設定される。
引数型リストの最後には可変長引数を表す kVParam が来得る。

[[images/opela_type_spec_kFunc.png]]

### 構造体型 kStruct

構造体型（kind: kStruct）は、next にフィールド型のリストの先頭要素が設定される。
フィールド型は name にフィールド名が設定される。

[[images/opela_type_spec_kStruct.png]]
