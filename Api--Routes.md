# API Routes

## Splash
This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.

* GET /

## Auth/Users

Users can sign up, log in, or log in as demo user.

* GET /signup
* POST /signup
* GET /login
* POST /login

## Posts

* GET /posts : get a list of all posts
* GET /posts/:postId : get one post 
* POST /posts : add a new post
* PUT /post/:postId: edit details of a post
* DELETE /post/:postId: delete a post



## Comments
* GET /comments:  get all comments for post
* POST /comments: add a new comment 
* PUT /comment/:commentId: edit details of a comment 
* DELETE /comment/:commentId: delete comment 


## Tags
* GET /togs : get all tags 
* GET /tags/:tagId: get all post associated  with this tag
* POST /tags: add a new tag

## Likes
* GET /likes : get all likes for post
* GET /likes/?  : get all your liked posts 
* POST /likes: liked  post 
* DELETE /likes/:likeId : unlike post


## Followers/ Follows
* GET /followers : get all followers
* GET /follows : get all follows 
* POST /follows:  follow  other user
* DELETE /follows/:follows :  unfollow user 

