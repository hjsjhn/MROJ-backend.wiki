# POST /users

Create a new user or update an existing user.

## Request

The request should be accompanied by a body in JSON format. Example:

Set user name ``root`` with ID 0.

```json
{
  "id": 0,
  "name": "root"
}
```

Create a new user with the username `user`.

```json
{
  "name": "user"
}
```

The JSON of the main text should contain a dictionary with the following meanings for the fields:

1. `id`: **optional**, the user name of the user corresponding to the ID is updated if the ID is provided; if not, a new user is created
2. `name`: **required**, user's name

## Response

If the user was successfully updated or created:

The HTTP status code is 200 OK with a JSON formatted body. Example:

```json
{
  "id": 0,
  "name": "root"
}
```

The JSON of the main text should contain a dictionary with the following meanings of the fields.

1. `id`: **required**, user ID
2. `name`: **required**, user's name

## Error Handling

- User not found by ID: **HTTP 404 Not Found**, `reason=ERR_NOT_FOUND, code=3, message="User 123456 not found.`
- Occurrence of rename: **HTTP 400 Bad Request**, `reason=ERR_INVALID_ARGUMENT, code=1, message="User name 'root' already exists. `.

# GET /users

Get a list of users.

## Request

The request does not need to be accompanied by parameters.

## Response

The HTTP status code is `200 OK` with the body in JSON format. Example:

```json
[
  {
    "id": 0,
    "name": "root"
  },
  {
    "id": 1,
    "name": "user"
  }
]
```

The JSON of the main text should contain an array, each item of the array is a dictionary, each dictionary corresponds to a user, the meaning of the fields of the dictionary is as follows.

1. `id`: **required**, user ID
2. ``name``: **required**, username