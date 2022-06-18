# Bank API

Welcome to my bank API!

# Types

## User

```JS
{
    "userId": String,
    "userName": String,
    "accounts": Array<string>,
}
```

## DetailedUser
```JS
{
    "userId": String,
    "userName": String,
    "accounts": Array<Account>,
}
```

## Account 
```JS
{
    "id": String,
    "cash": Number,
    "credit": Number,
    "permittedUsers": Array<String>,
}
```

