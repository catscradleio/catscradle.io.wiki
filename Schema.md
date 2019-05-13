# Database Schema (Using Mongo)

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `cradles`        | array    | array of cradle ids |
| `email`           | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| `date`            | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `cradles`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `creator_id`         | integer   | not null, primary key    
| `title`           | string    | 
| `sequence`           | array    | sequence of steps to build|
| `date`            | datetime  | not null                  |
| `update`          | datetime  | not null                  |

+ index on `creator_id`







