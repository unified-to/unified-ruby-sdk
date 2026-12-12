# PropertyAdsReportMetricsAdEffectiveStatus

read-only; whether / why the ad can serve, like the campaign and group effective_status

## Example Usage

```ruby
require "unified_ruby_sdk"

value = PropertyAdsReportMetricsAdEffectiveStatus::UNSPECIFIED

# Open enum: use .deserialize() to create instances from custom string values
custom = PropertyAdsReportMetricsAdEffectiveStatus.deserialize("custom_value")
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `UNSPECIFIED`   | UNSPECIFIED     |
| `SERVING`       | SERVING         |
| `LIMITED`       | LIMITED         |
| `LEARNING`      | LEARNING        |
| `PAUSED`        | PAUSED          |
| `PENDING`       | PENDING         |
| `ENDED`         | ENDED           |
| `MISCONFIGURED` | MISCONFIGURED   |
| `NOT_ELIGIBLE`  | NOT_ELIGIBLE    |
| `ARCHIVED`      | ARCHIVED        |
| `REMOVED`       | REMOVED         |