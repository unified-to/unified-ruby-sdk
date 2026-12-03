# MealPlan

the meals included in the rate

## Example Usage

```ruby
require "unified_ruby_sdk"

value = MealPlan::ROOM_ONLY

# Open enum: use .deserialize() to create instances from custom string values
custom = MealPlan.deserialize("custom_value")
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `ROOM_ONLY`     | ROOM_ONLY       |
| `BREAKFAST`     | BREAKFAST       |
| `HALF_BOARD`    | HALF_BOARD      |
| `FULL_BOARD`    | FULL_BOARD      |
| `ALL_INCLUSIVE` | ALL_INCLUSIVE   |
| `OTHER`         | OTHER           |