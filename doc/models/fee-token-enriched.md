
# Fee Token Enriched

*This model accepts additional fields of type Object.*

## Structure

`FeeTokenEnriched`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `symbol` | `String` | Required | Token symbol (e.g., LINK, WETH) |
| `name` | `String` | Required | Token name (e.g., Chainlink, Wrapped Ether) |
| `address` | `String` | Required | Token contract address on this chain |
| `decimals` | `Integer` | Required | Number of decimals for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
fee_token_enriched = FeeTokenEnriched.new(
  symbol: 'symbol8',
  name: 'name6',
  address: 'address2',
  decimals: 18,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

