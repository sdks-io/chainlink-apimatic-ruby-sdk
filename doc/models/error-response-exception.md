
# Error Response Exception

*This model accepts additional fields of type Object.*

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | `String` | Required | Error type identifier |
| `message` | `String` | Required | Human-readable error message |
| `request_id` | `UUID \| String` | Optional | Unique identifier for the request, useful for debugging and support |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue ErrorResponseException => e
  puts "Caught ErrorResponseException: #{e.message}"
end
```

