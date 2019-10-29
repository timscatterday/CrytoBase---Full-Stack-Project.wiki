# Users

| Column Name       | data type | details                  |
|-------------------|-----------|--------------------------|
| `id`              | integer   | not null, primary key    |
| `username`        | string    | not null, indexed unique |
| `email`           | string    | not null, indexed unique |
| `password digest` | string    | not null                 |
| `session token`   | string    | not null, indexed unique |
| `created at`      | datetime  | not null                 |
| `updated at`      | datetime  | not null                 |

# Answers

| Column Name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `body`        | string    | not null              |
| `question_id` | integer   | not null              |
| `user_id`     | integer   | not null              |

# Comments

| Column Name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `body`      | string    | not null              |
| `answer_id` | integer   | not null              |
| `user_id`   | integer   | not null              |

# Questions

| Column Name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `body`      | string    | not null              |
| `topic_id`  | integer   | not null              |
| `user_id`   | integer   | not null              |

# Topics

| Column Name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null              |