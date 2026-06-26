
# Chain Config Error

*This model accepts additional fields of type Object.*

## Structure

`ChainConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | `Integer` | Required | Chain ID of the failed configuration |
| `network_id` | `String` | Required | Network identifier of the failed configuration |
| `reason` | `String` | Required | Reason for the configuration failure |
| `missing_fields` | `Array[String]` | Required | List of missing required fields |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
chain_config_error = ChainConfigError.new(
  chain_id: 146,
  network_id: 'networkId6',
  reason: 'reason6',
  missing_fields: [
    'missingFields1',
    'missingFields2'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

