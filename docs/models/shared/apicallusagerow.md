# ApiCallUsageRow


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `billable_calls`                                                         | *::Float*                                                                | :heavy_check_mark:                                                       | Billable API calls: the calls that count toward the plan and the invoice |
| `day`                                                                    | *T.nilable(::String)*                                                    | :heavy_minus_sign:                                                       | Day of the calls (UTC, YYYY-MM-DD); present when grouped by day          |
| `environment`                                                            | *T.nilable(::String)*                                                    | :heavy_minus_sign:                                                       | Environment of the calls; present when grouped by environment            |
| `non_billable_calls`                                                     | *::Float*                                                                | :heavy_check_mark:                                                       | API calls that are not billable (total_calls minus billable_calls)       |
| `total_calls`                                                            | *::Float*                                                                | :heavy_check_mark:                                                       | All API calls, billable or not                                           |