
# Chain Info

Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses.

*This model accepts additional fields of type Object.*

## Structure

`ChainInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | Integer \| String | Required | This is a container for one-of cases. |
| `display_name` | `String` | Required | Human-readable name of the chain |
| `selector` | `String` | Required | CCIP chain selector as a string |
| `internal_id` | `String` | Required | Internal identifier used in configuration |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
chain_info = ChainInfo.new(
  chain_id: 18,
  display_name: 'displayName8',
  selector: 'selector6',
  internal_id: 'internalId8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

