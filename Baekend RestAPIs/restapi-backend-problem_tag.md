## get Problem Tag
문제 태그 가져오기
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| GET | /tag |  |  |
### request
#### Body
Type: Lorem Ipsum
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| id | Integer | 태그 ID | True(null) |
| idBOJ | Integer | 백준 태그 | True(null) |
| idSolvedAC | String | Solved.AC 태그 | True(null) |
### Response
#### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| id | Integer | 태그 ID |
| idBOJ | Integer | 백준 태그 |
| idSolvedAC | String | Solved.AC 태그 |
| name | String | 태그 이름 |
<br>

------ 

## create Problem Tag
태그 추가
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| POST | /tag | Bearer Token | ADMIN |
### request
#### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | Bearer {accessToken} | 유저 인증 키 | False |
#### Body
Type: JSON
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| idBOJ | Integer | 백준 태그 | False |
| idSolvedAC | String | Solved.AC 태그 | False |
| name | String | 태그 이름 | False |
### Response
#### Body
Type: Boolean
<br>

------ 

## Delete Problem Tag
태그 삭제
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| POST | /tag | Bearer Token | ADMIN |
### request
#### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | Bearer {accessToken} | 유저 인증 키 | False |
#### Query
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| id | Integer | 태그 ID | False |
### Response
#### Body
Type: Boolean
<br>

------ 
