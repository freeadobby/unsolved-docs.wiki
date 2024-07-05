## get Problem List by id range
id 범위로 문제 리스트 가져오기
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| GET | /v1/problems |  |  |
### request
#### Query
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| fromId | Long | 시작 ID | False |
| toId | Long | 끝 ID | True(-1) |
### Response
#### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| count | Long | 응답 문제 수 |
| problemList | ProblemsElementDTO[] | 문제 리스트 |

* ProblemsElementDTO  
    Type: JSON
    | Key | Type | Description |
    |:---|:---|:---|
    | id | Long | 문제 번호 |
    | title | String | 제목 |
    | level | Integer | 자체 문제 등급 |
    | tags | ProblemTagDTO[] | 문제 태그 |

    * ProblemTagDTO  
        Type: JSON
        | Key | Type | Description |
        |:---|:---|:---|
        | id | Integer | 태그 번호 |
        | idBOJ | Integer | BOJ 태그 ID |
        | idSolvedAC | String | Solved.AC 태그 ID |
        | name | String | 이름 |
<br>

------ 

## get Problem by id (Single)
단일 id로 문제 가져오기
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| GET | /v1/problem |  |  |
### request
#### Query
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| id | Long | 문제 번호 | False |
### Response
#### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| count | Long | 응답 문제 수 |
| problemList | ProblemDetailDTO[] | 문제 리스트 |

* ProblemDetailDTO
    Type: JSON
    | Key | Type | Description |
    |:---|:---|:---|
    | id | Long | 문제 번호 |
    | title | String | 제목 |
    | acceptedUserCount | Long | 문제를 푼 사람 수 |
    | isSprout | Boolean | 새싹 문제 여부 |
    | levelCustom | Integer | 자체 문제 등급 |
    | levelSolvedAC | Integer | Solved.AC 문제 등급 |
    | tags | ProblemTagDTO[] | 문제 태그 |

    * ProblemTagDTO  
        Type: JSON
        | Key | Type | Description |
        |:---|:---|:---|
        | id | Integer | 태그 번호 |
        | idBOJ | Integer | BOJ 태그 ID |
        | idSolvedAC | String | Solved.AC 태그 ID |
        | name | String | 이름 |

<br>

------ 

## get Problem by id (Range)
id 범위로 문제 가져오기
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| GET | /v1/problem |  |  |
### request
#### Query
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| fromId | Long | 문제 시작 번호 | False |
| toId | Long | 문제 끝 번호 | True(-1) |
### Response
#### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| count | Long | 응답 문제 수 |
| problemList | ProblemDetailDTO[] | 문제 리스트 |

* ProblemDetailDTO
    Type: JSON
    | Key | Type | Description |
    |:---|:---|:---|
    | id | Long | 문제 번호 |
    | title | String | 제목 |
    | acceptedUserCount | Long | 문제를 푼 사람 수 |
    | isSprout | Boolean | 새싹 문제 여부 |
    | levelCustom | Integer | 자체 문제 등급 |
    | levelSolvedAC | Integer | Solved.AC 문제 등급 |
    | tags | ProblemTagDTO[] | 문제 태그 |

    * ProblemTagDTO  
        Type: JSON
        | Key | Type | Description |
        |:---|:---|:---|
        | id | Integer | 태그 번호 |
        | idBOJ | Integer | BOJ 태그 ID |
        | idSolvedAC | String | Solved.AC 태그 ID |
        | name | String | 이름 |

<br>

------ 

## get Problem by id (List)
id 리스트로 문제 가져오기
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| GET | /v1/problem |  |  |
### request
#### Body
Typee: JSON
| Key | Type | Description |
|:---|:---|:---|
| problemIds | Long[] | 문제 ID 리스트 |
### Response
#### Body
Type: JSON
| Key | Type | Description |
|:---|:---|:---|
| count | Long | 응답 문제 수 |
| problemList | ProblemDetailDTO[] | 문제 리스트 |

* ProblemDetailDTO
    Type: JSON
    | Key | Type | Description |
    |:---|:---|:---|
    | id | Long | 문제 번호 |
    | title | String | 제목 |
    | acceptedUserCount | Long | 문제를 푼 사람 수 |
    | isSprout | Boolean | 새싹 문제 여부 |
    | levelCustom | Integer | 자체 문제 등급 |
    | levelSolvedAC | Integer | Solved.AC 문제 등급 |
    | tags | ProblemTagDTO[] | 문제 태그 |

    * ProblemTagDTO  
        Type: JSON
        | Key | Type | Description |
        |:---|:---|:---|
        | id | Integer | 태그 번호 |
        | idBOJ | Integer | BOJ 태그 ID |
        | idSolvedAC | String | Solved.AC 태그 ID |
        | name | String | 이름 |

<br>

------ 

## create Problem
문제 정보 추가
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| POST | /v1/problem | Bearer Token | ADMIN |
### request
#### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | Bearer {accessToken} | 유저 인증 키 | False |
#### Body
Type: JSON
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| title | String | 제목 | False |
| acceptedUserCount | Long | 문제를 푼 사람 수 | True(0) |
| isSprout | Boolean | 새싹 문제 여부 | True(False) |
| levelCustom | Integer | 자체 문제 등급 | True(0) |
| levelSolvedAC | Integer | Solved.AC 문제 등급 | True(0) |
| tags | Integer[] | 문제 태그 | True([]) |
### Response
#### Body
Type: Boolean
<br>

------ 

## delete Problem
문제 삭제
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| DELETE | /v1/problem | Bearer Token | ADMIN |
### request
#### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | Bearer {accessToken} | 유저 인증 키 | False |
#### Query
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| problemId | Long | 문제 번호 | False |
### Response
#### Body
Type: Boolean
<br>

------ 

## Update Problem
문제 정보 변경
### Information
| Method | Path | Authentication | Permission |
|:---|:---|:---|:---|
| PATCH | /v1/problem | Bearer Token | ADMIN |
### request
#### Header
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| Authorization | Bearer {accessToken} | 유저 인증 키 | False |
#### Body
Type: JSON
| Key | Type | Description | Optional |
|:---|:---|:---|:---:|
| id | Long | 문제 번호 | False |
| title | String | 제목 | True |
| acceptedUserCount | Long | 문제를 푼 사람 수 | True |
| isSprout | Boolean | 새싹 문제 여부 | True |
| levelCustom | Integer | 자체 문제 등급 | True |
| levelSolvedAC | Integer | Solved.AC 문제 등급 | True |
| tags | Integer[] | 문제 태그 | True |
### Response
#### Body
Type: Boolean
<br>

------ 
