# Filter Accounts

- endpoint: ```/account/filter/(cash|credit)```
- method: ```GET```
- body: 
```JS
{
    threshold: Number, 
    isAbove: Boolean
}
```
- response: Array<Account>

## Request example
```HTTP
GET /account/filter/(cash|credit) HTTP/1.1
Host: {{host}}
Content-Type: application/json


{ 
    "threshold": 700, 
    "isAbove": true
}
```

## Response example
```JS
[
    {
    "id": "c595d8bb-9e6d-476f-a438-fc6926e1c242",
    "cash": 2500,
    "credit": 1000,
    "permittedUsers": [
      "2114c44a6262d7438551bdbbc1aeb543d64f9e2503c90ca0c21409cc437c20c5",
      "2224c44a6262d7438551bdbbc1aeb543d64f9e2503c90ca0c21409cc437c20c5"
    ]
  },
  {
    "id": "c595d8cc-9e6d-476f-a438-fc6926e1c242",
    "cash": 1130,
    "credit": 0,
    "permittedUsers": [
      "2114c44a6262d7438551bdbbc1aeb543d64f9e2503c90ca0c21409cc437c20c5"
    ]
  },
]
```

# Change account is active field

- endpoint: ```/account/is-active```
- method: ```PUT```
- headers: ```user-id: String```
- body: 
```JS
{
    accountId: String, 
    isActive: Boolean
}
```
- response: Account

## Request example
```HTTP
PUT /account/is-active HTTP/1.1
Host: {{host}}
Content-Type: application/json
user-id: 1111


{ 
    "accountId": "023bacfa-67d4-4451-bbf6-ea23cdd92e3b", 
    "isActive": true
}
```

## Response example
```JS
{
  "id": "023bacfa-67d4-4451-bbf6-ea23cdd92e3b",
  "cash": 1060,
  "credit": 5550,
  "isActive": true,
  "permittedUsers": [
    "1111"
  ]
}
```