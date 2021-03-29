The following API endpoints can be used to access the **Konnect** server.

## Register API

1. [**POST** will handle creating a user](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Register-API#endpoints): `api/auth/register`

## Login API

1. [**POST** will handle a user login](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Login-API#endpoints): `api/auth/login`

## Author API

1. [**GET** an author's profile by ID](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Author-API#get-authorstrid): `author/<str:id>/`
2. [**POST** update an author's profile](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Author-API#post-authorstrid): `author/<str:id>/`
3. [**GET** all author's on the server](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Author-API#get): `authors`

## Post API
### `author/<str:author_id>/posts/`
1. [**GET** will return all posts by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#get-authorstrauthor_idposts)
2. [**POST** will create a new post for the given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#post-authorstrauthor_idposts): `author/<str:author_id>/posts/`

### `author/<str:author_id>/posts/<str:id>/`

1. [**GET** will return a specific post by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#get-authorstrauthor_idpostsstrid): 
2. [**POST** will update a specific post by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#post-authorstrauthor_idpostsstrid): `author/<str:author_id>/posts/<str:id>/`
3. [**DELETE** will delete a specific post by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#delete-authorstrauthor_idpostsstrid): `author/<str:author_id>/posts/<str:id>/`
4. [**PUT** will create a post for a specific post ID by a given author](https://github.com/jnrizvi/CMPUT404-project-socialdistribution/wiki/Posts-API#put-authorstrauthor_idpostsstrid): `author/<str:author_id>/posts/<str:id>/`
