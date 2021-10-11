### migration/seeding sequence[place holder]
    * users
    * albums
    * images
    * comments

## `users`
| column name     | data type    | details               
| --------------- | ------------ | --------------------
| id              | int          | pk, not null, unique  
| userName        | varchar(50)  | not null, unique      
| email           | varchar(255) | not null, unique      
| hashed_password | varchar(255) | not null              
| created_at      | timestamp    | not null.             
| updated_at      | timestamp    | not null.             

## `albums`
| column name   | data type   | details             
| ------------- | ----------- | ------------------- 
| id            | int         | pk, not null, unique  
| userId        | int         | fk, references users table(id), not null 
| coverImageUrl | text        | not null
| title         | text        | not null
| created_at    | timestamp   | not null 
| updated_at    | timestamp   | not null 

* userId is foreign key, references user table(id), relation is one to many 
  * One album belongs to one user
  * One user has many albums

## `images`
| column name | data type.   | details 
| ----------- | ------------ | ------------- 
| id          | int          | pk, not null, unique  
| userId      | int          | fk, references users table(id), not null 
| albumId     | int          | fk, references albums table(id), not null 
| imageUrl    | text         | not null  
| description | text         |
| created_at  | timestamp    | not null 
| updated_at  | timestamp    | not null 

* userId is foreign key, references user table(id), relation is one to many 
  * One image belongs to one user
  * One user has many images
* albumId is foreign key, references albums table(id), relation is one to many 
  * One image belongs to one album
  * One album has many images

## `comments`
| column name | data type | details 
| ----------- | --------- | ------------- 
| id          | int       | pk, not null, unique  
| userId      | int       | fk, references users table(id), not null 
| imageId     | int       | fk, references answers table(id), not null 
| comments    | text      | not null  
| created_at  | timestamp | not null 
| updated_at  | timestamp | not null 

* userId is foreign key, references user table(id), relation is one to many 
  * One comment belongs to one user
  * One user has many comments
* imageId is foreign key, references images table(id), relation is one to many 
  * One comment belongs to one image
  * One image has many comments