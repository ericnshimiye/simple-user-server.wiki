#### <code>POST</code> /api/users

Add new user

#### Input

Only those 3 params:

`firstName` String required.

`lastName` String required.

`email` String required.

#### Output

The added user with his new assigned idUser.

Example:

```JSON
{
  "idUser": 125,
  "firstName": "Erica",
  "lastName": "Miller",
  "email": "erica.miller@notemail.com"
}
```


