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

# Wallet

| Column Name | data type | details               |
|-------------|-----------|-----------------------|
| `asset`     | string    | not null, primary key |
| `amount`    | integer   | not null              |
| `user_id`   | integer   | not null              |

`user_id` represents user

# Crypto Assets

| Column Name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `name`      | string    | not null              |
| `symbol`    | string    | not null              |
| `price`     | integer   | not null              |

# Watchlist

| Column Name | data type | details  |
|-------------|-----------|----------|
| `user_id`   | integer   | not null |
| `asset_id`  | integer   | not null |

`user_id` represents user
`asset_id` represent Cryptocurrency asset

