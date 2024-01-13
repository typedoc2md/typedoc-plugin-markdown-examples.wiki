Service for managing shipping records.

## Constructors

### new ShippingService()

> **new ShippingService**(): [`ShippingService`](../wiki/shipping.Class.ShippingService)

#### Returns

[`ShippingService`](../wiki/shipping.Class.ShippingService)

## Properties

### shipments

> **`private`** **shipments**: [`ShippingRecord`](../wiki/shipping.Interface.ShippingRecord)[] = `[]`

#### Source

[shipping.ts:23](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/302df0c/examples/core/src/shipping.ts#L23)

## Methods

### getAllShipments()

> **getAllShipments**(): [`ShippingRecord`](../wiki/shipping.Interface.ShippingRecord)[]

Get all shipping records.

#### Returns

[`ShippingRecord`](../wiki/shipping.Interface.ShippingRecord)[]

An array of all shipping records.

#### Source

[shipping.ts:39](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/302df0c/examples/core/src/shipping.ts#L39)

***

### shipOrder()

> **shipOrder**(`shipment`): [`ShippingRecord`](../wiki/shipping.Interface.ShippingRecord)

Ship an order.

#### Parameters

• **shipment**: [`ShippingRecord`](../wiki/shipping.Interface.ShippingRecord)

The shipment record.

#### Returns

[`ShippingRecord`](../wiki/shipping.Interface.ShippingRecord)

The shipped record.

#### Source

[shipping.ts:30](https://github.com/tgreyuk/typedoc-plugin-markdown-examples/blob/302df0c/examples/core/src/shipping.ts#L30)

***

Generated using [typedoc-plugin-markdown](https://www.npmjs.com/package/typedoc-plugin-markdown) and [TypeDoc](https://typedoc.org/)
