 # Create option

## Summary:
This API is used to create new option

### **Header :**

## Endpoint:
`POST: /api/v1/survey/create`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| title | string | true  | title of option |

### Request:
```json
{
  "title": string,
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



