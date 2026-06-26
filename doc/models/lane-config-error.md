
# Lane Config Error

*This model accepts additional fields of type Object.*

## Structure

`LaneConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `source_chain` | `String` | Required | Source chain identifier that failed configuration |
| `destination_chain` | `String` | Required | Destination chain identifier that failed configuration |
| `reason` | `String` | Required | Human-readable reason for the configuration failure |
| `missing_fields` | `Array[String]` | Required | List of missing or invalid configuration fields |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
lane_config_error = LaneConfigError.new(
  source_chain: 'sourceChain0',
  destination_chain: 'destinationChain0',
  reason: 'reason0',
  missing_fields: [
    'missingFields5'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

