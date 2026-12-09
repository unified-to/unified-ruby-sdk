# PropertyFhirDocumentReferenceContentAttachment

Where to access the document


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `content_type`                                                                  | *T.nilable(::String)*                                                           | :heavy_minus_sign:                                                              | Mime type of the content, with charset etc.                                     |
| `creation`                                                                      | *T.nilable(::String)*                                                           | :heavy_minus_sign:                                                              | Date attachment was first created                                               |
| `data`                                                                          | *T.nilable(::String)*                                                           | :heavy_minus_sign:                                                              | Data inline, base64ed                                                           |
| `extension`                                                                     | T::Array<[Models::Shared::FhirExtension](../../models/shared/fhirextension.md)> | :heavy_minus_sign:                                                              | data-absent-reason when nothing is known about the content                      |
| `title`                                                                         | *T.nilable(::String)*                                                           | :heavy_minus_sign:                                                              | Label to display in place of the data                                           |
| `url`                                                                           | *T.nilable(::String)*                                                           | :heavy_minus_sign:                                                              | Uri where the data can be found                                                 |