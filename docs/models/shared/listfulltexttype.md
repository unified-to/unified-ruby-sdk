# ListFulltextType

How deep query and fulltext search with parent_id: children = direct children only (expand is ignored), subtree = every level below, both = direct children unless expand=true

## Example Usage

```ruby
require "unified_ruby_sdk"

value = ListFulltextType::CHILDREN

# Open enum: use .deserialize() to create instances from custom string values
custom = ListFulltextType.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `CHILDREN` | children   |
| `SUBTREE`  | subtree    |
| `BOTH`     | both       |