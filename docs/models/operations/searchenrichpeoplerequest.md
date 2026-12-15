# SearchEnrichPeopleRequest


## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `company_domain`                       | *T.nilable(::String)*                  | :heavy_minus_sign:                     | People at the company with this domain |
| `connection_id`                        | *::String*                             | :heavy_check_mark:                     | ID of the connection                   |
| `limit`                                | *T.nilable(::Float)*                   | :heavy_minus_sign:                     | The most results to return             |
| `offset`                               | *T.nilable(::Float)*                   | :heavy_minus_sign:                     | How many results to skip               |
| `query`                                | *T.nilable(::String)*                  | :heavy_minus_sign:                     | A keyword or name to match             |
| `title`                                | *T.nilable(::String)*                  | :heavy_minus_sign:                     | Job titles, comma-separated            |