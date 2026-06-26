
# Token Api Response

*This model accepts additional fields of type Object.*

## Structure

`TokenApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`TokenMetadata`](../../doc/models/token-metadata.md) | Required | - |
| `data` | [`Hash[String, TokenChainData]`](../../doc/models/token-chain-data.md) | Required | Token data indexed by token symbol and then by chain ID/selector |
| `ignored` | [`Array[TokenConfigError]`](../../doc/models/token-config-error.md) | Required | List of tokens that were ignored due to configuration issues |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_api_response = TokenApiResponse.new(
  metadata: TokenMetadata.new(
    environment: Environment::MAINNET,
    timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    request_id: '000009f4-0000-0000-0000-000000000000',
    ignored_token_count: 212,
    valid_token_count: 32,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  data: {
    'key0' => TokenChainData.new(
      chain_id: 242,
      chain_name: 'chainName4',
      token_address: 'tokenAddress4',
      decimals: 16,
      pool_type: PoolType::LOCKRELEASE,
      pool_address: 'poolAddress2',
      name: 'name0',
      symbol: 'symbol2',
      destinations: [
        'destinations8'
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    'key1' => TokenChainData.new(
      chain_id: 242,
      chain_name: 'chainName4',
      token_address: 'tokenAddress4',
      decimals: 16,
      pool_type: PoolType::LOCKRELEASE,
      pool_address: 'poolAddress2',
      name: 'name0',
      symbol: 'symbol2',
      destinations: [
        'destinations8'
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  },
  ignored: [
    TokenConfigError.new(
      symbol: 'symbol0',
      reason: 'reason6',
      missing_fields: [
        'missingFields9',
        'missingFields0'
      ],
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

