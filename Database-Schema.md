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


### `workspace_users`

| Column Name    | Data Type | Details                       |
|----------------|-----------|-------------------------------|
| `id`           | integer   | not null, primary key         |
| `user_id`      | integer   | not null, foreignKey          |
| `workspace_id` | integer   | not null, foreignKey          |
| `title`        | string    |                               |
| `status`       | string    |                               |
| `role`         | string    | not null                      |

* index on `user_id, workspace_id, unique: true`
* `belongs_to user`
* `has_many members`
* `has_many channels`

* `status` can be from a list of options
* `role` can be one of `[admin, member, owner]`


### `workspaces`

| Column Name      | Data Type | Details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `owner_id`       | integer   | not null, indexed, foreignKey |
| `name`           | integer   | not null, unique              |
| `url`            | string    |                               |
| `workspace_icon` | string    |                               |

* index on `owner_id`
* index on `name unique`


### `channels`

| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `owner_id`     | integer   | not null, foreign Key |
| `name`         | integer   | not null, unique      |
| `workspace_id` | integer   | not null, foreign key |
| `description`  | string    |                       |

* index on `workspace_id name unique`
* index on `owner_id`

### `channel_members`

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `channel_id` | integer   | not null, foreign Key |
| `member_id`  | integer   | not null, foreign key |
| `role`       | string    | not null              |

* index on `channel_id member_id unique`
* role can be on of ['admin', 'owner', 'member']

### `messages`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `context`      | string    | not null              |
| `sender_id`    | integer   | not null, foreign key |
| `type`         | string    | not null              |
| `recipient_id` | integer   | foreign key           |
| `channel_id`   | integer   | foreign key           |
| `message_id`   | integer   | foreign key           |

* index on `sender_id not null`
* index on `recipient_id`
* `type` should be on e of `['ChannelMessage', 'DirectMessage', 'ThreadMessage']`


