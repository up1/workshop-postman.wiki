## Get all users

* GET /users

**response=200**
```
[
    {
        "id": 1,
        "name": "user 1"
    },
    {
        "id": 2,
        "name": "user 2"
    }
]
```
**response=404**
```
{
    "message": "User not found"
}
```

## Get user by id

* GET /users/1

**response=200**
```
{
    "id": 1,
    "name": "user 1"
}
```

* GET /users/2

**response=404**
```
{
    "message": "User not found"
}
```