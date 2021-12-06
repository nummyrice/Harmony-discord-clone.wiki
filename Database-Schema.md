<p align="center">
  <a href="https://dbdiagram.io/d/61a800a98c901501c0dc4ebb" target="_blank"><img src="https://user-images.githubusercontent.com/16979047/144331368-4b143026-bdb1-4981-9fc3-e917eb7b1aae.png"
  alt="Database Scheme"/></a>
  <br>
  <em>(Click on image for link to dbdiagram.io) </em>
</p>

***

### Users

| column name     | data type | details          |
|-----------------|-----------|------------------|
| id              | integer   | not null, pk     |
| username        | varchar   | not null, unique |
| email           | varchar   | not null, unique |
| hashed_password | bytea     | not null         |
| profile_image   | varchar   |                  |
| created_at      | timestamp | not null         |
| updated_at      | timestamp | not null         |


### Members

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| user_id     | integer   | not null, fk |
| server_id   | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `user_id` references `Users` table
* `server_id` references `Drinks` table


### Servers

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| image_url   | varchar   |              |
| private     | boolean   | not null     |
| owner_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table

### Channels

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| server_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table


### Messages

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| content     | varchar   | not null     |
| channel_id  | integer   | not null, fk |
| owner_id    | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `channel_id` references `Servers` table
* `owner_id` references `Users` table