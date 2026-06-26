
# On Ramp

*This model accepts additional fields of type Object.*

## Structure

`OnRamp`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address` | `String` | Required | OnRamp contract address |
| `version` | `String` | Required | Normalized semantic version of the OnRamp contract<br><br>**Constraints**: *Pattern*: `^\d+\.\d+\.\d+$` |
| `enforce_out_of_order` | `TrueClass \| FalseClass` | Optional | Whether the OnRamp enforces out-of-order execution |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
on_ramp = OnRamp.new(
  address: 'address4',
  version: 'version4',
  enforce_out_of_order: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

