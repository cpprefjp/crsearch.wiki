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
|namespace|`Array<String>`|[`"lang"`]|グループ化のための名前（左結合）|
|path_prefixes|`Array<String>`|[`"lang"`, `"cpp14"`]|`CRSearch::base_url` に後続するパスプレフィックス（左結合）|
|indexes|`Array<Index>`|（省略）|インデックスデータ|
|_(optional)_ version|`String`|`"14"`|対応するC++のバージョン（後述）|

### ユニーク性

- 2つ以上の **Namespace** オブジェクトの `namespace` が同じ場合、 `version` によってタグ付けされることが期待できる。
- `namespace` と `version` が両方とも同じオブジェクトが、同一 **CRSearch** オブジェクト内に複数存在してはならない。

### `namespace` における予約済み文字

- `/`

### `version` と C++XX の対応

- ISO/IEC 規格が発効する前は `"1z"` のような文字列
- その後は `"17"` のような文字列

---

## IndexID

|Key|Type|Example|Description|
|---|---|---|---|
|type|`String`|（右のいずれか）|`"header"` / `"class"` / `"function"` / `"mem_fun"` / `"macro"` / `"enum"` / `"variable"`/ `"type-alias"` / `"article"`|
|key|`Array<String>`|[`"unordered_map"`, `"operator[]"`]|`type`に応じたユニークインデックス（左結合）|

### ユニーク性

- `key` が文字列レベルでユニークであれば、同じ `type` についてユニークとなる。

### `key` における予約済み文字

|どの `type` ?| `key` における予約済み文字|
|---|---|
|`header`|`"`, `<`, `>`|
|`class`|`:`|
|`function`|`:`|
|`mem_fun`|`:`|
|`macro`|`:`|
|`enum`|`:`|
|`variable`|`:`|
|`type-alias`|`:`|

### 識別子の曖昧性の無保証

いずれの `type` についても、以下のバリエーションは考慮しない。

- テンプレート
- 同一関数名の別シグネチャ
- オーバーロード

---

## Index

|Key|Type|Example|Description|
|---|---|---|---|
|id|`IndexID`|（省略）|ユニークなID|
|_(optional)_ cpp_namespace|`Array<String>`|[`"std"`, `"experimental"`]|対象が存在するC++の名前空間。省略した場合の挙動は実装依存|
|_(optional)_ page_id|`String`|（省略）|絶対URLの自動生成で使われるページID（後述）|
|_(maybe-optional)_ related_to|`Array<IndexID>`|（省略）|自分自身を「検索結果の関連」として表示する対象（後述）|

### ユニーク性

- 全ての **Index** オブジェクトは、同じ **Namespace** 内でユニークでなければならない。
- **Index** オブジェクトのユニーク性は、 `id` のユニーク性に準じる。

### `related_to` の扱い

`related_to` は、以下の場合を除いて _optional_ である。

- `id.type` == `"type-alias"`

### 絶対URLの自動生成

crsearch は `IndexID::type` と `IndexID::key` に応じて絶対URLを自動生成する。

```
${CRSearch::base_url}/${path-join(Namespace::path_prefixes)}/${implementation-defined}.html
```

この挙動が好ましくない場合は、 `Index::page_id` を指定することでオーバーライドできる。

```
${CRSearch::base_url}/${path-join(Namespace::path_prefixes)}/${Index::page_id}.html
```
