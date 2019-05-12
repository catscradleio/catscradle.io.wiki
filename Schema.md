# Database Schema (Using Mongo)

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `cradles`         | array    | array of id's |
| `friends`         | array     | array of id's               |
| `session_token`   | string    | not null, indexed, unique |
| `date`            | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `cradle`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `creator_id`         | integer   | not null, primary key    
| `title`           | string    | 
| `date`            | datetime  | not null                  |
| `update`          | datetime  | not null                  |

+ index on `creator_id`







