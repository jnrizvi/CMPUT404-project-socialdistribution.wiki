The following API endpoints can be used to access the **Konnect** server.

## Register

#### `api/auth/register`

1. [**POST** will handle creating a user](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Register)

## Login

#### `api/auth/login`

1. [**POST** will handle a user login](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Login) 

## Author

#### `author/<str:id>/`

1. [**GET** an author's profile by ID](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Author-API#get-authorstrid)
2. [**POST** update an author's profile](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Author-API#post-authorstrid)

#### `authors`

1. [**GET** all author's on the server](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/List-Local-Authors)

#### `authors?more=True`

1. [**GET** all author's on all servers](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/List-Local-and-Remote-Authors)

## Post

#### `author/<str:author_id>/posts/`
1. [**GET** will return all posts by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#get-authorstrauthor_idposts)
2. [**POST** will create a new post for the given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#post-authorstrauthor_idposts)

#### `author/<str:author_id>/posts/<str:id>/`

1. [**GET** will return a specific post by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#get-authorstrauthor_idpostsstrid)
2. [**POST** will update a specific post by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#post-authorstrauthor_idpostsstrid)
3. [**DELETE** will delete a specific post by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#delete-authorstrauthor_idpostsstrid)
4. [**PUT** will create a post for a specific post ID by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#put-authorstrauthor_idpostsstrid)

#### `author/<str:author_id>/inbox`

1. [**POST** will create a post to a specific author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Likes-API#get-authorstrauthor_idliked)



## Comments

#### `author/<str:author_id>/posts/<str:post_id>/comments`

1. [**GET** will return all of the comments for a given post](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Comments-API#get-authorstrauthor_idpostsstrpost_idcomments)
2. [**POST** will create a comment for a given post](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Comments-API#post-authorstrauthor_idpostsstrpost_idcomments)

## Likes

#### `author/<str:author_id>/post/<str:post_id>/likes`

1. [**GET** will return all of the likes for a given post](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Likes-API#get-authorstrauthor_idpoststrpost_idlikes)

#### `author/<str:author_id>/post/<str:post_id>/comments/<str:comment_id>/likes`

1. [**GET** will return all of the likes for a given comment](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Likes-API#get-authorstrauthor_idpoststrpost_idcommentsstrcomment_idlikes)

#### `author/<str:author_id>/liked`

1. [**GET** will return all objects that an author liked](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Likes-API#get-authorstrauthor_idliked)

## Follows

#### `author/<str:author_id>/followers`

1. [**GET** will return a list of followers for a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Follower-API#get-authorstrauthor_idfollowers)

#### `author/<str:author_id>/followers/<str:foreign_id>`

1. [**GET** will check if the foreign author is following the given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Follower-API#get-authorstrauthor_idfollowersstrforeign_id)

2. [**PUT** will create set the foreign author to follow the given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Follower-API#put-authorstrauthor_idfollowersstrforeign_id)

3. [**DELETE** will delete the follow of a foreign author to the given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Follower-API#delete)

## Friends

#### `author/<str:author_id>/friends`

1. [**GET** will return a list of friends for a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Friends#get-authorstrauthor_idfollowersstrforeign_id)

## Inbox

#### `author/<str:author_id>/inbox`

1. [**GET** will return all of the inbox items for a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Inbox-API#list)

2. [**POST** will create a new inbox item for a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Inbox-API#create)