# Server Registration

**POST**: `api/auth/register`

This will process a request to register a new user on the server when given a username, password, display name and github. If the user has recently registered they will be required to wait until their account has been activated by a server administrator.

## Request Requirements

A JSON object requiring the following:

| Key   | Required/Optional | Description |
| :---: | :----: | :--: |
| username | required | A username for login |
| password | required | A password for login |
| displayName | required | The name they want displayed |
| github | optional | The user's github to be linked to |

### Sample Request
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
Registered Successfully!
```

### Response Codes

 - `201 Created` upon creation of an authenticated user and author
 - `400 Bad Request` if data is missing from the request