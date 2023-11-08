 # Update record

## Summary:
This API is used to update record (how many people do this survey and percent user choose what question)

### **Header :**

## Endpoint:
`PUT: /api/v1/survey/do-form`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| ids | array(string) | true  | list of question id |
| survey_id | string | true  | id of survey |


### Request:
```json
{
  "ids": [
      "1e4807b9-58fe-489b-96fb-7951e87bef7a", 
      "3229cf53-fd8a-4493-a550-8c1c4d86aa5"
  ],
  "survey_id": string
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



