[github-wiki-example](../wiki/Home) / [products](../wiki/products) / ProductInventory

# Class: ProductInventory

Class representing a product inventory.

## Constructors

### new ProductInventory()

> **new ProductInventory**(): [`ProductInventory`](../wiki/products.Class.ProductInventory)

#### Returns

[`ProductInventory`](../wiki/products.Class.ProductInventory)

## Properties

### products

> **`private`** **products**: [`ProductDetails`](../wiki/products.Interface.ProductDetails)[] = `[]`

#### Source

[products.ts:39](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L39)

## Methods

### addProduct()

> **addProduct**(`product`): [`ProductDetails`](../wiki/products.Interface.ProductDetails)

Add a new product to the inventory.

#### Parameters

• **product**: [`ProductDetails`](../wiki/products.Interface.ProductDetails)

The product to be added.

#### Returns

[`ProductDetails`](../wiki/products.Interface.ProductDetails)

The added product details.

#### Source

[products.ts:46](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L46)

***

### getAllProducts()

> **getAllProducts**(): [`ProductDetails`](../wiki/products.Interface.ProductDetails)[]

Get all products in the inventory.

#### Returns

[`ProductDetails`](../wiki/products.Interface.ProductDetails)[]

An array of all product details.

#### Source

[products.ts:55](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L55)

***

### getProductById()

> **getProductById**(`productId`): `undefined` \| [`ProductDetails`](../wiki/products.Interface.ProductDetails)

Get product details by ID.

#### Parameters

• **productId**: `string`

The ID of the product.

#### Returns

`undefined` \| [`ProductDetails`](../wiki/products.Interface.ProductDetails)

The product details with the specified ID.

#### Source

[products.ts:64](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L64)

***

### getProductsByCategory()

> **getProductsByCategory**(`category`): [`ProductDetails`](../wiki/products.Interface.ProductDetails)[]

Get products by category.

#### Parameters

• **category**: [`ProductCategory`](../wiki/products.Enumeration.ProductCategory)

The product category.

#### Returns

[`ProductDetails`](../wiki/products.Interface.ProductDetails)[]

An array of product details in the specified category.

#### Source

[products.ts:73](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L73)

***

### removeProduct()

> **removeProduct**(`productId`): `undefined` \| [`ProductDetails`](../wiki/products.Interface.ProductDetails)

Remove a product from the inventory.

#### Parameters

• **productId**: `string`

The ID of the product to be removed.

#### Returns

`undefined` \| [`ProductDetails`](../wiki/products.Interface.ProductDetails)

The removed product details.

#### Source

[products.ts:102](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L102)

***

### updateProductDetails()

> **updateProductDetails**(`productId`, `updatedDetails`): `undefined` \| [`ProductDetails`](../wiki/products.Interface.ProductDetails)

Update product details.

#### Parameters

• **productId**: `string`

The ID of the product to be updated.

• **updatedDetails**: [`ProductDetails`](../wiki/products.Interface.ProductDetails)

The updated product details.

#### Returns

`undefined` \| [`ProductDetails`](../wiki/products.Interface.ProductDetails)

The updated product details.

#### Source

[products.ts:83](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L83)

***

Generated using [TypeDoc](https://typedoc.org) and [typedoc-plugin-markdown](https://typedoc-plugin-markdown.org).
