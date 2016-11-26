# c9 test
이 문서는 api 테스트 하는 사람을 위해  
c9 에서 효율적인 테스트를 위해 작성했습니다.

## 0. mysql 켜기
`mysql-ctl start`

## 1. DB
DB를 건드리고 싶다면, 아래를 순서대로 입력하세요.
### db 없애기
`rake db:drop`

### db 생성
`rake db:create`

### db 마이그레이션
`rake db:migrate`

### db 시드값 생성
`rake db:seed`


## 2. Model 확인
`rails c` 웹콘솔 열기

### 모델 리스트
`Cookingmethod,  Diary,  Foodglossary,  Foodstuff,  Foreigner,  Menu,  Owner,  Review,  Store,  Taste`

#### 해당 모델을 모두 조회
`모델이름`.all

#### 해당 모델의 첫번째 필드 조회
`모델이름`.first

#### 해당 모델의 마지막 필드 조회
`모델이름`.last

#### 해당 모델의 n번째 아이디를 가진 필드 조회
`모델이름`.find(n)
