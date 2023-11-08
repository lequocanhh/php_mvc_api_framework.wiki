# Register user

## Summary:
This API is used to create login

### **Header :**

## Endpoint:
`POST: /api/v1/register`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| firstname | string | true  | first name of user |
| lastname | string | true  | last name of user |
| email | string | true  | email of user |
| password | string | true  | password of user |
| confirmPassword | string | true  | confirm the above password |

### Request:
```json
{
  "firstname": string,
  "lastname": string,
  "email": string,
  "password": string,
  "confirmPassword": string   
}
```

### Response:
* Success
```json
{
"status": number,
"message": string,
"data": {}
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



