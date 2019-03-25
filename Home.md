#### API documentation
##### Get all users
- <code>GET</code> api/users

##### Get specific user
- <code>GET</code> api/users/:idUser

##### Add new user
- [<code>POST</code> api/users](https://github.com/ericnshimiye/simple-user-server/wiki/Add-user)

##### Update a user
- [<code>POST</code> api/users/:idUser](https://github.com/ericnshimiye/simple-user-server/wiki/Update-user)

##### Delete a user
- <code>DELETE</code> api/users/:idUsers

#### Overview

#### User definition

A user is define with this values:

```JSON
{
  "idUser": 125,
  "firstName": "Erica",
  "lastName": "Miller",
  "email": "erica.miller@notemail.com",
  "birthday": "1989-09-15",
  "gender": "female",
  "province": "Ontario",
  "superUser": false
}
```

#### Validation

The API implements fields validation. When there is an error regarding a certain field the api will return a response containing information about what field is in error. For example:

```JSON
{
  "firstName": "First name field is required",
  "birthday": "Birthday field is invalid. Must be in yyyy-mm-dd format.",
}
```


