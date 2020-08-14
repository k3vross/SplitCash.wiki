# `users`
| **column name**   | **datatype** | **details**                   |
| :---              |    :----:    |          ---:                 |
| `id`              | integer      | not null, primary key         |
| `username`        | string       | not null, indexed, unique     |
| `email`           | string       | not null, indexed, unique     |
| `password_digest` | string       | not null                      |
| `session_token`   | string       | not null, indexed, unique     |
| `created_at`      | datetime     | not null                      |
| `updated_at`      | datetime     | not null                      |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

<br>

# `friendships`
| **column name**        | **datatype** | **details**                   |
| :---                   |    :----:    |          ---:                 |
| `id`                   | integer      | not null, primary key         |
| `user_id`              | integer      | not null, indexed, foreign key, [:user_id, :friend_id], unique: true|
| `friend_id`            | integer      | not null, indexed, foreign key|
| `friendship_confirmed` | boolean      | not null                      |
* index on `user_id`
* index on `friend_id`
* friend_id references `users`
* validates_uniqueness_of `:user_id, scope: :friend_id`

<br>

# `bills`
| **column name**   | **datatype** | **details**                   |
| :---              |    :----:    |          ---:                 |
| `id`              | integer      | not null, primary key         |
| `category`        | string       | not null, indexed             |
| `amount`          | integer      | not null                      |
| `description`     | string       | not null                      |
| `user_id`         | integer      | not null, indexed, foreign key|
| `friend_id`       | integer      | not null, indexed, foreign key|
| `split_type`      | string       | not null, indexed             |
| `created_at`      | datetime     | not null                      |
| `updated_at`      | datetime     | not null                      |

* index on `category`
* index on `user_id`
* index on `friend_id`
* index on `split_type`
* friend_id references `users`

<br>

# `comments`
| **column name**   | **datatype** | **details**                   |
| :---              |    :----:    |          ---:                 |
| `id`              | integer      | not null, primary key         |
| `body`            | string       | not null                      |
| `author_id`       | integer      | not null, indexed, foreign key|
| `transaction_id`  | integer      | not null, indexed, foreign key|
| `created_at`      | datetime     | not null                      |
| `updated_at`      | datetime     | not null                      |
* author_id references `users`