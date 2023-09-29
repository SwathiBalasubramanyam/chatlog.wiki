## `users`

| Column Name          | Data Type | Details                   |
|----------------------|-----------|---------------------------|
| `id`                 | integer   | not null, primary key     |
| `email`              | string    | not null, indexed, unique |
| `full_name`          | string    | not null                  |
| `display_name`       | string    | not null                  |
| `about_me`           | string    |                           |
| `name_pronunciation` | string    |                           |
| `session_token`      | string    | not null, unique, indexed |
| `password_digest`    | string    | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :user_workspaces`
* `has_many :workspaces through: user_workspaces`

