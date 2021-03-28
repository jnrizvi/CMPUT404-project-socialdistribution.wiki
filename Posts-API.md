## Endpoints
GET: `author/<str:author_id>/posts/` <br>
Will perform an update on a specific author ID supplied in the path

GET: `api/<str:id>` <br>
Will retrieve the specific author ID supplied in the path

GET: `api/authors` <br>
Will return a list of all authors registered with the server
### Response
```
{
    "displayName": "Jon Snow",
    "github": "https://github.com/jonsnow" 
}
```

### Response Code
* On update and if a user is authorized `200 OK` is returned
* If unauthorized `403 FORBIDDEN` is returned