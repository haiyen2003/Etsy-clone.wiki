
![](https://files.slack.com/files-pri/T03GU501J-F047NKPCDL3/image.png)


## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| email       | string    | not null, unique          |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `Products`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| about       | string    | not null                  |
| description | string    | not null                  |
| price       | integer   | not null                  |
| ownerId     | integer   | not null                  |
| category    | string    | not null                  |
| highlights  | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `ProductReviews`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| review      | string    | not null                  |
| stars       | integer   | not null                  |
| productId   | integer   | not null                  |
| reviewImg   | string    | not null                  |
| ownerId     | integer   | not null                  |
| category    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `Cart`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null                  |
| productId   | integer   | not null                  |
| quantity    | integer   | not null                  |

## `Images`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| url         | string    | not null                  |
| productId   | integer   | not null                  |