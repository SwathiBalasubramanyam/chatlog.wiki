## `users`

| Column Name          | Data Type | Details                   |
|----------------------|-----------|---------------------------|
| `id`                 | integer   | not null, primary key     |
| `email`              | string    | not null, indexed, unique |
| `full_name`          | string    |                           |
| `display_name`       | string    |                           |
| `about_me`           | string    |                           |
| `name_pronunciation` | string    |                           |
| `session_token`      | string    | not null, unique, indexed |
| `password_digest`    | string    | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :member_workspaces`
* `has_many :workspaces through: member_workspaces`


### `workspace_members`

| Column Name    | Data Type | Details                       |
|----------------|-----------|-------------------------------|
| `id`           | integer   | not null, primary key         |
| `member_id`    | integer   | not null, foreign Key         |
| `workspace_id` | integer   | not null, foreign Key         |
| `title`        | string    |                               |
| `status`       | string    |                               |
| `role`         | string    | not null                      |

* index on `member_id, workspace_id, unique: true`
* `belongs_to member`
* `belongs_to workspace`
* `status` can be from a list of options
* `role` can be one of `[admin, member]`


### `workspaces`

| Column Name      | Data Type | Details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `owner_id`       | integer   | not null, indexed, foreign Key|
| `name`           | integer   | not null, unique              |
| `url`            | string    |                               |
| `workspace_icon` | string    |                               |

* index on `owner_id`
* index on `name unique`
* `has_many :workspace_members`
* `has_many :members through: workspace_members`
* `has_many :channels`

### `channels`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `owner_id`     | integer   | not null, foreign Key |
| `name`         | integer   | unique                |
| `workspace_id` | integer   | not null, foreign key |
| `description`  | string    |                       |
| `is_channel `  | boolean   | not null              |

* index on `workspace_id name unique`
* index on `owner_id`
* `belongs_to :workspace`
* `has_many :channel_members `
* `has_many :members through :channel_members`
* `has_many :messages`

### `channel_members`

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `channel_id` | integer   | not null, foreign Key |
| `member_id`  | integer   | not null, foreign key |

* index on `channel_id member_id unique`
* `belongs_to :channel`
* `belongs_to :members`


### `messages`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `context`      | string    | not null              |
| `owner_id`     | integer   | not null, foreign key |
| `pmessage_id`  | integer   | foreign key           |
| `channel_id`   | integer   | foreign key           |

* index on `owner_id not null`
* index on `channel_id not null`
* `belongs_to :channel`
* `belongs_to :message`




