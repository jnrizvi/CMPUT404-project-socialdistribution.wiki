## Endpoints
* POST: `api/auth/login` : `author_login`<br>
Will handle a login request from a user

### Request Body 
`{username:password}`

### Response Code
* On login and if a user is authorized `200 OK` is returned
* If unauthorized `403 FORBIDDEN` is returned

