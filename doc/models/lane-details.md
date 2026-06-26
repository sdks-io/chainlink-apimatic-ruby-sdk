
# Lane Details

*This model accepts additional fields of type Object.*

## Structure

`LaneDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `source_chain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. |
| `destination_chain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. |
| `on_ramp` | [`OnRamp`](../../doc/models/on-ramp.md) | Required | - |
| `off_ramp` | [`OffRamp`](../../doc/models/off-ramp.md) | Required | - |
| `supported_tokens` | `Array[String]` | Required | List of supported token keys (e.g., LINK, CCIP-BnM, USDC) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
lane_details = LaneDetails.new(
  source_chain: ChainInfo.new(
    chain_id: 214,
    display_name: 'displayName6',
    selector: 'selector8',
    internal_id: 'internalId0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  destination_chain: ChainInfo.new(
    chain_id: 250,
    display_name: 'displayName6',
    selector: 'selector8',
    internal_id: 'internalId0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  on_ramp: OnRamp.new(
    address: 'address0',
    version: 'version0',
    enforce_out_of_order: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  off_ramp: OffRamp.new(
    address: 'address2',
    version: 'version2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  supported_tokens: [
    'supportedTokens7',
    'supportedTokens6'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

