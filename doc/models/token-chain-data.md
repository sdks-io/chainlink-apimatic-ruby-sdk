
# Token Chain Data

*This model accepts additional fields of type Object.*

## Structure

`TokenChainData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | Integer \| String | Required | This is a container for one-of cases. |
| `chain_name` | `String` | Required | Human-readable name of the chain |
| `token_address` | `String` | Required | Token contract address on this chain |
| `decimals` | `Integer` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `pool_type` | [`PoolType`](../../doc/models/pool-type.md) | Required | Type of pool for this token |
| `pool_address` | `String` | Required | Token pool contract address (if applicable) |
| `name` | `String` | Optional | Name of the token |
| `symbol` | `String` | Optional | Symbol of the token |
| `destinations` | `Array[String]` | Optional | Destination chains this token can be sent to |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_chain_data = TokenChainData.new(
  chain_id: 38,
  chain_name: 'chainName2',
  token_address: 'tokenAddress8',
  decimals: 18,
  pool_type: PoolType::LOCKRELEASE,
  pool_address: 'poolAddress0',
  name: 'name8',
  symbol: 'symbol0',
  destinations: [
    'destinations8',
    'destinations9'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

