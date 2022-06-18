# Get All Users

- endpoint: ```/users```
- method: ```GET```
- response:
```JS
Array<DetailedUser>
``` 
## Request example
```HTTP
GET /users HTTP/1.1
Host: {{host}}
```

## Response example:
```JS
[
    {
    "userId": "1234",
    "userName": "Israel Israeli",
    "accounts": [
      {
        "id": "c595d8bb-9e6d-476f-a438-fc6926e1c242",
        "cash": 2500,
        "credit": 1000,
        "permittedUsers": [
          "1234",
          "5678"
        ]
      },
      {
        "id": "c595d8cc-9e6d-476f-a438-fc6926e1c242",
        "cash": 1130,
        "credit": 0,
        "permittedUsers": [
          "1234"
        ]
      }
    ]
  },
]
```


# Add User

- endpoint: ```/users```
- method: ```POST```
- headers: ```user-id: String```
- body: 
```JS
{
    name: String, 
}
```
- response: DetailedUser

## Request example
```HTTP
POST /users HTTP/1.1
Host: {{host}}
Content-Type: application/json
user-id: 4444


{"name": "Israel Israeli"}
```

## Response example:
```JS
{
  "userId": "4444",
  "userName": "Israel Israeli",
  "accounts": [
    {
      "id": "d1a88396-81ae-4512-9d9a-b678efe781f8",
      "cash": 0,
      "credit": 0,
      "permittedUsers": [
        "4444"
      ]
    }
  ]
}
```
