## Endpoints
POST: `api/auth/register` : `author_register`<br>
Will create a new Author

Github is an optional field.

## Sample Request
```
{
    "username": "TommyShelby",
    "password": "peakyblinders",
    "displayName": "TommyShelby",
    "github": "http://github.com/tommyshelby"
}
```

### Sample Response
```
{
    "type": "author",
    "id": "https://team6-project-socialdistrib.herokuapp.com/author/ee786bd4483b41a2b6a01b45b94b578b",
    "host": "team6-project-socialdistrib.herokuapp.com",
    "displayName": "TommyShelby",
    "url": "https://team6-project-socialdistrib.herokuapp.com/author/ee786bd4483b41a2b6a01b45b94b578b",
    "github": "https://github.com/TommyShelby"
}
```

### Response Code
On creation of a user `201 Created` is returned