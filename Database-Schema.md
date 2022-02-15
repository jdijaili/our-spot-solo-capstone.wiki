![Screen Shot 2022-02-15 at 10 01 18 AM](https://user-images.githubusercontent.com/85316372/154121603-d1713385-6bbc-4bf1-b994-c12217c1d8e3.png)

## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar | not null, unique |
| email | varchar | not null, unique |
| hashedPassword | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `parks`
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name | varchar | not null |
| city | varchar | not null |
| state | varchar | not null |
| description | text | not null |
| imageURL | varchar | not null |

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

