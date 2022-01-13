## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    |                           |
| `last_name`       | string    |                           |
| `short_bio`       | text      |                           |
| `pronouns`        | string    |                           |
| `display_name`    | string    |                           |
| `age`             | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `username, unique: true`
* `display_name` is used internally for design purposes- it is set to first name/last name if provided, otherwise username

## `boards`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `name`        | string    | not null                       |
| `description` | text      |                                |
| `private`     | boolean   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `owner_id` (references `users` table)

## `pins`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `owner_id`         | integer   | not null, indexed, foreign key |
| `title`            | string    | not null                       |
| `alt_text`         | text      |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `owner_id` (references `users` table)
* corresponding image will be managed via AWS ActiveStorage association

## `boards-pins`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `pin_id`     | integer   | not null, indexed, foreign key |
| `board_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `[board_id, pin_id], unique: true`
* index on `pin_id` 

## `follows`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followable_type` | string    | not null, indexed              |
| `followable_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `[followable_type, followable_id]`
* polymorphic association: `followable_type`/`followable_id` can reference a follow on either a `board` or a `user`
