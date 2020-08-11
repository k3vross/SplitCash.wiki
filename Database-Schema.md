# `users`
| **column name**   | **datatype** | **details**                   |
| :---              |    :----:    |          ---:                 |
| `id`              | integer      | not null, primary key         |
| `user_name`       | string       | not null, indexed, unique     |
| `email`           | string       | not null, indexed, unique     |
| `password_digest` | string       | not null                      |
| `session_token`   | string       | not null, indexed, unique     |
| `created_at`      | datetime     | not null                      |
| `updated_at`      | datetime     | not null                      |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
<br>

# `transactions`
| **column name**   | **datatype** | **details**                   |
| :---              |    :----:    |          ---:                 |
| `id`              | integer      | not null, primary key         |
| `category`        | string       | not null, indexed             |
| `amount`          | float        | not null                      |
| `description`     | string       | not null                      |
| `loaner_id`       | integer      | not null, indexed             |
| `borrower_id`     | integer      | not null, indexed             |
| `split_type`      | string       | not null, indexed             |
| `created_at`      | datetime     | not null                      |
| `updated_at`      | datetime     | not null                      |
* loaner_id references `users`
* borrower_id references `users`

<br>

# `comments`
| **column name**   | **datatype** | **details**                   |
| :---              |    :----:    |          ---:                 |
| `id`              | integer      | not null, primary key         |
| `body`            | string       | not null                      |
| `author_id`       | integer      | not null, indexed             |
| `transaction_id`  | integer      | not null, indexed             |
| `created_at`      | datetime     | not null                      |
| `updated_at`      | datetime     | not null                      |
* author_id references `users`



