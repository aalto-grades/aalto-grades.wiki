API return values must be of the following forms.

Success:

```jsonc
// Endpoint specific data
```

Failure:

```jsonc
{
  "errors": [
    // List of all error messages
  ]
}
```

## Types

API endpoints should accept and return data in a format defined by a schema in the `common` folder. `POST` requests adding a single element should return the ID of the element created and respond with `201 Created`.

## Documentation

The API documentation is written in the [OpenAPI](https://swagger.io/docs/specification/about) format and displayed using [Swagger](https://swagger.io/). When running the backend, the documentation will be available in `<backend-url>/api-docs`.
