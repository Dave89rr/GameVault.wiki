![GameVault Schema Diagram](https://user-images.githubusercontent.com/96565654/171316532-6ea98e7a-b0cc-4b2d-9fd1-5b2ebeb91097.jpg)

## `Game Genres`

| Column | Type        | Nullable | Miscellaneous |
| ------ | ----------- | -------- | ------------- |
| id     | integer     | not null | Primary Key   |
| name   | varchar(50) | not null |               |


## `Played Statuses`

| Column | Type        | Nullable | Miscellaneous |
| ------ | ----------- | -------- | ------------- |
| id     | integer     | not null | Primary Key   |
| status | varchar(50) | not null |               |

## `Users`

| Column   | Type         | Nullable | Miscellaneous |
| -------- | ------------ | -------- | ------------- |
| id       | integer      | not null | Primary Key   |
| username | varchar(50)  | not null |               |
| email    | varchar(250) | not null |               |
| password | varchar(250) | not null |               |
| icon     | varchar(250) | not null |               |

## `Games`

| Column       | Type         | Nullable | Miscellaneous             |
| ------------ | ------------ | -------- | ------------------------- |
| id           | integer      | not null | Primary Key               |
| name         | varchar(250) | not null |                           |
| publisher    | varchar(250) | not null |                           |
| release_date | date         | not null |                           |
| synopsis     | text         | not null |                           |
| img_icon_url | varchar(64)  | not null |                           |
| genre_id     | int          | not null | Foreign Key (Game Genres) |

## `Collections`

| Column      | Type        | Nullable | Miscellaneous      |
| ----------- | ----------- | -------- | ------------------ |
| id          | integer     | not null | Primary Key        |
| user_id     | integer     | not null | ForeignKey (Users) |
| description | text        | null     |                    |
| name        | varchar(25) | not null |                    |

## `Reviews`

| Column  | Type         | Nullable | Miscellaneous      |
| ------- | ------------ | -------- | ------------------ |
| id      | integer      | not null | Primary Key        |
| game_id | integer      | not null | ForeignKey (Games) |
| user_id | integer      | not null | ForeignKey (Users) |
| content | varchar(250) | not null |                    |
| stars   | integer      | not null |                    |


## `Vaults`

| Column           | Type    | Nullable | Miscellaneous                |
| ---------------- | ------- | -------- | ---------------------------- |
| id               | integer | not null | Primary Key                  |
| game_id          | integer | not null | ForeignKey (Games)           |
| played_status_id | integer | not null | ForeignKey (Played Statuses) |
| collection_id    | integer | not null | ForeignKey (Collections)     |