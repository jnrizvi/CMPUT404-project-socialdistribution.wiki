# Inbox

## Delete
DELETE `author/<str:author_id>/inbox`

### Sample Request

No requirements are necessary

### Sample Response

No body is sent.

`403` - The requesting user is not allowed to delete the inbox of this author.
`200` - The requesting user deleted all items in the inbox of the provided author.