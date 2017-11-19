# Database Schema

## users
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key |
| username      | string        | not null |
| email         | string        | not null |
| password_digest| string       | not null |
| session_token  | string       | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |


## projects
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key | |
| title      | string        | not null |
| category      | string        | not null |
| description         | body        | not null |
| goal | integer       | not null |
| backers  | integer       | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |


## backers
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key | |
| username      | string        | not null |
| email         | string        | not null |
| project_id    | integer       | not null |
| session_token  | string       | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |

