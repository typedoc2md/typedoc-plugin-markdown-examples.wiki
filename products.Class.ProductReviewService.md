[github-wiki-example](../wiki/Home) / [products](../wiki/products) / ProductReviewService

# Class: ProductReviewService

Service for managing product reviews.

## Constructors

### new ProductReviewService()

> **new ProductReviewService**(): [`ProductReviewService`](../wiki/products.Class.ProductReviewService)

#### Returns

[`ProductReviewService`](../wiki/products.Class.ProductReviewService)

## Properties

### reviews

> **`private`** **reviews**: [`ProductReview`](../wiki/products.Interface.ProductReview)[] = `[]`

#### Source

[products.ts:130](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L130)

## Methods

### addProductReview()

> **addProductReview**(`review`): [`ProductReview`](../wiki/products.Interface.ProductReview)

Add a new product review.

#### Parameters

• **review**: [`ProductReview`](../wiki/products.Interface.ProductReview)

The product review to be added.

#### Returns

[`ProductReview`](../wiki/products.Interface.ProductReview)

The added product review.

#### Source

[products.ts:137](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L137)

***

### getAverageRating()

> **getAverageRating**(`productId`): `number`

Get the average rating for a specific product.

#### Parameters

• **productId**: `string`

The ID of the product.

#### Returns

`number`

The average rating for the specified product.

#### Source

[products.ts:156](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L156)

***

### getProductReviews()

> **getProductReviews**(`productId`): [`ProductReview`](../wiki/products.Interface.ProductReview)[]

Get all product reviews for a specific product.

#### Parameters

• **productId**: `string`

The ID of the product.

#### Returns

[`ProductReview`](../wiki/products.Interface.ProductReview)[]

An array of product reviews for the specified product.

#### Source

[products.ts:147](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/f82eda7/examples/core/src/products.ts#L147)

***

Generated using [TypeDoc](https://typedoc.org) and [typedoc-plugin-markdown](https://typedoc-plugin-markdown.org).
