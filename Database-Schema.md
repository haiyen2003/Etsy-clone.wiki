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


##