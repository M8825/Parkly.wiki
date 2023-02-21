# Database Schema

## Spot
```JSON
{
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
    "email": "johndoe@example.com",
    "firstName": "Joe",
    "lastName": "Doe",
    "password": "password",
    "phoneNumber": 5555555555
}
```

## Reservation
TODO: 