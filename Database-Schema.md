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
| gender         | string    | not null                  |
| coach          | boolean   | not null                  |
| fighter        | boolean   | not null                  |
| img_url        | string    | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |

## `answers`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| courseId       | integer   | not null                  |
| groupId        | integer   | not null                  |
| ruleset        | string(35)|                           |
| startTime      | datetime  | not null                  |
| holes           | numeric  | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |

* 'groupId' references the group table
* 'courseId' references the course table


// Creating tables
Table users {
  id int [pk, increment] // auto-increment
  first_name varchar(30)
  last_name varchar(30)
  username varchar(50, unique)
  email varchar(50, unique)
  hashed_password varchar
  age integer
  location varchar
  gender varchar
  coach boolean
  fighter boolean
  img_url varchar
  created_at timestamp
  updated_at timestamp
}

Table answers {
  user_id integer
  weight_class varchar(20)
  reach integer
  professional_level varchar(15)
  current_record varchar(default 0-0-0)
  previous_titles varchar (nullable)
  fav_rocky_fighter varchar (nullable)
  walkout_song varchar (nullable)
  vaccinated boolean
  nickname varchar (nullable)
  religion varchar (nullable)
  offspring varchar (nullable)
  pets varchar (nullable)
  created_at timestamp
  updated_at timestamp
}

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