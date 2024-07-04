## Information
| URL |
|:---|
|https://unsolved.adobby.gyk.kr/v1/

## User
### User Login
유저 로그인
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| POST | /user/login |  |  |
#### requeest
##### Header
| Name | Description | Nullable |
|:---|:---|:---:|
##### Query
| Name | Type | Description | Nullable |
|:---|:---|:---|:---:|
##### Body
Type: JSON
| Name | Type | Description | Nullable |
|:---|:---|:---|:---:|
| email | String | 이메일 주소 | True |
| password | String | 비밀번호 | True |
##### Params
| Name | Type | Description | Nullable |
|:---|:---|:---|:---:|
#### Response
##### Body
Type: JSON
| Name | Type | Description |
|:---|:---|:---|
| id | Long | DB상 유저 번호 |
| email | String | 유저 이메일 |
| username | String | 유저 이름 |
| baekjoonID | String | 백준 아이디 |
| roles | String[] | 권한 목록 |
| token | TokenDTO | 토큰 정보 |
- TokenDTO  
    Type: JSON
    | Name | Type | Description |
    |:---|:---|:---|
    | accessToken | String | Access Token |
    | refreshToken | String | Access Token 재발행 토큰 |

<br>

------ 
<br>



### Lorem Ipsum
Lorem Ipsums
#### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
#### requeest
##### Header
| Name | Type | Description | Nullable |
|:---|:---|:---|:---:|
##### Query
| Name | Type | Description | Nullable |
|:---|:---|:---|:---:|
##### Body
Type: Lorem Ipsum
| Name | Type | Description | Nullable |
|:---|:---|:---|:---:|
##### Params
| Name | Type | Description | Nullable |
|:---|:---|:---|:---:|
#### Response
##### Body
Type: Lorem Ipsum
| Name | Type | Description |
|:---|:---|:---|


<br>

------ 
<br>