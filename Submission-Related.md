# POST /jobs

Submit your code to create a new task.

## Request

The request should be accompanied by the body in JSON format. 

Example:

```json
{
  "source_code": "fn main() { println!(\"Hello, world!\"); }",
  "language": "Rust",
  "user_id": 0,
  "contest_id": 0,
  "problem_id": 0
}
```

The JSON of the body should contain a dictionary with the following meanings of the fields.

1. `source_code`：**required**, the source code of the submission.
2. `language`：**required**, the programming language.
3. `user_id`：**required**, the user ID of the submission.
4. `contest_id`：**required**, the contest ID of the submission.
5. `problem_id`：**required**, the problem ID of the submission.

## Response

If the task is successfully created.

The HTTP status code is 200 OK with a JSON formatted body. Example:

``` json
{
  "id": 0,
  "created_time": "2022-09-15T02:05:29.000Z",
  "updated_time": "2022-09-15T02:05:30.000Z",
  "submission": {
    "source_code": "fn main() { println!('Hello World!'); }",
    "language": "Rust",
    "user_id": 0,
    "contest_id": 0,
    "problem_id": 0
  },
  "state": "Queuing",
  "result": "Waiting",
  "score": 0,
  "cases": [
    {
      "id": 0,
      "result": "Waiting",
      "time": 0,
      "memory": 0,
      "info": ""
    },
    {
      "id": 1,
      "result": "Waiting",
      "time": 0,
      "memory": 0,
      "info": ""
    }
  ]
}
```

The body of the JSON should contain a dictionary with the following meanings for the fields:

1. `id`: **required**, the ID of the newly created task
2. `created_time`: **required**, the time when the task was created (time zone is UTC+0), in the format `%Y-%m-%dT%H:%M:%S%.3fZ`
3. `updated_time`: **required**, is the last updated time of the task (time zone is UTC+0), in the format `%Y-%m-%dT%H:%M:%S%.3fZ`
4. `submission`: **required**, same as the body of the request
5. `state`: **required**, the status of the task, possible values are: `Queueing`, `Running`, `Finished`, `Canceled`.
6. `result`: **required**, the result of the task, the possible values are: `Waiting` (waiting for evaluation), `Running` (running), `Accepted` (passed), `Compilation Error` (compilation error), `Compilation Success` (compilation success), ` Wrong Answer`, `Runtime Error`, `Time Limit Exceeded`, `Memory Limit Exceeded`, `System Error`, OJ runtime failed, `SPJ Error` (Special Judge error), `Skipped` (skipped)
7. `score`: **required**, score of whole submission
8. ``cases``: **required**, a JSON array, the meaning of each field is
   1. ``id``: **required** data case number starting from `1`,   `0` means compillation
   2. `result`: **required**, the result of the data case or compilation, possible values are the same as `result` above
   3. `time`: **required**, the real time (integer, in μs) that the data case was runned or compiled, or 0 if it hasn't been run yet
   4. `memory`: **required**, the memory usage (working set size in bytes) of the data case running or compilation, or 0 if it is not running yet, or if the memory usage measurement function is not implemented
   5. `info`: **required**, additional information for data case running or compilation, or empty string if not available

The task includes three `result` fields:

1. the result of the evaluation task, denoted as `job_result`
2. the result of the compilation (`id` is 0), denoted as `compilation_result`
3. the result of the data point (`id` is not 0), which is recorded as `case_result`

Changes in the status and results of the evaluation in the following steps.

1. **Wait for compile**: at this point `state` is `Queueing`, `job_result`, `compilation_result` and `case_result` are all `Waiting`
2. **Start compilation**: `state` becomes `Running`, `job_result` becomes `Running`, `compilation_result` becomes `Running`
3. **Compilation completed**: if the compilation is **successful**, `compilation_result` changes to `Compilation Success` and the judgement of data cases continues; if the compilation **fails**, `compilation_result` changes to `Compilation Error` and `job_result` becomes `Compilation Error`, `state` becomes `Finished`, and the judgement is finished.
4. **Start data point judgement**: Judge data cases one by one, at this time `case_result` may be `Waiting`, `Running`, `Accepted`, `Wrong Answer`, `Runtime Error`, `Time Limit Exceeded`, `Memory Limit Exceeded`, `System Error`, `SPJ Error` or `Skipped`; whenever one of these data case has an error (in a state other than `Waiting`, `Running`, `Accepted`, `Skipped`), then `job_result ` becomes the state of the first point with an error
5. **Finished data case judgement**: After all data cases are judged, `state` becomes `Finished`, and if all data cases are evaluated as `Accepted`, then `job_result` becomes `Accepted`.

## Error Handling

The following are the possible causes of errors.

1. `reason=ERR_INVALID_ARGUMENT, code=1, HTTP 400 Bad Request`: the user is not in the contest, or the problem is not in the contest, or the contest has not started, or the contest has ended
2. `reason=ERR_NOT_FOUND, code=3, HTTP 404 Not Found`: programming language or problem ID or user ID or contest ID does not exist
3. `reason=ERR_RATE_LIMIT, code=4, HTTP 400 Bad Request`: The number of submissions has exceeded the limit
4. `reason=ERR_EXTERNAL, code=5, HTTP 500 Internal Server Error`: External exception, such as unable to connect to the database
5. `reason=ERR_INTERNAL, code=6, HTTP 500 Internal Server Error`: Internal exception, used for problems not covered by other error causes

# GET /jobs

Query and filter tasks based on URL parameters. 

The returned results are sorted in ascending order of task creation time.

## Request

Requests should have parameters attached to the URL, such as.

```
GET http://127.0.0.1:8080/jobs?problem_id=0&state=Finished
```

All possible parameters are.

1. `user_id`: **optional**, filtered by user ID
2. `user_name`: **optional**, filter by user name
3. `contest_id`: **optional**, filter by contest ID
4. `problem_id`: **optional**, filter by problem ID
5. `language`: **optional**, filter by programming language
6. `from`: **optional**, filter the tasks created not earlier than this parameter, time zone is UTC+0, format is `%Y-%m-%dT%H:%M:%S%.3fZ`
7. `to`: **optional**, filter the tasks that are created no later than this parameter, with time zone UTC+0, in the format `%Y-%m-%dT%H:%M:%S%.3fZ`
8. `state`: **optional**, filter by the current state of the task
9. `result`: **optional**, filtered by the current result of the task

Each parameter appears at most once, i.e. the same field will not be filtered more than once.

## Response

If there are no formatting issues with the parameters in the request (e.g. `user_id=abcd` or `state=ABCDEFG`), the result is returned as a JSON array, e.g.

```json
[
  {
    "id": 0,
    "created_time": "2022-08-27T02:05:29.000Z",
    "updated_time": "2022-08-27T02:05:30.000Z",
    "submission": {
      "source_code": "fn main() { println!('Hello World!'); }",
      "language": "Rust",
      "user_id": 0,
      "contest_id": 0,
      "problem_id": 0
    },
    "state": "Queuing",
    "result": "Waiting",
    "score": 87.5,
    "cases": [
      {
        "id": 0,
        "result": "Waiting",
        "time": 0,
        "memory": 0,
        "info": ""
      },
      {
        "id": 1,
        "result": "Waiting",
        "time": 0,
        "memory": 0,
        "info": ""
      }
    ]
  }
]
```

Each item of the array is a task, in the same format as the response to the aforementioned `POST /jobs`.

## Error Handling

Error in request format: HTTP 400, `reason=ERR_INVALID_ARGUMENT, code=1, message="Invalid argument xxx` or an error automatically detected and generated by the framework	

# GET /jobs/{jobId}

Get information about a single task.

## Request

The request should pass the task id on the URL path, e.g.

```
GET http://localhost:8080/jobs/1
```

Indicates a query for a task with ID 1.

## Response

If a task is found, the result is returned as a JSON with the same content as the `POST /jobs` response.

## Error Handling

Could not find the task: `HTTP 404 Not Found, reason=ERR_NOT_FOUND, code=3, message="Job 123456 not found."`

### PUT /jobs/{jobId}

Rejudgement of individual tasks.

The rejudge function is used by the problem designer, e.g., to rejudge an existing task after modifying the problem data if an error is found in the middle of the competition.

## Request 

The request should pass the task id on the URL path, e.g.

```
PUT http://localhost:8080/jobs/1
```

Indicates a rejudgement of a review task with ID 1.

## Response

If the task is successfully rejudged, the HTTP status code is set to HTTP 200 OK and the body of the JSON formatted task is evaluated with the same content as the response to `POST /jobs`.

## Error Handling

- Job not found: HTTP 404 Not Found, `reason=ERR_NOT_FOUND, code=3, message="Job 123456 not found."`.

- Job not in `Finished` state: HTTP 400 Bad Request, `reason=ERR_INVALID_STATE, code=2, message="Job 123456 not finished."`.