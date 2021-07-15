![Database Schema](https://user-images.githubusercontent.com/78562233/125872076-dd93c235-5dfe-4998-a413-149ffda14b9d.png)

## `users`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |

## `round`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| courseId     | integer   | not null                  |
| groupId   | integer   |       not null                    |
| ruleset   | string(35)  |                           |
| startTime  | datetime   |        not null                   |
| holes      | numeric  | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |

* 'groupId' references the group table
* 'courseId' references the course table