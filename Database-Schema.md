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
| column name | data type | details             
| ----------- | --------- | ------------------- 
| id          | int       | pk, not null, unique  
| userId      | int       | fk, references users table(id), not null 
| title.      | text.     | not null, max length 1000 
| created_at  | timestamp | not null 
| updated_at  | timestamp | not null 

* user_id is foreign key, references user table(id), relation is one to many 
  * One question belongs to one user
  * One user has many questions

## `images`
| column name | data type | details 
| ----------- | --------- | ------------- 
| id          | int.      | pk, not null, unique  
| userId      | int       | fk, references users table(id), not null 
| albumId     | int       | fk, references questions table(id), not null 
| imageUrl    | text      | not null  
| content.    |
| created_at  | timestamp | not null 
| updated_at  | timestamp | not null 

* user_id is foreign key, references user table(id), relation is one to many 
  * One answer belongs to one user
  * One user has many answers
* question_id is foreign key, references question table(id), relation is one to many 
  * One answer belongs to one question
  * One question has many answers

## `comments`
| column name | data type | details 
| ----------- | --------- | ------------- 
| id          | int       | pk, not null, unique  
| userId      | int       | fk, references users table(id), not null 
| imageId     | int       | fk, references answers table(id), not null 
| comments    | text      | not null  
| created_at  | timestamp | not null 
| updated_at  | timestamp | not null 

* user_id is foreign key, references user table(id), relation is one to many 
  * One comments belongs to one user
  * One user has many comments
* answer_id is foreign key, references answers table(id), relation is one to many 
  * One comment belongs to one answer
  * One answer has many comments