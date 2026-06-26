
# Lane Metadata

*This model accepts additional fields of type Object.*

## Structure

`LaneMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`Environment`](../../doc/models/environment.md) | Required | The network environment |
| `timestamp` | `DateTime` | Required | ISO timestamp of the response |
| `request_id` | `UUID \| String` | Required | Unique identifier for the request |
| `ignored_lane_count` | `Integer` | Required | Number of lanes ignored due to configuration issues<br><br>**Constraints**: `>= 0` |
| `valid_lane_count` | `Integer` | Required | Number of valid lanes in the response<br><br>**Constraints**: `>= 0` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
lane_metadata = LaneMetadata.new(
  environment: Environment::MAINNET,
  timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  request_id: '0000015c-0000-0000-0000-000000000000',
  ignored_lane_count: 210,
  valid_lane_count: 180,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

