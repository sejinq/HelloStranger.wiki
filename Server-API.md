# c9 test
- route : [라우팅 목록](https://github.com/dobeeisfree/HelloStranger/blob/master/route.log)
- request-url : https://hello-stranger-dobeeisfree.c9users.io/api

- input : 안드로이드 요청(request)
- return : c9 서버의 output(response)
- description : 해당 api의 설명

- HTTP methods : `GET`
- URI Pattern : 예를 들면 `/user/sign_in`
- {VALUES} : input의 여러가지 값.    

> 예시
    `request-url/user/sign_in?{VALUES}` 이라고 표현하면

> `request-url/user/sign_in?name=USER_NAME&passwd=USER_PASSWD`
    <br>
    name : 서버 변수<br>
    USER_NAME : 안드로이드의 전달 값

> 즉 이런 형태이다.
`request-url/user/sign_in?name=jubee&passwd=123123`

<br>
<br>

## User
### 1. 회원가입
#### description : User 모델을 데이터베이스에 생성한다
#### GET : `request-url/user/sign_in?{VALUES}`
#### {VALUES} :

| 서버 변수 | 안드로이드의 전달 값 |
|:---------:|:--------------------:|
| name | jubee |
| password | 1234 |
| lang | 1 |
| keep | NULL |
| for_taboo | 6 |

#### input : 안드로이드의 User 데이터
#### return : status 코드는 200

<br>
###2. 로그인
#### description : 해당 User 모델을 반환한다
#### GET :
#### input : User의 아이디와 비밀번호
#### return :
* true :
    * 해당 User 모델을 User 클래스명을 붙여 json 타입으로 반환한다
    * 예를 들어 `user:{"name":주비, "password":1234}`
* false :
    * 에러코드 반환
<br>
<br>

## Store
1.
