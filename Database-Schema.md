![Database-Schema](https://user-images.githubusercontent.com/78562233/126364334-ffaafa73-9bec-44f7-8368-2fe8130b71f0.png)


## `users`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| first_name     | string(30)| not null                  |
| last_name      | string(30)| not null                  |
| username       | string(50)| not null, unique          |
| email          | string(50)| not null, unique          |
| hashedPassword | string    | not null                  |
| age            | int       | not null                  |
| location       | string    | not null                  |
| gender         | integer.  | not null                  |
| is_coach       | boolean   | not null                  |
| img_url        | string    | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |

* `id` references `likes.user_1_id`
* `id` references `likes.user_2_id`

## `answers`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| user_id            | integer   | not null, primary key     |
| about              | textarea  | not null                  |
| weight_class       | string(20)| not null                  |
| reach              | integer   | not null                  |
| professional_level | string(15)| not null                  |
| current_record     | string    | not null                  |
| previous_titles    | string    | nullable                  |
| fav_rocky_fighter  | string    | nullable                  |
| walkout_song       | string    | nullable                  |
| vaccinated         | boolean   | nullable                  |
| nickname           | string    | nullable                  |
| religion           | string    | nullable                  |
| offspring          | string    | nullable                  |
| pets               | string    | nullable                  |
| availability       | string    | not null                  |
| in_person          | boolean   | not null                  |
| rate               | integer   | not null                  |
| created_at         | datetime  | not null                  |
| updated-at         | datetime  | not null                  |

* `user_id` references `users.id`

## `likes`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| id.                | integer   | not null, primary key     |
| user_1_id          | integer   | not null, foreign key     |
| user_2_id          | integer   | not null, foreign key     |
| display            | boolean   | not null, default=true    |
| created_at         | datetime  | not null                  |
| updated-at         | datetime  | not null                  |
`
