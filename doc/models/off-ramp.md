
# Off Ramp

*This model accepts additional fields of type Object.*

## Structure

`OffRamp`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address` | `String` | Required | OffRamp contract address |
| `version` | `String` | Required | Normalized semantic version of the OffRamp contract<br><br>**Constraints**: *Pattern*: `^\d+\.\d+\.\d+$` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
off_ramp = OffRamp.new(
  address: 'address4',
  version: 'version4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

