# Get User

- endpoint: ```/user```
- method: ```GET```
- headers: ```user-id: String```
- response: DetailedUser

## Request example
```HTTP
GET /user/ HTTP/1.1
Host: {{host}}
user-id: 1234
```

## Response example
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

# Cash Deposit

- endpoint: ```/user/cash/deposit```
- method: ```PUT```
- headers: ```user-id: String```
- body: 
```JS
{
    accountId: String, 
    amount: Number
}
```
- response: DetailedUser

## Request example
```HTTP
PUT /user/cash/deposit HTTP/1.1
Host: {{host}}
Content-Type: application/json
user-id: 1234


{ 
    "accountId": "023bacfa-67d4-4451-bbf6-ea23cdd92e3b", 
    "amount": 200
}
```

## Response example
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



# Cash / Credit Withdraw

- endpoint: ```/user/(cash|credit)/withdraw```
- method: ```PUT```
- headers: ```user-id: String```
- body: 
```JS
{
    accountId: String, 
    amount: Number
}
```
- response: DetailedUser

## Request example
```HTTP
PUT /user/(cash|credit)/withdraw HTTP/1.1
Host: {{host}}
Content-Type: application/json
user-id: 1234


{ 
    "accountId": "023bacfa-67d4-4451-bbf6-ea23cdd92e3b", 
    "amount": 50
}
```

## Response example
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



# Update Credit

- endpoint: ```/user/credit/update```
- method: ```PUT```
- headers: ```user-id: String```
- body: 
```JS
{
    accountId: String, 
    amount: Number
}
```
- response: DetailedUser

## Request example
```HTTP
PUT /user/credit/update HTTP/1.1
Host: {{host}}
Content-Type: application/json
user-id: 1234


{ 
    "accountId": "023bacfa-67d4-4451-bbf6-ea23cdd92e3b", 
    "amount": 1000
}
```

## Response example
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


# Cash / Credit Transfer

- endpoint: ```/user/(cash|credit)/transfer```
- method: ```PUT```
- headers: ```user-id: String```
- body: 
```JS
{ 
    accountId: String, 
    destinationAccountId: String,
    amount: Number
}
```
- response: 
```JS
Array<Account>
``` 

## Request example
```HTTP
PUT /user/(cash|credit)/transfer HTTP/1.1
Host: {{host}}
Content-Type: application/json
user-id: 1234


{ 
    "accountId": "1111", 
    "destinationAccountId": "5555",
    "amount": 10
}
```

## Response example
```JS

[
  {
    "id": "1111",
    "cash": 930,
    "credit": 1600,
    "permittedUsers": [
      "1234"
    ]
  },
  {
    "id": "5555",
    "cash": 1130,
    "credit": 0,
    "permittedUsers": [
      "2200"
    ]
  }
]
```