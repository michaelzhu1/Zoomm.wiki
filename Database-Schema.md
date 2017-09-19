# Database Schema

### users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| bio             | text      |                           |
| profile_img_url | string    |                           |
| cover_img_url   | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |



### photos

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| photo_title       | string    | not null                       |
| photo_description | text      |                                |
| author_id       | integer   | not null, indexed, foreign key |
| created_at       | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

### follows

| column name | data type | details                  |
|-------------|-----------|-----------------------   |
| id          | integer   | not null, primary key    |
| following_id | integer   | not null, indexed, unique|
| follower_id | integer   | not null, indexed, unique|
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |

***
## **BONUS**

### likes

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| photo_id      | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
|             |           |                                |


### comments

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |





