# Information for beta testers

## Things, which should work

* You need to set everytime the API token as `Authorization: Bearer <token>`
  * Exception: `POST /wichtelgroup` does not need a token, you will get one from it

## Things, which are not allowed

* You cannot access other groups with your token
* You cannot access other members than these belonging to your group
