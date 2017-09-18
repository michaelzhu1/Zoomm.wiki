# Database Schema

### users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| img_url         | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |



### images

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| img_title       | string    | not null                       |
| img_description | text      |                                |
| author_id       | integer   | not null, indexed, foreign key |
| created_at       | datetime  | not null                       |
| updated_at      | datetime  | not null                       |


### likes

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| img_id      | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
|             |           |                                |


### comments
```ruby
validates :body, presence: true
```
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |



### follows
validates :follower, uniqueness: { scope : :followee}

```ruby
belongs_to :followee,
  class_name: :User 

belongs_to :follower,
  class_name: :User 
```
| column name | data type | details                  |
|-------------|-----------|-----------------------   |
| id          | integer   | not null, primary key    |
| followee_id | integer   | not null, indexed, unique|
| follower_id | integer   | not null, indexed, unique|
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |

