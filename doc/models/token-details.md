
# Token Details

*This model accepts additional fields of type Object.*

## Structure

`TokenDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `symbol` | `String` | Required | Token symbol identifier |
| `lanes` | `Hash[String, Object]` | Required | Available token lanes: source chain to array of destination chains |
| `chains` | [`Array[TokenChainInfo]`](../../doc/models/token-chain-info.md) | Required | Detailed information about the token on each chain |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_details = TokenDetails.new(
  symbol: 'symbol0',
  lanes: {
    'key0' => JSON.parse('{"key1":"val1","key2":"val2"}'),
    'key1' => JSON.parse('{"key1":"val1","key2":"val2"}'),
    'key2' => JSON.parse('{"key1":"val1","key2":"val2"}')
  },
  chains: [
    TokenChainInfo.new(
      chain_id: 246,
      chain_name: 'chainName0',
      token_address: 'tokenAddress0',
      decimals: 18,
      pool_type: PoolType::LOCKRELEASE,
      pool_address: 'poolAddress8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

