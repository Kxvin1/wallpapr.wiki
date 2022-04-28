Schema of the PostgreSQL database

## Associations

``` diff

+ Users Table
  - fill in
  - fill in

+ Images Table
  - fill in
  - fill in

+ Comments Table
  - fill in
  - fill in

+ Favorites Table
  - fill in
  - fill in

+ Profile Table
  - fill in
  - fill in

```

## `Users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(3, 256)    | unique, not null |
| email         | string(3, 30)    | unique, not null |
| hashedPassword| string.binary | unique, not null |
* username, `unique: true`
* email, `unique: true`

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| imageURL      | string        |   not null |
| tags          | array          | not null, defaultValue = []    |
| favoritedCount| integer     |  not null, defaultValue = 0  |
* `userId` references `Users` table

## `Favorites table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| imageId       | integer       | foreign key  |
* `userId` references `Users` table
* `imageId` references `Images` table

## `Comments table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| commentText   | string        | not null  |
| rating        | integer       | not null  |
* `userId` references `Users` table

## `Profiles table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| fullName      | string        |   not null |
| location      | string        |   not null |
| avatar        | string        |   defaultValue = "default-avatar.jpg" |
| biography     | text          |   not null |
* `userId` references `Users` table