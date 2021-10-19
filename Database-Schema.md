# Database Schema
## `users`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   firstName    | String      | not null  |
| lastName | String      | not null    |
|   username    | String      | not null  |
| email | String      | not null, unique    |
| hashedPassword | String      | not null    |
| superuser | Boolean | not null  |
| profile_id | Integer | not null, foreign key  |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* email `unique: true`
* `profile_id` references `profile` table
 
## `services`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|  videoURL  | String  | not null, unique  |
| serviceDay | String      | not null    |
| user_id | int  | not null, foreign key  |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table


 
## `comments`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   text    |String|  not null |
|  user_id |    Integer   |  not null, foreign key   |
|  announcement_id |    Integer   |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table
* `announcement_id` references `announcements` table


## `reply`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   text    |String|  not null |
|  user_id |    Integer   |  not null, foreign key   |
|  comment_id |    Integer   |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table
* `comment_id` references `comments` table

 
## `events`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | Integer | not null, primary key |
| imageURL |   String  |  allow null   |
| imageURLTwo |   String  |  allow null   |
| imageURLTWo |   String  |  allow null   |
| title |   String  |  not null   |
| description |   String  |  not null   |
| startDate |   Timestamp  |  not null   |
| endDate |   Timestamp  |  not null   |
| startTime |   Timestamp  |  not null   |
| endTime |   Timestamp  |  not null   |
| user_id |   Integer    |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `user_id` references `users` table

 
## `announcements`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   imageURL    |   String    |  allow null |
|   title    |   String    |  not null |
|   description    |   String    |  not null |
| user_id |  Integer |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table

 
## `bookings`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
| ceremony_type | String | not null  |
| firstName | String | not null  |
| lastName | String | not null  |
| home_church | String | not null  |
| bookingDay | String | not null  |
| bookingTime | String | not null  |
| userId | Integer |  not null, foreign key   |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table

 
## `profile`
 
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
| profilePicture  | String | not null |
| location  | String | not null |
|  home_church  |  String  |  not null |
|  bio  |  String  |  not null |
| user_id |    Integer   |   not null, foreign key  |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table
