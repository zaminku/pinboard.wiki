## `users`
| Column Name       | Data Type | Details                                        |
|-------------------|-----------|------------------------------------------------|
| `id`              | integer   | not null, primary key                          |
| `email`           | string    | not null, indexed, unique                      |
| `username`        | string    | not null, indexed, unique                      |
| `first_name`      | string    | not null, indexed                              |
| `last_name`       | string    | not null, indexed                              |
| `age`             | integer   | not null                                       |
| `gender`          | string    | limit 1, inclusion: [male, female, non-binary] |
| `bio`             | string    | 160 char limit                                 |
| `language`        | string    | not null                                       |
| `location`          | string    | not null                                       |
| `session_token`   | string    | not null, indexed, unique                      |
| `password_digest` | string    | not null                                       |
| `created_at`      | datetime  | not null                                       |
| `updated_at`      | datetime  | not null                                       |                                |

- index on `email`, unique
- index on `username`, unique
- index on `first_name`
- index on `last_name`
- index on `session_token`, unique

## `pins`
| Column Name        | Data Type | Details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `title`            | string    | not null, indexed              |
| `description`      | string    |                                |
| `destination_link` | string    |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

- `user_id` references `users`
- index on `user_id`
- index on `title`

## `boards`
| Column Name   | Data Type | Details                                         |
|---------------|-----------|-------------------------------------------------|
| `id`          | integer   | not null, primary key                          |
| `user_id`     | integer   | not null, indexed, foreign key                  |
| `name`        | string    | not null, indexed, unique in scope of `user_id` |
| `description` | string    | 500 char limit                                  |
| `created_at`  | datetime  | not null                                        |
| `updated_at`  | datetime  | not null                                        | 

- `user_id` references `users`
- index on `user_id`
- index on `name` 
- index on [`user_id`, `name`], unique

## `boards_pins`: Joins Table
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `pin_id`     | integer   | not null, indexed, foreign key |
| `board_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `pin_id` references `pins`
- `board_id` references `boards`
- index on `pin_id`
- index on `board_id`
- index on [`pin_id`, `board_id`]

## `followings`
| Column Name   | Data Type | Details                                                      |
|---------------|-----------|--------------------------------------------------------------|
| `id`          | integer   | not null, primary key                                        |
| `user_id`     | integer   | not null, indexed, foreign key                               |
| `follower_id` | integer   | not null, indexed, foreign key, unique in scope of `user_id` |
| `created_at`  | datetime  | not null                                                     |
| `updated_at`  | datetime  | not null                                                     |

- `user_id` references `users`
- `follower_id` references `users`
- index on `user_id`
- index on `follower_id`
- index on [`user_id`, `follower_id`]