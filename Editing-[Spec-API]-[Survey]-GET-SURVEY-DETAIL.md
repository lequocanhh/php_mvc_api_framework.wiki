 # Get survey detail

## Summary:
This API is used to get the survey detail

### **Header :**

## Endpoint:
`GET: /api/v1/survey/{id}`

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
            "id": string,
            "title": string,
            "description": string,
            "questions": [{
                           "id": string,
                           "title": string,
                           "options": [{
                                         "id": string,
                                         "title": string
                                       }
                                     ...
                                      ],
                         ...
                          }]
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



