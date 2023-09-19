# Overview

# How the data flows through a GraphQL Mutation back-to-front

### 1.
Write the mutation query in SQL. This goes in `/types/queries`. This particular one updates the document table in the database.

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/9c0c122c-d149-4c96-827b-eba4f45f81b7" width="700" />

***

### 2.
This gets used in `/src/database_sql.rs` as a DataLoader.

`DocumentMetadataUpdate` is a GraphQL `InputObject` defined elsewhere in a rust file (`/src/document.rs`) and will match with what we give it in the front end.

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/9161d3a4-19cc-4709-b6f0-3d2098d409f1" width="1000" />

***
### 3.
This is the `InputObject`. All fields under it also need to be `InputObject`s as well or it will not compile. Here, `written_at` has a custom `DateInput` type that will allow it to be used as a field here, since the `Date` type based off the built-in `Date` type from the `chrono` library is not one.

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/9d951cb0-87f4-43df-a683-a240dd2b7f01" width="600" />

***
### 4.
This is the `DateInput` type created for this mutation. Notice the function on line 57. It allows us to convert `DateInput` into `Date`.

And if you look back to the image on point 2 line 408, we map that conversion in order to send the date values into the query as a `Date` type.

The front-end `DatePicker` generates a Date type, we convert it into a `DateInput` and use that down until `database_sql.rs` where we change it back into the `Date` type.

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/69a38c65-1089-4d59-937e-7150fd2ea7f2" width="600" />


***
### 5.
This part in `/graphql/src/query.rs` connects the back-end to the GraphQL front-end. We can give it a UserGroup guard as done here if needed. It calls the DataLoader from `database_sql.rs` and runs it.

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/8cf9c7a7-009d-41c8-b3e1-50e7e41aec6e" width="800" />


***
### 6.
This part in `/graphql/src/queries.graphql` connects directly to that function in `queries.rs` shown in point 5.

In line 327, it needs to take in the InputObject being used for the mutation. The name (in yellow can be anything).

In line 328, `updateDocumentMetadata` is what it needs to be named. It is the `camelCase` version of the function in `queries.rs`. If you put something like, `updateDocumentMetadata2`, it won’t link to the function in `query.rs` and won’t work.

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/4d4f7b7c-9a88-4592-ad0a-3f447fd7c52f" width="700" />

***
### 7. 
To use the mutation in the TypeScript front-end, we need to create a form context to send our user-inputted values into the GraphQL mutation (which connects further down to change the SQL database). 

In line 19, declare document as the fragment in queries.graphql. This  provides a structure for how we send data into the form. You can see it is based off the fields existing in the AnnotatedDoc type in index.ts. It is called again line 32 downwards `(values: { document },)`

See the `runUpdate` on line 44. `document` is of type `DocumentMetadataUpdate InputObject` defined in `document.rs`. For `id, title, and writtenAt`, we pass in the values collected from the fragment. Right hand side values need to be convertible into left hand side values.

In the case of `writtenAt`, (if a value is inputted) we send it in as a typescript object `{date, month year}`. In point 4 the `DateInput` object can be created in that way. So it can be passed in like that. 

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/a082553c-79d7-4996-9a6b-bf073efc981b" width="1000" />


***

### 8.

The last step is the part that is actually visible by the user on the website. This `EditDocPanel` component has the `document` prop, since that is where we extract the document id to be sent into the mutation. Line 68 calls `useForm()` which is imported from the form context at the bottom of point 7's image. 

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/59c66a04-a27e-47eb-83ca-5f5921574316" width="650" />

In this case, the data is being sent into the from using 2 methods. The first method is using a `FormInput`, which is used for the `title` field. We use `FormInput` whenever we want the user to input a text field. Lines 111 to 122 handle the labelling and input field of the title value.

Lines 124 to 136 handle the labelling and picking (not input) of the date value. It is using an external library to select a date (no longer being used in current DAILP website deploy. We had to change it).

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/9d2614e7-bc40-41eb-a968-87945eeb0293" width="650" />

***
### 9. 

This part of the `EditDocPanel` component handles the input of the `id` and `writtenAt` values. 

Whenever a change is made to the `DatePickerComponent`, the state changes to reflect that.

In `useEffect`, we manually push the `id` and `date` values to be used in the form. This is how to send predetermined values into the form. This function is found on `unstable_FormState<V>` in the node module `/website/node_modules/reakit/ts/Form/FormState.d.ts` file

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/9b27aa1c-b2ee-422e-8980-5841881790d8" width="650" />

***
# In Summary...
`edit-doc-data-panel.tsx` collects user input and sends it to form defined in `edit-doc-data-form-context.tsx`. With those values, it calls `runUpdate `which uses the GraphQL `UpdateDocumentMetadata` mutation.

<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/45e04762-d5e2-4f3b-a61b-8af454824ad7" width="600" />
<img src="https://github.com/NEU-DSG/dailp-encoding/assets/80355885/86275382-9107-4d74-99ab-4abe8fb58d4e" width="550" />

Line 328 `updateDocumentMetadata` is the `camelCase` of `update_document_metadata` in `queries.rs` and links this GraphQL mutation to it. Then, it calls the `DataLoader` in `database_sql.rs` which calls the SQL file mutation which updates the database.