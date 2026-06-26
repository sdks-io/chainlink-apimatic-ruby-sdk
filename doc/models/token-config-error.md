
# Token Config Error

*This model accepts additional fields of type Object.*

## Structure

`TokenConfigError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `symbol` | `String` | Required | Token symbol |
| `reason` | `String` | Required | Reason for the configuration error |
| `missing_fields` | `Array[String]` | Required | List of missing required fields |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_config_error = TokenConfigError.new(
  symbol: 'symbol6',
  reason: 'reason2',
  missing_fields: [
    'missingFields3'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

