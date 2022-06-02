![GameVault Schema Diagram](https://user-images.githubusercontent.com/6596778/171747634-393071a6-73f1-45d3-bfb8-1ba3adf60c70.png)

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
| bio      | text         | null     |               |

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