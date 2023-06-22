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