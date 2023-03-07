# Database Schema

## Spot
```JSON
{
    "_id": 18934u71,
    "title": "A cool spot for cool people",
    "description": "Enjoy this perfect spot for a low price. I could talk about it for hours. You are all lucky I am sharing it with you."
    "street": "514 E 82nd St",
    "city": "New York",
    "state": "NY",
    "zip": "10028",
    "size": "SUV",
    "accessible": "true",
    "rate": "40.5"
    "rating": "4.6",
    "owner": {
        "_id": "43128u41324",
        "firstName": "Kyle",
        "lastName": "Ginzburg"
    },
    "coordinates": {
      "lat": 45,
      "long": 45
    }
    "imageUrls": ["example.com/1328047adsfg", "example.com/apsidouf9820374"]
}
```
- `owner` is referencing `User`
- `address size accessible zip state title` are null false
- `zip` must be only 5 characters
- `title` must between 5 and 60 characters
- `description` must be under 400 characters
- `state` must be only 5 characters


## User
```JSON
{
    "_id": 1980237489012374,
    "email": "johndoe@example.com",
    "firstName": "Joe",
    "lastName": "Doe",
    "password": "password",
    "phoneNumber": 5555555555
}
```

## Reservation

```JSON
{
     "_id": 1809273409823174,
     "user": 1980237489012374,
     "spot": 18934u71,
     "startDate": 17:00, 2/22/2023,
     "endDate": 09:00, 2/23/2023
}