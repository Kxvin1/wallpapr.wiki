Schema of the PostgreSQL database

## Associations

``` diff

+ Users Table
  - Many to Many: User belongsToMany Image
  - One to Many: User hasMany Image
  - One to Many: User hasMany Favorite
  - One to Many: User hasMany Profile
  - One to Many: User hasMany Comment

+ Images Table
  - Many to Many: Image belongsToMany User
  - Many to One: Image belongsTo User
  - One to Many: Image hasMany Favorite

+ Comments Table
  - Many to One: Comment belongsTo User
  - Many to One: Comment belongsTo Profile

+ Profile Table
  - Many to One: Profile belongsTo User
  - One to Many: Profile hasMany Comment

- Favorites Table
  - Join Table for User/Images
  - Many to Many: Favorite belongsTo User
  - Many to Many: Favorite belongsTo Image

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
| tags          | array          | defaultValue = []    |
| favoritedCount| integer     |  not null, defaultValue = 0  |
* `userId` references `Users` table

## `Comments table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| commentText   | text        | not null  |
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

## `Favorites table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| imageId       | integer       | foreign key  |
* `userId` references `Users` table
* `imageId` references `Images` table