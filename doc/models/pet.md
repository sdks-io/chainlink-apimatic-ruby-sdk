
# Pet

*This model accepts additional fields of type Object.*

## Structure

`Pet`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Integer` | Optional | - |
| `name` | `String` | Required | - |
| `category` | [`Category`](../../doc/models/category.md) | Optional | - |
| `photo_urls` | `Array[String]` | Required | - |
| `tags` | [`Array[Tag]`](../../doc/models/tag.md) | Optional | - |
| `status` | [`PetStatus`](../../doc/models/pet-status.md) | Optional | pet status in the store |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
pet = Pet.new(
  name: 'name0',
  photo_urls: [
    'photoUrls5',
    'photoUrls6'
  ],
  id: 72,
  category: Category.new(
    id: 232,
    name: 'name2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tags: [
    Tag.new(
      id: 26,
      name: 'name0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  status: PetStatus::AVAILABLE,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

