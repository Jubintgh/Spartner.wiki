![Database Schema](https://user-images.githubusercontent.com/78562233/125974597-422773a6-9c0e-4344-b698-0764d7edd3ce.png)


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
| about          | textarea  | not null                  |
| location       | string    | not null                  |
| gender         | string(10)| not null                  |
| coach          | boolean   | not null                  |
| fighter        | boolean   | not null                  |
| img_url        | string    | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |

## `answers`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| user_id            | integer   | not null, primary key     |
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
| created_at         | datetime  | not null                  |
| updated-at         | datetime  | not null                  |

## `likes`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| id.                | integer   | not null, primary key     |
| user_1_id          | integer   | not null, foreign key     |
| user_2_id          | integer   | not null, foreign key     |
| display            | boolean   | not null, default=true    |
| created_at         | datetime  | not null                  |
| updated-at         | datetime  | not null                  |

## `user_disciplines`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| user_id            | integer   | not null, primary key     |
| discipline_id      | integer   | not null, foreign key     |
| created_at         | datetime  | not null                  |
| updated-at         | datetime  | not null                  |

## `disciplines`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | not null, primary key     |
| discipline_name    | string    | not null                  |
| created_at         | datetime  | not null                  |
| updated-at         | datetime  | not null                  |

## `coaching_preferences`

|  column name       | data type | details                   |
|--------------------|-----------|---------------------------|
| user_id            | integer   | not null, primary key     |
| availability       | string    | not null                  |
| in_person          | boolean   | not null                  |
| created_at         | datetime  | not null                  |
| updated-at         | datetime  | not null                  |

* 'groupId' references the group table
* 'courseId' references the course table

Ref: "answers"."user_id" < "users"."id"
Ref: "users"."id" - "coaching_preferences"."user_id"
Ref: "users"."id" > "likes"."user_1_id"
Ref: "users"."id" > "likes"."user_2_id"
Ref: "users"."id" < "user_disciplines"."user_id"
Ref: "disciplines"."id" < "user_disciplines"."discipline_id"

Table disciplines {
  id int [pk, increment] // auto-increment
  discipline_name varchar
  created_at timestamp
  updated_at timestamp
}

Table coaching_preferences {
  user_id integer
  availability varchar
  in_person boolean
  created_at timestamp
  updated_at timestamp
}

Table likes {
  id int [pk, increment] // auto-increment
  user_1_id integer (foreign key)
  user_2_id integer (foreign key)
  display boolean (default true)
}

Table user_disciplines {
  user_id int
  discipline_id int
}


Ref: "answers"."user_id" < "users"."id"
Ref: "users"."id" - "coaching_preferences"."user_id"
Ref: "users"."id" > "likes"."user_1_id"
Ref: "users"."id" > "likes"."user_2_id"
Ref: "users"."id" < "user_disciplines"."user_id"
Ref: "disciplines"."id" < "user_disciplines"."discipline_id"