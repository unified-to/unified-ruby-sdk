# HrisSkill


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `level`                                                                  | *T.nilable(::String)*                                                    | :heavy_minus_sign:                                                       | the employee's proficiency as the integration reports it (eg. Expert, 3) |
| `name`                                                                   | *T.nilable(::String)*                                                    | :heavy_minus_sign:                                                       | the skill name                                                           |
| `taxonomy_id`                                                            | *T.nilable(::String)*                                                    | :heavy_minus_sign:                                                       | the hris_taxonomy item (type SKILL) this is an instance of               |