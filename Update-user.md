#### <code>POST</code> /api/users/:idUser

Update user with idUser matching :idUser post param

#### Input

`firstName` String required.

`lastName` String required.

`email` String required.

`birthday` Date required, format yyyy-mm-dd.

`gender` String, required, allowed values: male, female or LGBTQQIP2SAA.

`province` String.

`superUser` Boolean required.

#### Output

The list of all users.

Example:

```JSON
[
{
  "idUser": 125,
  "firstName": "Erica",
  "lastName": "Miller",
  "email": "erica.miller@notemail.com",
  "birthday": "1989-09-15",
  "gender": "female",
  "province": "Ontario",
  "superUser": false
},
{...}
]
```


