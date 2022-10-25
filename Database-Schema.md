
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


## `Products`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| description | string    | not null                  |
| price       | integer   | not null                  |
| userId      | integer   | not null                  |
| category    | string    | not null                  |
| highlight   | string    | not null                  |
| previewImage| string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `Reviews`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| review      | string    | not null                  |
| stars       | integer   | not null                  |
| productId   | integer   | not null                  |
| reviewImg   | string    | not null                  |
| userId      | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `CartItem`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null                  |
| productId   | integer   | not null                  |
| quantity    | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `Images`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| url         | string    | not null                  |
| productId   | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

