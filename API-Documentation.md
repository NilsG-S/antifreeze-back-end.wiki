# Auth

## Login

- Endpoint: `/rest/auth/login`
- Verb: POST
- Request:

```json
{
    "email": "example",
    "password": "example"
}
```

- Response:

Status 200 - Success

```json
{
    "token": "example"
}
```

Status 400 range - Failure

```json
{
    "message": "example"
}
```