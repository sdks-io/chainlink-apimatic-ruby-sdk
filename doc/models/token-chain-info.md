
# Token Chain Info

*This model accepts additional fields of type Object.*

## Structure

`TokenChainInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | Integer \| String | Required | This is a container for one-of cases. |
| `chain_name` | `String` | Required | Human-readable name of the chain |
| `token_address` | `String` | Required | Token contract address on this chain |
| `decimals` | `Integer` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` |
| `pool_type` | [`PoolType`](../../doc/models/pool-type.md) | Required | Type of pool for this token |
| `pool_address` | `String` | Required | Token pool contract address (if applicable) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_chain_info = TokenChainInfo.new(
  chain_id: 244,
  chain_name: 'chainName0',
  token_address: 'tokenAddress0',
  decimals: 18,
  pool_type: PoolType::USDC,
  pool_address: 'poolAddress8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

