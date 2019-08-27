## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

## `portfolio`
column name | data type | details
------------|-----------|---------
`id` | `integer` | not null, primary key
`asset' | `string' | not null, unique
`user_id` | `integer` | not null, foreign key