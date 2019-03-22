#### <code>POST</code> /api/users

Add new user

#### Input

`firstName` String required.

`lastName` String required.

`email` String required.

`birthday` Date required, format yyyy-mm-dd.

`gender` required, allowed values: male, female or LGBTQQIP2SAA.

`superUser` Boolean required.

#### Output

The added user with his new assigned idUser.

Example:

```JSON
{
  "idUser": 125,
  "firstName": "Erica",
  "lastName": "Miller",
  "email": "erica.miller@notemail.com",
  "birthday": "1989-09-15",
  "gender": "female",
  "superUser": false
}
```


