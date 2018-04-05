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

# User

## Create

- Endpoint: `/rest/user/create`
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

Status 400 range - Failure

```json
{
    "message": "example"
}
```