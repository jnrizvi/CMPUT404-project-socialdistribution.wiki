## Endpoints
POST: `api/query/displayName` : `display_name`<br>
Will retrieve all the authors matching the queried display name

### Response Code
* On update and if a user is authorized `200 OK` is returned
* If the user is unauthorized `403 FORBIDDEN` is returned