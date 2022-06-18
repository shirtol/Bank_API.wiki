# Bank API

## Description
Welcome to my bank API!

This documentation includes guidelines and examples for a bank API.

Every page includes details about all the relevant request and specific details for each request:
- endpoint
- method
- headers (if exist)
- body (if exist)
- response type
- request example
- response example

## Types

### User

```JS
{
    "userId": String,
    "userName": String,
    "accounts": Array<string>,
}
```

### DetailedUser
```JS
{
    "userId": String,
    "userName": String,
    "accounts": Array<Account>,
}
```

### Account 
```JS
{
    "id": String,
    "cash": Number,
    "credit": Number,
    "permittedUsers": Array<String>,
}
```

