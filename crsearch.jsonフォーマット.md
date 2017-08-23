## crsearch.json (v1)

**crsearch.json** のルートオブジェクトは **CRSearch** 型である。

---

## CRSearch

|Key|Type|Example|Description|
|---|---|---|---|
|base_url|`String`|`"https://cpprefjp.github.io"`|ベースURL（末尾スラッシュ無し）|
|database_name|`String`|`"cpprefjp"`|crsearchデータベースの名前|
|namespaces|`Array<Namespace>`|（省略）|コンテンツ|

### ユニーク性

- 保証されない
- **crsearch.js** を使っている検索プロバイダが `CRSearch::database_name` によってタグ付けすることが期待できる

---

## Namespace

|Key|Type|Example|Description|
|---|---|---|---|
|namespace|`Array<String>`|[`"reference"`]|グループ化のための名前（左結合）|
|path_prefix|`String`|`"/reference"`|`CRSearch::base_url` に後続するパスプレフィックス|
|_(optional)_ version|`String`|`"14"`|対応するC++のバージョン|
|indexes|`Array<Index>`|（省略）|インデックスデータ|

### ユニーク性

- 2つ以上の **Namespace** オブジェクトの `namespace` が同じ場合、 `version` によってタグ付けされることが期待できる。
- `namespace` と `version` が両方とも同じオブジェクトが、同一 **CRSearch** オブジェクト内に複数存在してはならない。

### `namespace` における予約済み文字

- `/`

---

## Index

|Key|Type|Example|Description|
|---|---|---|---|
|type|`String`|（右のいずれか）|`"class"` / `"function"` / `"mem_fun"` / `"macro"` / `"header"` / `"article"`|
|key|`Array<String>`|[`"unordered_map"`, `"operator[]"`]|`type`に応じた左結合のユニークインデックス。どのように解釈されるかは実装依存である。文字列レベルでユニークであれば良い。|
|_(optional)_ page_id|`String`|（省略）|相対パスの自動生成で使われるページID|
|_(optional)_ is_experimental|`Bool`|`false`|対象が `std::experimental` 名前空間に入っているかどうか|

### ユニーク性

- 全ての **Index** オブジェクトは、同じ **Namespace** 内でユニークでなければならない。
- `key` が文字列レベルでユニークであれば、同じ `type` についてユニークとなる。


### 相対パスの自動生成

crsearch は `Index::type` と `Index::key` に応じて相対パスを自動生成する。

```
${CRSearch::base_url}/${Namespace::path_prefix}/${implementation-defined}.html
```

この挙動が好ましくない場合は、 `Index::path_id` を指定することでオーバーライドできる。

```
${CRSearch::base_url}/${Namespace::path_prefix}/${Index::page_id}.html
```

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
