# Database Schema

## **`users`**

| column_name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `email`         | string    | not null, indexed, unique |
| `pw_digest`     | string    | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many: :likes`, references `likes`
+ `has_many: :videos`, references `videos`
+ `has_many: :comments`, references `comments`

## **`videos`**

| column_name   | data type | details               		 |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key 		 |
| `title`       | string    | not null              		 |
| `description` | text      | not null              		 |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null              		 |
| `updated_at`  | datetime  | not null              		 |

+ index on `author_id`
+ `belongs_to: :user` by `author_id`, references `users`
+ `has_many: :comments` 
+ `has_many: :likers` 

## **`likes`**

| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `video_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `[:video_id, :user_id], unique: true`
+ `belongs_to: :user` by `user_id`, references `users`
+ `belongs_to: :video` by `video_id`, references `videos`

## **`dislikes`**

| column_name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null              |
| `video_id`   | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

+ index on `[:video_id, :user_id], unique: true`
+ `belongs_to: :user` by `user_id`, references `users`
+ `belongs_to: :video` by `video_id`, references `videos`


## **`comments`**

| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `video_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `author_id`, `video_id`
+ `belongs_to: :author` by `author_id`, references `users`
+ `belongs_to: :video` by `video_id`, references `videos`


## **`search`**

| column_name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `body`      | text      | not null              |