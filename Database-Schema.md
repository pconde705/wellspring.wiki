# Database Schema

## users
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key |
| username      | string        | not null |
| email         | string        | not null |
| img_url       | string        | not null |
| password_digest| string       | not null |
| session_token  | string       | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |


## projects
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key | |
| title      | string        | not null |
| author_id         | integer        | not null |
| category      | string        | not null |
| main_image_url     | string        | not null |
| extra_image_url     | string        | not null |
| description         | body        | not null |
| goal | integer       | not null |
| money_raised | integer       | not null |
| backers  | integer       | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |


## project_backers
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key | |
| project_id      | integer        | not null |
| backer_id         | integer        | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |

## rewards
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key | |
| project_id      | integer        | not null |
| amount        | integer        | not null |
| reward_title      | string        | not null |
| reward_description      | string        | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |

## project_backers
| column name   | data type     |details|
| ------------- |:-------------:| -----:|
| id            | integer       | not null, primary key | |
| reward_id      | integer        | not null |
| backer_id         | integer        | not null |
| created_at     | datetime     | not null |
| updated_at     | datetime     | not null |
