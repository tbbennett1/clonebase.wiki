## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `coins`
column name     | data type | details
----------------|-----------|---------------
`id` | integer | not null, primary key
`name` | string | not null
`market_cap` | float | not null
`description` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `prices`
column name     | data type | details
----------------|-----------|---------------
`coin_id` | integer | not null, primary key
`open` | float | not null
`close` | float | not null
`high` | float | not null
`low` | float | not null
`price_date` | date | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `portfolio`
column name | data type | details
------------|-----------|---------
`id` | integer | not null, primary key
`amount_USD` | float | not null
`coin_id` | string | not null, foreign key
`user_id` | integer | not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null