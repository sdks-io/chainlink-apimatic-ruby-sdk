
# Chain Metadata

*This model accepts additional fields of type Object.*

## Structure

`ChainMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `timestamp` | `DateTime` | Required | ISO timestamp of the response |
| `request_id` | `UUID \| String` | Required | Unique identifier for the request |
| `ignored_chain_count` | `Integer` | Required | Number of chains ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `valid_chain_count` | `Integer` | Required | Number of valid chains in the response<br><br>**Constraints**: `>= 0` |
| `search_query` | `String` | Optional | The search query that was used (only present when search parameter was provided) |
| `search_type` | [`SearchType`](../../doc/models/search-type.md) | Optional | The detected type of search query. 'selector' for CCIP selectors (>17 digits), 'chainId' for chain IDs (≤17 digits or Solana base58), 'internalId' for kebab-case identifiers, 'displayName' for fuzzy text search. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
chain_metadata = ChainMetadata.new(
  environment: Environment::MAINNET,
  timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  request_id: '00000ec6-0000-0000-0000-000000000000',
  ignored_chain_count: 8,
  valid_chain_count: 234,
  search_query: 'searchQuery8',
  search_type: SearchType::INTERNALID,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

