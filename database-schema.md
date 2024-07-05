## `users`
| **column name**   | **data type** | **details**           |
|:------------------|:----------|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |  
| `first_name`      | string    | not null                  | 
| `last_name`       | string    | not null                  |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many :connections`
+ `has_many :posts`

## `connections`
| **column name**   | **data type** | **details**           |
|:------------------|:----------|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `user_id`         | bigint    | not null, foreign key     |        
| `connection_id`   | bigint    | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `user_id` references `users'
+ `connection_id` references `users`
+ `belongs_to :user`

## `posts`
| **column name**      | **data type** | **details**                |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `body`               | text      | not null                       |
| `author_id`          | bigint    | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to :author`

## `comments`
| **column name**      | **data type** | **details**                |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `body`               | text      | not null                       |
| `author_id`          | bigint    | not null, indexed, foreign key |
| `post_id`            | bigint    | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to :author`

## `experiences`
| **column name**      | **data type** | **details**                |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `user_id`            | bigint    | not null  , foreign key        |
| `title`              | string    | not null                       |
| `company_name`       | string    | not null                       |
| `location`           | string    |                                |
| `start_date`         | date      | not null                       |
| `end_date`           | date      |                                |
| `start_date`         | date      | not null                       |
| `description`        | text      |                                |
| `employment_type`    | string    | not null                       |
| `is_current`         | boolean   | false                          |

+ `user_id` references `users`
+ index on `user_id`
+ `belongs_to :user`
