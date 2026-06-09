The code for data migration lives in the [dailp-encoding/migration](https://github.com/NEU-DSG/dailp-encoding/tree/main/migration) directory.

At the moment, no data is born in our MongoDB database. All data is imported from a myriad of Google Sheets using the [Sheets REST API](https://developers.google.com/sheets/api/reference/rest). The migration process for annotated texts consists of the following steps.

1. Retrieve the contents of the [Annotated Texts Index](https://docs.google.com/spreadsheets/d/1sDTRFoJylUqsZlxU57k1Uj8oHhbM3MAzU8sDgTfO7Mk/edit?usp=drive_web&ouid=105173164186542535365) to eventually process each row into an [`AnnotatedDoc`](https://dailp.northeastern.edu/rustdoc/dailp/struct.AnnotatedDoc.html).
2. For each row of the index, retrieve the contents of the "Annotation Sheet" column cell. The annotation sheet must consist of one or more pages named exactly like so `Page 1`, `Page 2`, etc. and two other pages called `Metadata` and `References`.
3. Ingest the "Metadata" page into a [`DocumentMetadata`](https://dailp.northeastern.edu/rustdoc/dailp/struct.DocumentMetadata.html) structure. Correlate each "Source Document Image" cell with the `Page X` sheet of the same index.
4. Fill in the `segments` field of the `AnnotatedDoc` with the `Page X` sheet contents concatenated together, by converting each set of annotation rows into an [`AnnotatedForm`](https://dailp.northeastern.edu/rustdoc/dailp/struct.AnnotatedForm.html).
5. Push the assembled `AnnotatedDoc` to the database by running the `updateDocument` mutation on the GraphQL server.