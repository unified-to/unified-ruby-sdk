# FhirCapabilityStatementOperation


## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `definition`                                                    | *::String*                                                      | :heavy_check_mark:                                              | The defined operation/query (canonical OperationDefinition URL) |
| `documentation`                                                 | *T.nilable(::String)*                                           | :heavy_minus_sign:                                              | Specific details about operation behavior                       |
| `name`                                                          | *::String*                                                      | :heavy_check_mark:                                              | Name by which the operation/query is invoked                    |