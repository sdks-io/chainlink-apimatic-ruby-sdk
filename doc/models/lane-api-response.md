
# Lane Api Response

*This model accepts additional fields of type Object.*

## Structure

`LaneApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`LaneMetadata`](../../doc/models/lane-metadata.md) | Required | - |
| `data` | [`Hash[String, LaneDetails]`](../../doc/models/lane-details.md) | Required | Lane data organized by dynamic lane keys (e.g., '1_to_56', 'ethereum-mainnet_to_polygon-mainnet') |
| `ignored` | [`Array[LaneConfigError]`](../../doc/models/lane-config-error.md) | Required | List of lanes that could not be configured |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
lane_api_response = LaneApiResponse.new(
  metadata: LaneMetadata.new(
    environment: Environment::MAINNET,
    timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    request_id: '000009f4-0000-0000-0000-000000000000',
    ignored_lane_count: 186,
    valid_lane_count: 156,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  data: {
    'key0' => LaneDetails.new(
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
        'supportedTokens1',
        'supportedTokens0'
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  },
  ignored: [
    LaneConfigError.new(
      source_chain: 'sourceChain4',
      destination_chain: 'destinationChain4',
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

