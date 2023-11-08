# Register user

## Summary:
This API is used to register user

### **Header :**

## Endpoint:
`POST: /api/v1/register`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| email | string | true  | email of user |
| password | string | true  | password of user |

### Request:
```json
{
  "email": string,
  "password": string
}
```

### Response:
* Success
```json
{
"status": number,
"message": string,
"data": {
   "id": string,
   "firstname": string,
   "lastname": string,
   "email": string,
   "is_admin": boolean
   "token": string
 }
}
```


* Failed
```json
{
    "message": string,
    "error": string,
    "statusCode": number
}
```



