## User Object

```JS
{
    "userId": string,
    "userName": string,
    "accounts": Array<string>
}
```

## Get All Users

- endpoint: ```/users```
- response: Array<User>
response example:
```JS
[
    {
        "userId": "1234",
        "userName": "Israel Israeli",
        "accounts": ["1111", "0000"]
    },
    {
        "userId": "2468",
        "userName": "Israela Israeli",
        "accounts": ["2222", "0000"]
    }
]
```
