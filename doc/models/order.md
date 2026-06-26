
# Order

*This model accepts additional fields of type Object.*

## Structure

`Order`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Integer` | Optional | - |
| `pet_id` | `Integer` | Optional | - |
| `quantity` | `Integer` | Optional | - |
| `ship_date` | `DateTime` | Optional | - |
| `status` | [`OrderStatus`](../../doc/models/order-status.md) | Optional | Order Status |
| `complete` | `TrueClass \| FalseClass` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order = Order.new(
  id: 144,
  pet_id: 184,
  quantity: 100,
  ship_date: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  status: OrderStatus::PLACED,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

