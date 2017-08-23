リポジトリルートに `crsearch.json` という名前でインデックスファイルを置くと、 `crsearch.js` がそのファイルを読みに行く。

## `crsearch.json` (v1)

`crsearch.json` のルートオブジェクトは `Namespace` 型である。

## `Namespace`

|Key|Type|Example|Description|
|---|---|---|---|
|namespace|`Array<String>`|[`"cpprefjp"`, `"article"`]|同一 `crsearch` インスタンス内でユニークな名前|
|version|`String`|`"1.0"`|同一 `Namespace` 間でユニークなバージョン文字列|
|indexes|`Array<Index>`|（省略）|インデックスデータ|

## `Index`

全ての `Index` オブジェクトは、同じ `Namespace` 内でユニークでなければならない。

以下に示す `type` が同じ場合に、文字列レベルで結合された `key` が文字列レベルでユニークであれば、 `Index` はユニークとなる。

|Key|Type|Example|Description|
|---|---|---|---|
|type|`String`|（右のいずれか）|`"class"` / `"function"` / `"mem_fun"` / `"macro"` / `"header"` / `"match_string"`|
|key|`Array<String>`|[`"unordered_map"`, `"operator[]"`]|`type`に応じた左結合のユニークインデックス。どのように解釈されるかは実装依存である。文字列レベルでユニークであれば良い。|
|target|`String`|`"/article/lib/how_to_use_cv"`|インデックスが示す実体。これは多くの場合、ドキュメントルートからの相対パスだが、解釈は実装依存である。|
