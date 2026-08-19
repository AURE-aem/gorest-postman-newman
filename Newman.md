GOREST.CO.IN 2.0

Iteration 1/3

□ /public/v2/users / positive flow / create user and delete
└ create user with valid data
  POST https://gorest.co.in/public/v2/users [201 Created, 1.89kB, 762ms]
  √  Status code is 201
  √  id exists and is a number
  √  name exists, is a string, and matches iteration data
  √  email exists, is a string, and matches iteration data
  √  gender exists, is a string, and matches iteration data
  √  status exists, is a string, and matches iteration data

└ get user data
  GET https://gorest.co.in/public/v2/users/8583161 [200 OK, 1.88kB, 267ms]
  √  Status code is 200
  √  User name check
  √  User email check
  √  User gender check
  √  User status check

└ send duplicated user data
  POST https://gorest.co.in/public/v2/users [422 Unprocessable Entity, 1.74kB, 385ms]
  √  Status code is 422
  √  field check
  √  message check

└ delete user
  DELETE https://gorest.co.in/public/v2/users/8583161 [204 No Content, 1.6kB, 389ms]
  √  Status code is 204

□ /public/v2/users / negative flow
└ users collection endpoint - invalid method
  PUT https://gorest.co.in/public/v2/users [404 Not Found, 21.66kB, 275ms]
  √  Status code is 404

└ create user without authentication
  POST https://gorest.co.in/public/v2/users [401 Unauthorized, 2.05kB, 212ms]
  √  Status code is 401
  √  Message is 'Authentication failed'

└ create user without email
  POST https://gorest.co.in/public/v2/users [422 Unprocessable Entity, 1.72kB, 249ms]
  √  Status code is 422
  √  field check
  √  message check

Iteration 2/3

□ /public/v2/users / positive flow / create user and delete
└ create user with valid data
  POST https://gorest.co.in/public/v2/users [201 Created, 1.9kB, 280ms]
  √  Status code is 201
  √  id exists and is a number
  √  name exists, is a string, and matches iteration data
  √  email exists, is a string, and matches iteration data
  √  gender exists, is a string, and matches iteration data
  √  status exists, is a string, and matches iteration data

└ get user data
  GET https://gorest.co.in/public/v2/users/8583162 [200 OK, 1.87kB, 238ms]
  √  Status code is 200
  √  User name check
  √  User email check
  √  User gender check
  √  User status check

└ send duplicated user data
  POST https://gorest.co.in/public/v2/users [422 Unprocessable Entity, 1.73kB, 254ms]
  √  Status code is 422
  √  field check
  √  message check

└ delete user
  DELETE https://gorest.co.in/public/v2/users/8583162 [204 No Content, 1.6kB, 239ms]
  √  Status code is 204

□ /public/v2/users / negative flow
└ users collection endpoint - invalid method
  PUT https://gorest.co.in/public/v2/users [404 Not Found, 21.67kB, 425ms]
  √  Status code is 404

└ create user without authentication
  POST https://gorest.co.in/public/v2/users [401 Unauthorized, 2.06kB, 243ms]
  √  Status code is 401
  √  Message is 'Authentication failed'

└ create user without email
  POST https://gorest.co.in/public/v2/users [422 Unprocessable Entity, 1.72kB, 234ms]
  √  Status code is 422
  √  field check
  √  message check

Iteration 3/3

□ /public/v2/users / positive flow / create user and delete
└ create user with valid data
  POST https://gorest.co.in/public/v2/users [201 Created, 1.9kB, 245ms]
  √  Status code is 201
  √  id exists and is a number
  √  name exists, is a string, and matches iteration data
  √  email exists, is a string, and matches iteration data
  √  gender exists, is a string, and matches iteration data
  √  status exists, is a string, and matches iteration data

└ get user data
  GET https://gorest.co.in/public/v2/users/8583163 [200 OK, 1.87kB, 255ms]
  √  Status code is 200
  √  User name check
  √  User email check
  √  User gender check
  √  User status check

└ send duplicated user data
  POST https://gorest.co.in/public/v2/users [422 Unprocessable Entity, 1.73kB, 234ms]
  √  Status code is 422
  √  field check
  √  message check

└ delete user
  DELETE https://gorest.co.in/public/v2/users/8583163 [204 No Content, 1.6kB, 396ms]
  √  Status code is 204

□ /public/v2/users / negative flow
└ users collection endpoint - invalid method
  PUT https://gorest.co.in/public/v2/users [404 Not Found, 21.66kB, 416ms]
  √  Status code is 404

└ create user without authentication
  POST https://gorest.co.in/public/v2/users [401 Unauthorized, 2.06kB, 235ms]
  √  Status code is 401
  √  Message is 'Authentication failed'

└ create user without email
  POST https://gorest.co.in/public/v2/users [422 Unprocessable Entity, 1.72kB, 250ms]
  √  Status code is 422
  √  field check
  √  message check

┌─────────────────────────┬─────────────────────┬────────────────────┐
│                         │            executed │             failed │
├─────────────────────────┼─────────────────────┼────────────────────┤
│              iterations │                   3 │                  0 │
├─────────────────────────┼─────────────────────┼────────────────────┤
│                requests │                  21 │                  0 │
├─────────────────────────┼─────────────────────┼────────────────────┤
│            test-scripts │                  75 │                  0 │
├─────────────────────────┼─────────────────────┼────────────────────┤
│      prerequest-scripts │                  72 │                  0 │
├─────────────────────────┼─────────────────────┼────────────────────┤
│              assertions │                  63 │                  0 │
├─────────────────────────┴─────────────────────┴────────────────────┤
│ total run duration: 8.4s                                           │
├────────────────────────────────────────────────────────────────────┤
│ total data received: 59.52kB (approx)                              │
├────────────────────────────────────────────────────────────────────┤
│ average response time: 308ms [min: 212ms, max: 762ms, s.d.: 121ms] │