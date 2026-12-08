# SocialPostVisibility

Who can see the post

## Example Usage

```ruby
require "unified_ruby_sdk"

value = SocialPostVisibility::PUBLIC

# Open enum: use .deserialize() to create instances from custom string values
custom = SocialPostVisibility.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PUBLIC`    | PUBLIC      |
| `UNLISTED`  | UNLISTED    |
| `PRIVATE`   | PRIVATE     |
| `FOLLOWERS` | FOLLOWERS   |
| `OTHER`     | OTHER       |