
# Api Response

*This model accepts additional fields of type Object.*

## Structure

`ApiResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `Integer` | Optional | - |
| `type` | `String` | Optional | - |
| `message` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
api_response = ApiResponse.new(
  code: 102,
  type: 'type8',
  message: 'message8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

