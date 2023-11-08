 # Create survey

## Summary:
This API is used to create new survey

### **Header :**

## Endpoint:
`POST: /api/v1/survey/create`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| title | string | true  | title of survey |
| description | string | true  | description of survey |
| created_by | string | true  | who created this survey |

### Request:
```json
{
  "title": string,
  "description": string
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



