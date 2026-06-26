
# User

*This model accepts additional fields of type Object.*

## Structure

`User`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Integer` | Optional | - |
| `username` | `String` | Optional | - |
| `first_name` | `String` | Optional | - |
| `last_name` | `String` | Optional | - |
| `email` | `String` | Optional | - |
| `password` | `String` | Optional | - |
| `phone` | `String` | Optional | - |
| `user_status` | `Integer` | Optional | User Status |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
user = User.new(
  id: 76,
  username: 'username0',
  first_name: 'firstName4',
  last_name: 'lastName4',
  email: 'email6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

