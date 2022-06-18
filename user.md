## Get User

- endpoint: ```/user```
- headers: ```user-id```
- response: DetailedUser

### Request example
```HTTP
GET /user/ HTTP/1.1
Host: {{host}}
user-id: 1234
```

### Response example
```JS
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
        "2468"
      ]
    },
    {
      "id": "c595d8cc-9e6d-476f-a438-fc6926e1c242",
      "cash": 1120,
      "credit": 0,
      "permittedUsers": [
        "1234"
      ]
    }
  ]
}
```
