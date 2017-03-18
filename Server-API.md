# c9 test
- Routes : [라우팅 목록](https://github.com/dobeeisfree/HelloStranger/blob/master/route.log)
- Host : https://hello-stranger-dobeeisfree.c9users.io

- Request : 안드로이드 요청
- Response : c9 서버의 응답
- Description : 해당 api의 설명

- HTTP verb : `GET`
- URI Pattern : 예를 들면 `/users/new`
- {VALUES=PARAMS} : Request의 변수(VALUES)당 파라미터(PARAMS)들

<br>
<br>
<br>

#### Request 예시
`GET /v1/users/new?{VALUES=PARAMS}`의 표현은 실제로 아래와 같다.<br>
`GET /v1/users/new?foreigners[name]=sejin` <br>
<br>
즉 아래와 같이 **Request** 날려준다면<br>
`Host/v1/users/new?foreigners[name]=sejin&amp;foreigners[password]=1234dwd&amp;foreigners[lang]=0&amp;foreigners[for_taboo]=0`<br>
<br>
위의 Request의 {VALUES=PARAMS}는 각 api 마다 다르므로 유의하자<br>
실제 **Response** 는 (json 예시)
```JSON
{
    "id": 3,
    "name": "sejin",
    "password": "1234dwd",
    "keep": "",
    "for_taboo": 0,
    "lang": 0
}
```


<br>
<br>
<hr>


## User
<br>

### 1. 회원가입  
#### description : User 모델을 데이터베이스에 생성한다  
#### `GET /v1/users/new?{VALUES=PARAMS}` HTTP/1.1  
#### {VALUES=PARAMS} :  

| VALUES | PARAMS |
|:---------|:--------------------|
| foreigners[name] | jubee |
| foreigners[password] | 1234 |
| foreigners[lang] | 1 |
| foreigners[keep] | NULL |
| foreigners[for_taboo] | 6 |

#### Response:  
```JSON
{
  "id": 3,
  "name": "sejin",
  "password": "1234dwd",
  "keep": "",
  "for_taboo": 0,
  "lang": 0,
}
```
`status 200 OK`


<br>
<br>
<br>

### 2. 로그인
#### description : User 모델을 반환한다.
#### `GET /v1/users/login?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  |  PARAMS |
|:--------:|:-------:|
| name     | sejin   |
| password | 1234dwd |
#### Response :
```JSON
{
  "id": 3,
  "name": "sejin",
  "password": "1234dwd",
  "keep": "",
  "for_taboo": 0,
  "lang": 0
}
```
`status 200 OK`

* 검증 실패시 :
```JSON
{
  "error": "유저를 찾을 수 없습니다."
}
```
`status 200 OK`

<br>
<br>
<br>

### 3. 회원 조회
#### description : 해당 유저 아이디값을 받아 유저모델을 반환한다.
#### `GET /v1/users/{PARAMS}` HTTP/1.1
#### {PARAMS} :
|  PARAMS |
|:-------:|
| 5     |
#### Response :
* 유저모델
```JSON
{
  "id": 5,
  "name": "sejin",
  "password": "1234dwd",
  "keep": "",
  "for_taboo": 0,
  "lang": 0
}
```
`status 200 OK`

* 존재하지 않는 유저라면 :
```JSON
null
```
`status 404 Not Found`

<br>
<br>
<br>

### 4. 모든 회원 조회
#### description : 해당 유저 유저모델을 반환한다.
#### `GET /v1/users` HTTP/1.1
#### Response :
* 유저모델
```JSON
{
  "member": [
    {
      "id": 5,
      "name": "sejin",
      "password": "1234dwd",
      "keep": "",
      "for_taboo": 0,
      "lang": 0
    },
    {
      "id": 6,
      "name": "jubbb",
      "password": "12sd",
      "keep": "",
      "for_taboo": 0,
      "lang": 0
    }
  ]
}
```
`status 200 OK`

<br>
<br>
<br>

### 5. 회원 탈퇴
#### description : 해당 유저 유저모델을 삭제한다.
#### `GET /v1/users/delete?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  |  PARAMS |
|:--------:|:-------:|
| id     | 5   |
#### Response :
* 성공적으로 탈퇴된 경우
`status 204 No Content`
* 이미 존재하지 않은 회원인 경우 `status 404 Not Found`

<br>
<br>
<br>

### 6. 타부 설정
#### description : 해당 유저 유저모델을 업데이트.
#### `GET /v1/users/delete?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  |  PARAMS |
|:--------:|:-------:|
| user_id     | 1   |
| taboo_id     | 5   |
#### Response :
* `status 200 ok` 또는 `status 404 Not Found`

<br>
<br>
<br>

<hr>

## Keep
### 1. 킵 저장
#### description : User 모델에 keep값 구분자(`/`)를 두어 업데이트한다.
#### `GET /v1/keep/save?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  | PARAMS |
|:--------:|:------:|
| user_id  | 5      |
| store_id | 3      |
#### Response :
* 현재 store_id가 3, 4가 있다.
```JSON
"3/4/"
```
`status 200 OK`

* 검증 실패시 :
```JSON

```
`status 404 Not Found`

<br>
<br>
<br>

### 2. 킵에 있는 매장 조회
#### description : 해당 유저의 킵한 매장모델을 반환한다.
#### `GET /v1/keep/index?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  |  PARAMS |
|:--------:|:-------:|
| user_id     | 7   |
#### Response :
```JSON
{
  "store": [
    {
      "id": 15,
      "owner_id": 2,
      "name": "호나우두",
      "location": "서울숲",
      "beacon_id": "aldunrpycjeofxhtsqbv362373",
      "business_id": null,
      "category": 4,
      "open_time": "04:00",
      "close_time": "15:00",
      "created_at": "2016-11-27T00:25:24.000+09:00",
      "updated_at": "2016-11-27T00:25:24.000+09:00",
      "main_picture": {
        "url": null
      }
    },
    {
      "id": 5,
      "owner_id": 2,
      "name": "가라아게",
      "location": "성수동",
      "beacon_id": "rjtpombezfugcvlxwknd136755",
      "business_id": null,
      "category": 2,
      "open_time": "01:00",
      "close_time": "18:00",
      "created_at": "2016-11-27T00:24:48.000+09:00",
      "updated_at": "2016-11-27T00:24:48.000+09:00",
      "main_picture": {
        "url": null
      }
    },
    {
      "id": 7,
      "owner_id": 3,
      "name": "맥도날두",
      "location": "용산역",
      "beacon_id": "pvfewkuaizqghmncjtob247855",
      "business_id": null,
      "category": 3,
      "open_time": "06:00",
      "close_time": "05:00",
      "created_at": "2016-11-27T00:24:48.000+09:00",
      "updated_at": "2016-11-27T00:24:48.000+09:00",
      "main_picture": {
        "url": null
      }
    }
  ]
}
```
`status 200 OK`
* 존재하지 않는 회원일 경우
`"유저가 없네요!"`
`status 404 Not Found`

<br>
<br>
<br>

### 3. 킵 모두 비우기
#### description : 해당 유저의 킵을 nil 부여.
#### `GET /v1/keep/delete_all?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  |  PARAMS |
|:--------:|:-------:|
| user_id     | 7   |
#### Response :
* 킵이 모두 비워진 경우
```JSON
```
`status 204 No Content`
* 검증 실패 시
```JSON
"유저가 없네요!"
```

<br>
<br>
<br>
<hr>

## Streets
### 1. 비콘 신호가 잡히는 Store 모델들을 반환
#### `GET /v1/streets/all_around_menus?{VALUES=PARAMS}` HTTP/1.1
#### description : beacon_dna는 beacon_id가 담긴 String 이다. (구분자는 `/`)
#### {VALUES=PARAMS} :
|  VALUES  | PARAMS |
|:--------:|:------:|
| beacon_dna  |yfquoctejwzmaxkphdvl58892/wqscyeinfxhgvotmbjzk192131/xvnkpjwudcgsztohmerb359426      |
#### Response :
* 해당 매장의 메뉴를 가져온다.
```JSON
{
  "store_id": 1,
  "menu": [
    {
      "id": 1,
      "store_id": 1,
      "price": 9000,
      "checked_menu": true,
      "quick_menu": true,
      "foodglossary_id": 3000,
      "foodstuff_id": 1,
      "foodstuff_id_2": 2,
      "taste_id": 3,
      "cookingmethod_id": 4,
      "count_kor": 0,
      "count_eng": 0,
      "count_jpn": 0,
      "count_chn": 0,
      "like_kor": 0,
      "like_eng": 0,
      "like_jpn": 0,
      "like_chn": 0,
      "created_at": "2016-12-04T17:05:16.000+09:00",
      "updated_at": "2016-12-04T17:05:16.000+09:00",
      "picture": {
        "url": null
      }
    },
    {
      "id": 2,
      "store_id": 1,
      "price": 5000,
      "checked_menu": true,
      "quick_menu": true,
      "foodglossary_id": 100,
      "foodstuff_id": 2,
      "foodstuff_id_2": 1,
      "taste_id": 1,
      "cookingmethod_id": 1,
      "count_kor": 0,
      "count_eng": 0,
      "count_jpn": 0,
      "count_chn": 0,
      "like_kor": 0,
      "like_eng": 0,
      "like_jpn": 0,
      "like_chn": 0,
      "created_at": "2016-12-04T17:05:16.000+09:00",
      "updated_at": "2016-12-04T17:05:16.000+09:00",
      "picture": {
        "url": null
      }
    },
    {
      "id": 3,
      "store_id": 1,
      "price": 4000,
      "checked_menu": true,
      "quick_menu": false,
      "foodglossary_id": 1000,
      "foodstuff_id": 1,
      "foodstuff_id_2": 2,
      "taste_id": 2,
      "cookingmethod_id": 2,
      "count_kor": 0,
      "count_eng": 0,
      "count_jpn": 0,
      "count_chn": 0,
      "like_kor": 0,
      "like_eng": 0,
      "like_jpn": 0,
      "like_chn": 0,
      "created_at": "2016-12-04T17:05:16.000+09:00",
      "updated_at": "2016-12-04T17:05:16.000+09:00",
      "picture": {
        "url": null
      }
    },
    {
      "id": 4,
      "store_id": 1,
      "price": 2000,
      "checked_menu": true,
      "quick_menu": false,
      "foodglossary_id": 2000,
      "foodstuff_id": 4,
      "foodstuff_id_2": 3,
      "taste_id": 3,
      "cookingmethod_id": 3,
      "count_kor": 0,
      "count_eng": 0,
      "count_jpn": 0,
      "count_chn": 0,
      "like_kor": 0,
      "like_eng": 0,
      "like_jpn": 0,
      "like_chn": 0,
      "created_at": "2016-12-04T17:05:16.000+09:00",
      "updated_at": "2016-12-04T17:05:16.000+09:00",
      "picture": {
        "url": null
      }
    },
    {
      "id": 37,
      "store_id": 1,
      "price": 2016,
      "checked_menu": false,
      "quick_menu": false,
      "foodglossary_id": 2039,
      "foodstuff_id": 2,
      "foodstuff_id_2": 1,
      "taste_id": 1,
      "cookingmethod_id": 1,
      "count_kor": 0,
      "count_eng": 0,
      "count_jpn": 0,
      "count_chn": 0,
      "like_kor": 0,
      "like_eng": 0,
      "like_jpn": 0,
      "like_chn": 0,
      "created_at": "2016-12-05T21:03:14.000+09:00",
      "updated_at": "2016-12-05T21:03:14.000+09:00",
      "picture": {
        "url": "http://s3.ap-northeast-2.amazonaws.com/stranger-store/uploads/menu/picture/37/__.png"
      }
    }
  ]
}
```
`status 200 OK`

* 검증 실패시 :
```JSON
"잘못된 요청입니다"
```
```JSON
`status 404 Not Found`
```

<br>
<br>
<br>

### 2. 비콘신호가 잡히는 단 하나의 매장
#### description : 테스트용으로 만들었음. 	
메뉴 모델의 quick_menu 필드가 true일 때 반환.
#### `GET /v1/streets/manu_pan?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  | PARAMS |
|:--------:|:------:|
| beacon_id  | agfqsthbrmjukonwcdil765624      |
| category | 0     |
#### Response :
* 조건 만족 시
```JSON
{
  "id": 1,
  "store_id": 1,
  "price": 9000,
  "checked_menu": true,
  "quick_menu": true,
  "foodglossary_id": 3000,
  "foodstuff_id": 1,
  "foodstuff_id_2": 2,
  "taste_id": 3,
  "cookingmethod_id": 4,
  "count_kor": 0,
  "count_eng": 0,
  "count_jpn": 0,
  "count_chn": 0,
  "like_kor": 0,
  "like_eng": 0,
  "like_jpn": 0,
  "like_chn": 0,
  "created_at": "2016-11-27T00:25:24.000+09:00",
  "updated_at": "2016-11-27T00:25:24.000+09:00",
  "food_picture": {
    "url": null
  }
}
```
`status 200 OK`
* 검증 실패 시
```JSON
"퀵 메뉴판 정보를 가져올 수 없습니다"
```
`status 404 Not found`

<br>
<br>
<br>

### 3. 매장 조회
#### description : 매장을 조회한다.
#### `GET /v1/streets/get_here_store?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  | PARAMS |
|:--------:|:------:|
| store_id | 1     |
#### Response :
```JSON
{
  "id": 1,
  "owner_id": 1,
  "name": "미까페",
  "location": "상도동",
  "beacon_id": "uzqxdbpwheomjatgklrs170350",
  "business_id": null,
  "category": 0,
  "open_time": "01:00",
  "close_time": "05:00",
  "created_at": "2016-12-04T17:05:16.000+09:00",
  "updated_at": "2016-12-04T17:05:16.000+09:00",
  "main_picture": {
    "url": null
  }
}
```
<br>
<br>
<br>

<hr>

## Transfer
### 1. 각 언어별 메뉴정보 가져오기
#### `GET /v1/transfer/menu_pan?{VALUES=PARAMS}` HTTP/1.1
#### {VALUES=PARAMS} :
|  VALUES  | PARAMS |
|:--------:|:------:|
| menu_id  | 45  |
| lang_id  |   3  |
#### Response :
* 해당 메뉴정보를 원하는 언어로가져온다.
```JSON
{
  "foodname": "辣汁章鱼",
  "foodstuff_1": "面粉",
  "foodstuff_2": "鸡蛋",
  "taste": "称重",
  "cookingmethod": "烤"
}
```
`status 200 OK`
* 검증 실패 시
```JSON
{
  "lang_id": "언어를 지정해주세요!"
}
```
또는
```JSON
{
  "menu_id": "메뉴가 없어요!",
  "lang_id": "언어를 지정해주세요!"
}
```
`status 404 Not found`

<br>
<br>
<br>
<hr>

## Inside
### 1. 유저의 주문하기
#### `GET /v1/inside/order_sheet?{VALUES=PARAMS}` HTTP/1.1
#### description : 해당 메뉴의 주문수는 카운트 되야하며, 사용자의 푸드 다이어리 기록에 저장되어야한다.
#### {VALUES=PARAMS} :
|  VALUES  | PARAMS |
|:--------:|:------:|
| user_id  | 7 |
| store_id  |   2  |
| menu_id  |   5  |

#### Response :
* 성공적
```JSON
{
  "count": "주문수가 올라갔습니다",
  "diary created": "주문 기록이 남겨졌습니다"
}
```
`status 201 Created`
* 검증 실패 시
```JSON
{
  "user": "존재하지 않아요!",
  "store": "존재하지 않아요!",
  "menu": "존재하지 않아요!"
}
```
`status 404 Not found`
