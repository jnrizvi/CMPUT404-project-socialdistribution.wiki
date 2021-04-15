### DELETE `author/<str:author_id>/posts/<str:id>/`

This will allow the deletion of a specific post by author of the post.

#### Request Requirements

> No body required

#### Sample Request

> No request required

#### Sample Response

> No body response sent

#### Response Codes

- `200 OK` upon a successful deletion of a post
- `403 FORBIDDEN` if a user is not authenticated
- `400 BAD REQUEST` if bad information is passed in the request