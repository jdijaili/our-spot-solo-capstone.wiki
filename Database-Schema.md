![Screen Shot 2022-02-15 at 4 25 19 PM](https://user-images.githubusercontent.com/85316372/154172799-a8c1f7ef-5384-46ab-8ff0-52485da1f17f.png)

## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar | not null, unique |
| email | varchar | not null, unique |
| hashedPassword | varchar | not null |

## `parks`
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name | varchar | not null |
| city | varchar | not null |
| state | varchar | not null |
| description | text | not null |
| imageURL | varchar | not null |

## `park_photos`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| parkId | integer | not null |
| imageURL | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `parkId` references `parks` table


## `lists`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| title | varchar | not null |
| description | text | |
* `userId` references `users` table

## `parkListJoin`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| parkId | integer | not null |
| listId | integer | not null |
| notes | text | |
* `parkId` references `parks` table
* `listId` references `list` table

## `comments`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| parkId | integer | not null |
| userId | integer | not null |
| reply | integer | |
| commentText | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `parkId` references `parks` table
* `userId` references `users` table

## `favorites`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| parkId | integer | not null |
* `userId` references `users` table
* `parkId` references `parks` table

