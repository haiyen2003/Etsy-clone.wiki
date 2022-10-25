
![image](https://user-images.githubusercontent.com/97923766/197322018-0359508b-25ef-4309-bdc9-79c7bdef306f.png)


## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName   | string    | not null                  |
| lastName    | string    | not null                  |
| username    | string    | not null, unique          |
| email       | string    | not null, unique          |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `Questions`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| content     | string    | not null                  |
| topicId     | integer   |                           |
| userId      | integer   | not null                  |
| image       | string    |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `Answers`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| content     | string    | not null                  |
| questionId  | integer   | not null                  |
| image       | string    |                           |
| userId      | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `Upvotes`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| questionId  | integer   | not null                  |
| answerId    | integer   | not null                  |
| userId      | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `Topics`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `Followers`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null                  |
| followerId  | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
