
# Token Metadata

*This model accepts additional fields of type Object.*

## Structure

`TokenMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `timestamp` | `DateTime` | Required | ISO timestamp of the response |
| `request_id` | `UUID \| String` | Required | Unique identifier for the request |
| `ignored_token_count` | `Integer` | Required | Number of tokens ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `valid_token_count` | `Integer` | Required | Number of valid tokens in the response<br><br>**Constraints**: `>= 0` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_metadata = TokenMetadata.new(
  environment: Environment::MAINNET,
  timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  request_id: '00000adc-0000-0000-0000-000000000000',
  ignored_token_count: 172,
  valid_token_count: 248,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

