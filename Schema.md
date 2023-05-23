### Postgres Database Schema

## `users`
| **table name**    | **data type** | **details**                 |
|-------------------|---------------|-----------------------------|
| `id`              | `bigint`      | `not null, primary key`     |
| `username`        | `string`      | `not null, indexed, unique` |
| `email`           | `string`      | `not null, indexed, unique` |
| `password_digest` | `string`      | `not null`                  |
| `session_token`   | `string`      | `not null, indexed,unique`  |
| `created_at`      | `datetime`    | `not null`                  |
| `updated_at`      | `datetime`    | `not null`                  |

## `businesses`
| **column name** | **data type** | **details**            |
|-----------------|---------------|------------------------|
| `id`            | `bigint`      | `notnull, primary key` |
| `name`          | `string`      | `not null`             |
| `city`          | `string`      | `not null`             |
| `state`         | `string`      | `not null`             |
| `zip_code`      | `string`      | `not null`             |
| `phone_number`  | `string`      | `not null`             |
| `price_range`   | `string`      | `not null`             |
| `category`      | `string`      | `not null`             |
| `created_at`    | `string`      | `not null`             |
| `updated_at`    | `string`      | `not null`             |