# c9 test
- Routes : [라우팅 목록](https://github.com/dobeeisfree/HelloStranger/blob/test-sever/route.log)
- Host : https://hello-stranger-dobeeisfree.c9users.io

- Request : 안드로이드 요청
- Response : c9 서버의 응답
- Description : 해당 api의 설명

- HTTP verb : `GET`
- URI Pattern : 예를 들면 `/users/new`
- {VALUES=PARAMS} : Request의 여러가지 파라미터들
<br>
<br>
<br>

#### Request 예시
`GET /v1/users/new?{VALUES=PARAMS}`의 표현은 실제로 아래와 같다.<br>
`GET /v1/users/new?foreigners[name]=sejin` <br>
    foreigners[name] : 서버 변수<br>
    sejin : 안드로이드의 전달 값<br>
<br>
즉 아래와 같이 **Request** 날려준다면<br>
`Host/v1/users/new?foreigners[name]=sejin`<br>
<br>
실제 **Response** 는 (json 예시)
```JSON
{
    "id": 2,
    "name": "sejin",
    "password": null,
    "lang": null,
    "keep": null,
    "for_taboo": null
}
```


<br>
<br>
<hr>
## User
### 1. 회원가입
#### description : User 모델을 데이터베이스에 생성한다
#### `GET /v1/users/new?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :

| 서버 변수 | 안드로이드의 전달 값 |
|:---------|:--------------------|
| foreigners[name] | jubee |
| foreigners[password] | 1234 |
| foreigners[lang] | 1 |
| foreigners[keep] | NULL |
| foreigners[for_taboo] | 6 |

#### Request : 안드로이드의 User 데이터
#### Response: status 200 OK

<br>
###2. 로그인
#### description : 해당 User 모델을 반환한다
#### `GET /v1/users/login?{VALUES=PARAMS}` HTTP/1.1
#### Request : User의 아이디와 비밀번호
#### Response :
* true :
    * 해당 User 모델을 User 클래스명을 붙여 json 타입으로 반환한다
    * 예를 들어 `user:{"name":"주비", "password":1234}`
* false :
    * 에러코드 반환
<br>
<br>

## Store
1.
