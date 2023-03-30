# DJ_303 서비스 API

## 공통 메세지

### **에러메세지(Response)**

| Name | Type | Description |
|------|------|------|
|code  | Number |코드|
|error  | String |에러 메세지|


## **1. 음악 플레이리스트 추천 질의**
HTTP METHOD|URL|
|------|---|
|POST|http://{server_ip}/gptApi/ask|

### **1.1. Request**

| Name | Type | Description | length | Mandatory |
|------|------|------|-----|-----|
|singer  | String |가수| 1-15자 | Y|
|song | String |노래| 1-15자 | Y|

### **1.2. Response**
| Name | Type | Description |
|------|------|------|
| id  | Number | id 값 |

### **1.3. Example**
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

## **2. 플레이리스트 상세 정보**
HTTP METHOD|URL|
|------|---|
|GET|http://{server_ip}/gptApi/{id}|

### **2.1. Request**
| Name | Type | Description | Mandatory |
|------|------|------|-----|
|id  | Number | id 값| Y|

### **2.2. Response**
| Name | Type | Description |
|------|------|------|
| id  | Number | id 값 |
| singer  | String | 가수 |
| song  | String | 노래 |
| musicList  | Array | 플레이 리스트 |
| isEvaluated  | Boolean | 평가 여부 |

### **2.3. Example**
- Request :
`http://{server_ip}/gptAPI/1`

- Response 
```json
{
    "id" : 1,
    "singer" : "윤하",
    "song" : "비밀번호 486",
    "musicList" : [
        "1. 엠씨더맥스 (M.C the MAX) - 비밀",
        "2. 방탄소년단 (BTS) - 불타오르네",
        "3. 레드벨벳 (Red Velvet) - 친구가 아냐",
        "4. 소녀시대 (Girls' Generation) - Gee",
        "5. 이엑스아이디 (EXID) - 낮보다는 밤",
        "6. 샤이니 (SHINee) - 상사병",
        "7. 빅뱅 (BIGBANG) - 거짓말",
        "8. 오마이걸 (OH MY GIRL) - 시간을 달려서",
        "9. 민아 (Minah) - 비밀정원",
        "10. 다비치 (Davichi) - 사랑하기 때문에"
     ],
    "isEvaluated" : false
}
```
---