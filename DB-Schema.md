
![Copy of Untitled Diagram2](https://user-images.githubusercontent.com/95830774/167501511-9243fe27-e5ed-4436-b291-b86e295c4b63.jpg)



# **Database Schema**

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_name      | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashed_password| string    | not null                  |
| created_at     | timestamp |                           |
| updated_at     | timestamp |                           |


## `Posts`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id.       | integer   | not null, foreign key     |        
| description    | string    |                           |
| created_at     | timestamp |                           |
| updated_at     | timestamp |                           |


## `Photos_in_Post`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| photo_id       | integer   | not null , foreign key    |
| post_id        | integer   | not null, foreign key     |


## `Photos`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id.            | integer   | not null, primary key     |
| user_id        | integer   | not null , foreign key    |
| photo_url      | String    | not null.                 |  
 

## `Comments`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id.       | integer   | not null, foreign key     |        
| post_id.       | integer   | not null, foreign key     |
| comment.       | string    | not null                  |
| created_at     | timestamp |                           |
| updated_at     | timestamp |                           |

## `Tagged_post`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| tag_id         | integer   | not null ,foreign key     |
| post_id        | integer   | not null, foreign key     |

## `Tags`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| tag_name       | string    | not null.                 |  


## `Likes`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| user_id        | integer   | not null , foreign key    |
| post_id        | integer   | not null, foreign key     |    



## `Follows`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| follower_id    | integer   | not null , foreign key    |
| followed_id    | integer   | not null, foreign key     |  

  
