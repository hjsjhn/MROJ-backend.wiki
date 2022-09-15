# POST /contests

Create a new contest or update the contest content.

## Request

The request should be accompanied by a body in JSON format. Example:

```json
{
  "id": 1,
  "name": "MROJ Contest 1",
  "from": "2022-08-27T02:05:29.000Z",
  "to": "2022-08-27T02:05:30.000Z",
  "problem_ids": [
    2,
    1,
    3
  ],
  "user_ids": [
    5,
    4,
    6
  ],
  "submission_limit": 32
}
```

The JSON of the main text should contain a dictionary with the following meanings of the fields.

1. `id`: **optional**, if an ID is specified, the contest should be updated; if no ID is specified, a new contest should be created
2. `name`: **required**, the name of the contest
3. `from`: **required**, the start time of the contest in UTC, in the format `%Y-%m-%dT%H:%M:%S%.3fZ`
4. `to`: **required**, the end time of the contest, in UTC, in the format `%Y-%m-%dT%H:%M:%S%.3fZ`
5. `problem_ids`: **required**, an array with the IDs of all problems in the contest
6. `user_ids`: **required**, an array of the IDs of all users in the contest
7. `submission_limit`: **required**, a limit on the number of submissions, i.e. the maximum number of submissions per user on each problem, or 0 if no limit

## Response

If the contest was successfully updated or created:

The HTTP status code is `200 OK` with a body in JSON format. 

The JSON of the body should include a dictionary describing the contest information after a successful creation or update, **with the same fields as the request**, except that `id` becomes **required**.

## Error Handling

- Can't find the contest by ID, or there is a non-existent title or user in the contest: 

  **HTTP 404 Not Found**, `reason=ERR_NOT_FOUND, code=3, message="Contest 123456 not found."`

# GET /contests

Get Match List

## Request

The request does not need to be accompanied by parameters.

## Response

The HTTP status code is `200 OK` with the body in JSON format. Example:

```json
[
  {
    "id": 1,
    "name": "MROJ Contest 1",
    "from": "2022-08-27T02:05:29.000Z",
    "to": "2022-08-27T02:05:30.000Z",
    "problem_ids": [
      2,
      1,
      3
    ],
    "user_ids": [
      5,
      4,
      6
    ],
    "submission_limit": 32
  }
]
```

The JSON of the body should contain an array, each item of the array is a dictionary, each dictionary corresponds to a contest, and the fields of the dictionary **are the same as the response of `POST /contests`**.

# GET /contests/{contestId}

Get individual match information

## Request

The request should pass the contest id on the URL path, e.g.

```
GET http://localhost:8080/contests/1
```

indicates a query for a match with ID 1.

## Response

If the contest is found, the result is returned as a JSON with **the same content as the `POST /contests` response**.

## Error Handling

Contest not found: **HTTP 404 Not Found**, `reason=ERR_NOT_FOUND, code=3, message=" Contest 123456 not found." . `

# GET /contests/{contestId}/ranklist

Get a ranklist for a single contest.

## Request

The request should pass the contest id and parameters on the URL path, e.g.

```
GET http://localhost:8080/contests/1/ranklist?scoring_rule=highest&tie_breaker=submission_time
```

Indicates a search for the ranklist of a contest with ID 1.

- `scoring_rule`: **optional** (default is `highest`), for the same user with different scoring methods for the same problem, possible values are: `latest` (scoring by last submission), `highest` (scoring by the earliest of the highest scoring submissions)

- `tie_breaker`: **optional**, used to break a tie when there are multiple users with the same score, possible values are: 

  - `submission_time` , each user finds the submission used to score each problem according to `scoring_rule`, and then the latest time of the submission used to score all problems for each user. (or infinitely later if the user has no submissions for all problems)
  - `submission_count` , ascending by **total_submissions**
  - `user_id` , ascending by user ID. 

  If this parameter is not provided, or if the tie cannot be broken even if this parameter is provided, **the tied users are given the same ranking** and are **listed in ascending order by user ID**.

## Response

The result is returned as a JSON with the following content:

```json
[
  {
    "user": {
      "id": 0,
      "name": "root"
    },
    "rank": 1,
    "scores": [
      0,
      100
    ]
  },
  {
    "user": {
      "id": 1,
      "name": "toor"
    },
    "rank": 1,
    "scores": [
      100,
      0
    ]
  },
  {
    "user": {
      "id": 2,
      "name": "door"
    },
    "rank": 2,
    "scores": [
      50,
      0
    ]
  }
]
```

The body of the JSON format is an array, each element of the array is a dictionary, the dictionary has the following fields.

1. `user`: **required**, user information, a dictionary, including user ID (`id`) and user name (`name`)
2. `rank`: **required**, ranking, 1 means first
3. `scores`: **required**, the user's score in each question, in the order corresponding to `problem_ids` in the contest information

## Error Handling

Contest not found: **HTTP 404 Not Found**, `reason=ERR_NOT_FOUND, code=3, message=" Contest 123456 not found." . `