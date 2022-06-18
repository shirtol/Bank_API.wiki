# Filter Accounts

- endpoint: ```/account/filter/(cash|credit)```
- method: ```GET```
- body: 
```JS
{
    threshold: number, 
    isAbove: boolean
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