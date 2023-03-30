## **1. 음악 추천 리스트 질의**
HTTP METHOD|URL|
|------|---|
|POST|http://{server_ip}/gptApi/ask|

### **Request**

| Name | Type | Description | length | Mandatory |
|------|------|------|-----|-----|
|singer  | String |가수| 1-15자 | Y|
|song | String |노래| 1-15자 | Y|

### **Response**
| Name | Type | Description |
|------|------|------|
| id  | Integer | ID값 |

### **Example**
- Request :
`http://{server_ip}/gptAPI/ask`

- body
```json
{
    "singer" : "윤하",
    "song" : "사건의지평선"
}
```

- Response 
```json
{
    "id": 1
}
```
---
