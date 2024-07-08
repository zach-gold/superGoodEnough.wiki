
![cragClone (1)](https://github.com/zach-gold/superGoodEnough/assets/149079213/a31fd7b5-a2eb-4be9-a41e-8cb2ea251576)


# **Database Schema**

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| username          | string    | not null, unique          |
| email             | string    | not null, unique |
| password_hash     | string    | not null                  |
| first_name        | string    |                           |
| last_name         | string    |                           |
| bio               | text      |                           |
| profile_picture_url | text    |                           |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `routes`

| column name       | data type | details                           |
|-------------------|-----------|-----------------------------------|
| id                | integer   | not null, primary key             |
| name              | string    | not null                          |
| grade             | string    |                                   |
| location          | string    |                                   |
| area_id           | integer   | foreign key references climbing_areas(id) |
| description       | text      |                                   |
| created_by        | integer   | not null, foreign key references users(id) |
| created_at        | datetime  | not null                          |
| updated_at        | datetime  | not null                          |

## `ascents`

| column name       | data type | details                           |
|-------------------|-----------|-----------------------------------|
| id                | integer   | not null, primary key             |
| user_id           | integer   | not null, foreign key references users(id) |
| route_id          | integer   | not null, foreign key references routes(id) |
| date              | datetime  | not null                          |
| style             | string    |                                   |
| notes             | text      |                                   |
| created_at        | datetime  | not null                          |
| updated_at        | datetime  | not null                          |

## `climbing_areas`

| column name       | data type | details                           |
|-------------------|-----------|-----------------------------------|
| id                | integer   | not null, primary key             |
| name              | string    | not null                          |
| parent_id         | integer   | foreign key references climbing_areas(id) |
| description       | text      |                                   |
| created_by        | integer   | not null, foreign key references users(id) |
| created_at        | datetime  | not null                          |
| updated_at        | datetime  | not null                          |

## `follows`

| column name       | data type | details                           |
|-------------------|-----------|-----------------------------------|
| id                | integer   | not null, primary key             |
| follower_id       | integer   | not null, foreign key references users(id) |
| followee_id       | integer   | not null, foreign key references users(id) |
| created_at        | datetime  | not null                          |

## `comments`

| column name       | data type | details                           |
|-------------------|-----------|-----------------------------------|
| id                | integer   | not null, primary key             |
| user_id           | integer   | not null, foreign key references users(id) |
| route_id          | integer   | foreign key references routes(id) |
| ascent_id         | integer   | foreign key references ascents(id) |
| content           | text      | not null                          |
| created_at        | datetime  | not null                          |
| updated_at        | datetime  | not null                          |
