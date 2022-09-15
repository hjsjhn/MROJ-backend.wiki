# Error codes

Some error codes of the server.

1. `reason=ERR_INVALID_ARGUMENT, code=1, HTTP 400 Bad Request`：Parameter issues that do not fit other errors.
2. `reason=ERR_INVALID_STATE, code=2, HTTP 400 Bad Request`：This operation is not available in the current state of the object.
3. `reason=ERR_NOT_FOUND, code=3, HTTP 404 Not Found`：Unable to find the corresponding object.
4. `reason=ERR_RATE_LIMIT, code=4, HTTP 400 Bad Request`：Exceeding the submission limit.
5. `reason=ERR_EXTERNAL, code=5, HTTP 500 Internal Server Error`：External exceptions, such as inability to connect to the database.
6. `reason=ERR_INTERNAL, code=6, HTTP 500 Internal Server Error`：Internal exception for problems not covered by other error causes.