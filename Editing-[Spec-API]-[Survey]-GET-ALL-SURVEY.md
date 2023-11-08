 # Get all survey

## Summary:
This API is used to get all survey

### **Header :**

## Endpoint:
`GET: /api/v1/survey`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|


### Request:
```json
{

}
```

### Response:
* Success
```json
{
  "status": number,
  "message": string,
  "data": {
           {
            "id": string,
            "title": string,
            "description": string,
            "participant": number,
            "created_by": string,
            "created_at": datetime
          }
         ...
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



