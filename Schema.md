## `users`

| `column name` | `data type` | `details`               |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `projects`

| `column name` | `data type` | `details`               |
|------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `title`            | string    | not null, indexed, unique              |
| `description`      | text      | not null                               |
| `project_owner_id` | integer   | not null, indexed, unique, foreign key |
| `start_date`       | t.datetime  | not null                               |
| `end_date`         | t.datetime  | not null                               |

* `project_owner_id` references `users`
* index on `project_owner_id`

## `tasks`

| `column name` | `data type` | `details`               |
|-------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key                  |
| `title`       | string    | not null, indexed, unique              |
| `description` | text      | not null                               |
| `author_id`   | integer   | not null, indexed, unique, foreign key |
| `project_id`  | integer   | not null, indexed, unique, foreign key |
| `assignee_id` | integer   | not null, foreign key                  |
| `milestone`   | boolean   | not null                               |
| `completed`   | boolean   | not null                               |
| `start_date`  | t.datetime  |                                        |
| `end_date`    | t.datetime  | not null                               |

* `author_id`, assignee_id reference `users`
* `project_id` references `projects`
* index on `project_id, author_id`

## `teams`

| `column name` | `data type` | `details`               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `description` | string    |                       |
| `project_id`       | integer   | not null, unique, foreign key |
| `teammate_id`      | integer   | not null, foreign key         |

* `project_id` references `projects`
* `teammate_id` reference `users`