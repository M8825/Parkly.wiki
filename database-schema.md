# Database Schema

## Spot
```JSON
{
    "_id": 18934u71
    "street": "514 E 82nd St",
    "city": "New York",
    "state": "NY",
    "zip": "10028",
    "size": "SUV",
    "accessibility": "true",
    "rating": "4.6",
    "owner": {
        "_id": "43128u41324",
        "firstName": "Kyle",
        "lastName": "Ginzburg"
    }
}
```
- `owner` is referencing `User`


## User
```JSON
{
    "_id": 1980237489012374
    "email": "johndoe@example.com",
    "firstName": "Joe",
    "lastName": "Doe",
    "password": "password",
    "phoneNumber": 5555555555
}
```

## Reservation
TODO: 