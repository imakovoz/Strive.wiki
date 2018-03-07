# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `firstname`       | string    | not null                  |             
| `lastname`        | string    | not null                  |             
| `photo_id`        | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
  
## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `author_id`          | integer   | not null, indexed, foreign key |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `privacy`            | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`  
  
## `workouts`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `distance`        | string    | not null                       |
| `distance_uom`    | string    | not null                       |
| `duration`        | string    | not null                       |
| `elevation`       | string    | not null                       |
| `elevation_uom`   | string    | not null                       |
| `date`            | datetime  | not null                       | 
| `activity`        | string    | not null                       |
| `subactivity`     | string    |                                |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  

## `routes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `workout_id`         | integer   | not null, indexed, foreign key |
| `title`              | string    | not null                       |
| `description`        | text      | not null                       |
| `estimated_duration` | integer   | not null                       |
| `distance`           | integer   | not null                       |
| `elevation_gain`     | integer   | not null                       |


+ `workout_id` references `workouts`  

  