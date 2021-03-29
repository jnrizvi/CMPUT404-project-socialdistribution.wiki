## Endpoints
GET: `author/<str:author_id>/posts/<str:post_id>/comments` : `comments_object`<br>
Will retrieve all the comments for a specific Post ID supplied in the path

POST: `author/<str:author_id>/posts/<str:post_id>/comments` : `comments_object`<br>
Will create a comment on a given Post ID specified in the path

### Response Code
* On creation of a post `201 CREATED` is returned