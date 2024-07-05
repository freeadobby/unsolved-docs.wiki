## Information
| URL |
|:---|
|https://unsolved.adobby.gyk.kr

## User

### Login
유저 로그인
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| POST | /v1/user/login |  |  |
#### request
##### Body
Type: JSON
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| email | String | 이메일 주소 | True |
| password | String | 비밀번호 | True |
#### Response
##### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| id | Long | DB상 유저 번호 |
| email | String | 유저 이메일 |
| username | String | 유저 이름 |
| baekjoonID | String | 백준 아이디 |
| roles | String[] | 권한 목록 |
| token | TokenDTO | 토큰 정보 |
- TokenDTO  
    Type: JSON
    | Key | Type | Description |
    |:---|:---|:---|
    | accessToken | String | JWT Access Token |
    | refreshToken | String | UUID Refresh Token |
<br>

------ 

### Logout
유저 로그아웃
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| POST | /v1/user/logout | Bearer Token | USER |
#### request
##### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | Bearer {accessToken} | 유저 인증 키 | False |
##### Body
Type: JSON
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| email | String | 이메일 | False |
| accessToken | String | JWT Access Token | False |
#### Response
##### Body
Type: Boolean

<br>

------ 

### Register
유저 등록
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| POST | /v1/uesr |  |  |
#### request
##### Body
Type: JSON
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| email | String | 이메일 | False |
| username | String | 사용자 이름 | False |
| password | String | 비밀번호 | False |
| baekjoon | String | 백준 아이디 | True |
#### Response
##### Body
Type: Boolean
<br>

------ 

### get User Information
사용자 정보 가져오기<br>
USER 권한은 본인 정보만 리턴<br>
ADMIN 권한 사용자는 다른 계정도 리턴
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| GET | /v1/user | Bearer Token | USER / ADMIN |
#### request
##### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | Bearer {accessToken} | False |
##### Query
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| email | String | 이메일 | True |
#### Response
##### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| id | Long | DB상 유저 번호 |
| email | String | 유저 이메일 |
| username | String | 유저 이름 |
| baekjoonID | String | 백준 아이디 |
| roles | String[] | 권한 목록 |
<br>

------ 

### Refresh Token
사용자 액세스 토큰 재발행
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| GET | /v1/user/token | Bearer Token | USER |
#### request
##### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | String | Bearer {accessToken} | False |
##### Body
Type: JSON
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| accessToken | String | JWT Access Token | False |
| refreshToken | String | UUID Refresh Token | False |
#### Response
##### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| accessToken | String | JWT Access Token |
| refreshToken | String | UUID Refresh Token |
<br>

------ 







### Lorem Ipsum
Lorem Ipsums
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
#### request
##### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
##### Params
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
##### Query
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
##### Body
Type: Lorem Ipsum
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
#### Response
##### Body
Type: Lorem Ipsum
| Key | Type | Description |
|:---|:---|:---|
<br>

------ 
