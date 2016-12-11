## POST /users

```
curl -kv \
-H "Accept: application/json" \
-H "Content-type: application/json" -X POST \
-d '
{
  "user": {
    "gender": 2,
    "birthdate": "1995-01-18",
    "email_attributes":{
      "email": "keita-test@gmail.com"
    },
    "password_attributes": {
      "password_hash": "pass1234"
    }
  }
}
' \
http://192.168.33.50:3000/users
```

## PUT /users/{user_id}

```
curl -kv \
-H "Accept: application/json" \
-H "Content-type: application/json" -X PUT \
-d '
{
  "user": {
    "password_attributes": {
      "password_hash": "JLKJ"
    }
  }
}
' \
http://192.168.33.50:3000/users/1
```

## POST /users/{user_id}/names

```
curl -kv \
-H "Accept: application/json" \
-H "Content-type: application/json" -X POST \
-d '
{
  "name": {
    "given_name": "🐶🐱",
    "family_name": "🐶🐱",
    "nickname": "ねこ",
    "preferred_username": "いぬねこ"
  }
}
' \
http://192.168.33.50:3000/users/1/names
```

## PUT /users/{user_id}/names/{name_id}

```
curl -kv \
-H "Accept: application/json" \
-H "Content-type: application/json" -X PUT \
-d '
{
  "name": {
    "given_name": "🐶🐶🐶",
    "family_name": "🐶🐶🐶",
    "nickname": "いぬ",
    "preferred_username": "いぬいぬ"
  }
}
' \
http://192.168.33.50:3000/users/1/names/1
```