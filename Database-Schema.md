[My Database Schema](https://dbdiagram.io/d/605e3705ecb54e10c33d79a3)

# Users

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|    username | string     | not null, unique  |
| email |  string | not null, unique|
| hashedPassword | string.binary | not null
| created_at | datetime | not null|
| updated_at | datetime | not null|

# Photos
| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|  photo_url |  string    | not null, unique|
|  title |  string    | not null |
|  description |  text | |
| userId      |  integer   | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

# Albums
| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|  title |  string    | not null |
|  description |  text | not null |
| photoId |  integer   | not null, foreign Key |
| userId      |  integer   | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

# tags
| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|  tag_name |  string    | not null, unique |
| photoId |  integer   | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

# comments
| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|  description |  text | not null |
| photoId |  integer   | not null, foreign Key |
| userId |  integer   | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|