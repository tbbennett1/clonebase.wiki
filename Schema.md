## `Users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`first_name` | string | not null
`last_name` | string | not null
`state` | char(2) | not null
`dob` | date | optional
`address` | string | optional
`country` | string | optional
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `Coins`
column name     | data type | details
----------------|-----------|---------------
`id` | integer | not null, primary key
`symbol` | char(3) | not null
`name` | string | not null
`market_cap` | float | not null
`description` | text | not null
`image_url` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `Prices`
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

## `Portfolio`
column name | data type | details
------------|-----------|---------
`id` | integer | not null, primary key
`total_value_USD` | float | not null
`user_id` | integer | not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `Portfolio-Coins`
column name | data type | details
------------|-----------|---------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`coin_id` | integer | not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `Following`
column name | data type | details
------------|-----------|---------
`id` | integer | not null, primary key
`coin_id` | string | not null, foreign key
`user_id` | integer | not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null