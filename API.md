API return values must be of the following forms.

Success:

```ts
{
  success: true,
  data: {
    // Endpoint specific data
  }
}
```

Failure:

```ts
{
  success: false,
  errors: [
    // List of all error messages
  ]
}
```

## Types

API endpoints should return data in a defined interface format. Prefer using the same interface for both `GET` requests in returned data and `POST` requests in sent data.