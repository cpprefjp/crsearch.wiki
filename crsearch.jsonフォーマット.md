## 自分のサービスを crsearch に対応させるには

1. サーバのルートに `crsearch.json` という名前でデータベースファイルを置く
2. `crsearch.js` を使っているホストに自分のサーバを追加してもらうように要請する

---

## `crsearch.json` (v1)

`crsearch.json` のルートオブジェクトは `CRSearch` 型である。

## `CRSearch`

|Key|Type|Example|Description|
|---|---|---|---|
|base_url|`String`|`"https://cpprefjp.github.io"`|ベースURL（末尾スラッシュ無し）|
|provider_id|`String`|`"cpprefjp"`|crsearchデータベースのプロバイダID|
|namespaces|`Array<Namespace>`|（省略）|コンテンツ|

## `Namespace`

|Key|Type|Example|Description|
|---|---|---|---|
|namespace|`Array<String>`|[`"reference"`]|グループ化のための名前（左結合）|
|path_prefix|`String`|`"/reference"`|`CRSearch::base_url` に後続するパスプレフィックス|
|_(optional)_ version|`String`|`"C++14"`|同一 `Namespace` 間でユニークなバージョン文字列|
|indexes|`Array<Index>`|（省略）|インデックスデータ|

### ユニーク性

- 2つ以上の `Namespace` オブジェクトの `namespace` が同じ場合、 `version` によってタグ付けされることが期待できる。
- `namespace` と `version` が両方とも同じオブジェクトが、同一 `CRSearch` オブジェクト内に複数存在してはならない。

### `namespace` における予約済み文字

- `/`

## `Index`

|Key|Type|Example|Description|
|---|---|---|---|
|type|`String`|（右のいずれか）|`"class"` / `"function"` / `"mem_fun"` / `"macro"` / `"header"` / `"article"`|
|key|`Array<String>`|[`"unordered_map"`, `"operator[]"`]|`type`に応じた左結合のユニークインデックス。どのように解釈されるかは実装依存である。文字列レベルでユニークであれば良い。|
|target|`String`|`"/reference/unordered_map/unordered_map/op_at"`|インデックスが示す実体への相対パス|
|_(optional)_ is_experimental|`Bool`|`false`|対象が `std::experimental` 名前空間に入っているかどうか|

### ユニーク性

- 全ての `Index` オブジェクトは、同じ `Namespace` 内でユニークでなければならない。
- 文字列レベルで結合された `key` が文字列レベルでユニークであれば、同じ `type` について `Index` はユニークとなる。

### `type` による `key` の予約済み文字

|どの `type` ?| `key` における予約済文字|
|---|---|
|`class`|`:`|
|`function`|`:`|
|`mem_fun`|`:`|
|`macro`|`:`|
|`header`|`"`, `<`, `>`|

### 識別子の曖昧性の無保証

いずれの `type` においても、以下のバリエーションは考慮しない。

- テンプレート
- 同一関数名の別シグネチャ
- オーバーロード
