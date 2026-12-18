# EnrichLocationType

How precisely the result matches: a rooftop or interpolated address, an intersection, a street, or a postal code, city, region, country or place

## Example Usage

```ruby
require "unified_ruby_sdk"

value = EnrichLocationType::ROOFTOP

# Open enum: use .deserialize() to create instances from custom string values
custom = EnrichLocationType.deserialize("custom_value")
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `ROOFTOP`      | ROOFTOP        |
| `INTERPOLATED` | INTERPOLATED   |
| `INTERSECTION` | INTERSECTION   |
| `STREET`       | STREET         |
| `POSTAL_CODE`  | POSTAL_CODE    |
| `CITY`         | CITY           |
| `REGION`       | REGION         |
| `COUNTRY`      | COUNTRY        |
| `PLACE`        | PLACE          |
| `OTHER`        | OTHER          |