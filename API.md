API return values must be of the following forms.

Success:

```ts
{
  data: // Endpoint specific data
}
```

Failure:

```ts
{
  errors: [
    // List of all error messages
  ]
}
```

## Types

API endpoints should return data in a defined interface format. Prefer using the same interface for both `GET` requests in returned data and `POST` requests in sent data.

## Documentation

The API documentation is written in the [OpenAPI](https://swagger.io/docs/specification/about) format and displayed using [Swagger](https://swagger.io/). When running the backend, the documentation will be available in `<backend-url>/api-docs`.