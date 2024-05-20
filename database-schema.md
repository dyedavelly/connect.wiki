## `users`
| **column name**   | **data type** | **details**           |
|:------------------|:----------|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many :connections`
+ `has_many :posts`

## `connections`
| **column name**   | **data type** | **details**           |
|:------------------|:----------|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null                  |
| `email`           | string    | not null                  |         
| `connection_id`   | bigint    | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `connection_id` references `users'
+ index on `connection_id`
+ `belongs_to :user`

## `posts`
| **column name**      | **data type** | **details**                |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | bigint    | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to :author`

