# Intro
- host : `https://clonetodo.herokuapp.com`

# API Response

#### Success
```
{
    "success": true,
    "data": object,
    "errorMessage": null
}
```

#### Fail
```
{
    "success": false,
    "data": null,
    "errorMessage": "error message ..."
}
```

# API 목록

### [User](#user-1)
|method|url|Descriptions|
|----|----|----|
|POST|/users|회원가입|
|POST|/login|로그인|

### [Goal](#goal-1)
|method|url|Descriptions|
|----|----|----|
|GET|/goals/{id}|목표 1개 조회|
|GET|/goals|목표 전체 조회|
|POST|/goals|목표 1개 생성|
|PATCH|/goals/{id}|목표 1개 수정|
|DELETE|/goals/{id}|목표 1개 삭제|

### [Todo](#todo-1)
|method|url|Descriptions|
|----|----|----|
|GET|/todos/{id}|투두 1개 조회|
|GET|/todos|목표, 좋아요를 포함한 투두 리스트 조회|
|GET|/todos/overview|userId 와 dateYm 조건에 해당하는 1달 투두 현황 조회|
|POST|/todos|투두 1개 생성|
|PATCH|/todos/{id}|투두 1개 수정|
|PATCH|/todos?date|date 와 isChecked 조건에 해당하는 투두 여러개 수정|
|PATCH|/todos/order|투두 목표 및 순서 변경|
|DELETE|/todos/{id}|투두 1개 삭제|
|DELETE|/todos|date 와 isChecked 조건에 해당하는 투두 여러개 삭제|

### [Like](#like-1)
|method|url|Descriptions|
|----|----|----|
|POST|/likes/{todo-id}|좋아요|
|DELETE|/likes/{todo-id}|좋아요 취소|

### [Follow](#follow-1)
|method|url|Descriptions|
|----|----|----|
|GET|/follows/followings|내가 팔로우한 유저 목록 조회|
|GET|/follows/followers|나를 팔로우한 사람 목록 조회|
|POST|/follows/{user-id}|팔로우|
|DELETE|/follows/{id}|언팔로우|

-----

# Api 상세

## User
### 회원가입
```
POST /users
```
#### request
|field name|value type|optional|descriptions|
|----|----|----|----|
|userId|string||key|
|email|string|||
|name|string||닉네임|
|password|string|||
|introText|string||자기소개|

### 로그인
```
POST /login
```
#### request
|field name|value type|optional|descriptions|
|----|----|----|----|
|account|string|||
|password|string|||

-----

## Goal

### 목표 1개 조회
```
GET /goals/{id}
```
#### response
|field name|value type|descriptions|
|----|----|----|
|id|number|key|
|orderNo|number|정렬순서|
|contents|string|내용|
|color|foramt string("#xxxxxx")|색상 해시코드값 # 포함|
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")|공개범위|

### 목표 전체 조회
```
GET /goals
```
#### response (list)
|field name|value type|descriptions|
|----|----|----|
|id|number|key|
|orderNo|number|정렬순서|
|contents|string|내용|
|color|foramt string("#xxxxxx")|색상 해시코드값 # 포함|
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")|공개범위|

### 목표 1개 생성
```
POST /goals
```
#### request
|field name|value type|optional|descriptions|
|----|----|----|----|
|orderNo|number||정렬순서|
|contents|string||내용|
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")||공개범위|
|color|foramt string("#xxxxxx")||색상 해시코드값 # 포함|

### 목표 1개 수정
```
PATCH /goals/{id}
```
#### request
|field name|value type|optional|descriptions|
|----|----|----|----|
|contents|string|Y|내용|
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")|Y|공개범위|
|color|foramt string("#xxxxxx")|Y|색상 해시코드값 # 포함|

### 목표 1개 삭제
```
DELETE /goals
```

-----

## Todo

### 투두 1개 조회
```
GET /todos/{id}
```
#### response
|field name|value type|descriptions|
|----|----|----|
|id|number|key|
|goalId|number|상위 목표 key|
|orderNo|number|정렬순서|
|contents|string|내용|
|date|localdate|일자|
|startRepeatDate|localdate|반복시작일자|
|endRepeatDate|localdate|반복종료일자|
|repeatDays|object|요일별 반복 여부|
|isChecked|bool|완료 여부|
|likes|object|좋아요한 유저 리스트|

##### repeatDays
|field name|value type|descriptions|
|----|----|----|
|MON|bool||
|TUE|bool||
|WEN|bool||
|THU|bool||
|FRI|bool||
|SAT|bool||
|SUN|bool||

##### likes (list)   
|field name|value type|descriptions|
|----|----|----|
|id|number||
|user|object||

##### user  
|field name|value type|descriptions|
|----|----|----|
|id|number|key|
|account|string|계정|
|name|string|닉네임|
|email|string|이메일|
|introText|string|자기소개|

### 투두 리스트 조회
```
GET /todos
```
#### Params
|field name|value type|optional|descriptions|
|----|----|----|----|
|userId|number||유저 key|
|date|localdate(yyyy-mm-dd)||일자|

#### response (list)
|field name|value type|descriptions|
|----|----|----|
|id|number|key|
|goalId|number|상위 목표 key|
|orderNo|number|정렬순서|
|contents|string|내용|
|date|localdate|일자|
|startRepeatDate|localdate|반복시작일자|
|endRepeatDate|localdate|반복종료일자|
|repeatDays|object|요일별 반복 여부|
|isChecked|bool|완료 여부|
|likes|object|좋아요한 유저 리스트|

#### 1달 투두 현황 조회
```
GET /todos/overview
```
#### Params
|field name|value type|optional|descriptions|
|----|----|----|----|
|userId|number||유저 key|
|dateYm|localdate(yyyy-mm)||조회할 연월|

#### Response (list)
|field name|value type|descriptions|
|----|----|----|
|numTodoDay|number|일자|
|numTodoCount|number|등록한 투두 개수|
|isCompleted|bool|전부 완료했는지 여부|

### 투두 1개 생성
```
POST /todos
```
#### request
|field name|value type|optional|descriptions|
|----|----|----|----|
|goalId|number||목표 key|
|orderNo|number||정렬순서|
|contents|string||내용|
|date|localdate||일자|
|startRepeatDate|localdate||반복시작일자|
|endRepeatDate|localdate||반복종료일자|
|isRepeatMon|bool||월요일 반복 여부|
|isRepeatTue|bool||화요일 반복 여부|
|isRepeatWen|bool||수요일 반복 여부|
|isRepeatThu|bool||목요일 반복 여부|
|isRepeatFri|bool||금요일 반복 여부|
|isRepeatSat|bool||토요일 반복 여부|
|isRepeatSun|bool||일요일 반복 여부|

### 투두 1개 수정
```
PATCH /todos/{id}
```
#### request
|field name|value type|optional|descriptions|
|----|----|----|----|
|contents|string|Y|내용|
|date|localdate|Y|일자|
|startRepeatDate|localdate|Y|반복시작일자|
|endRepeatDate|localdate|Y|반복종료일자|
|isRepeatMon|bool|Y|월요일 반복 여부|
|isRepeatTue|bool|Y|화요일 반복 여부|
|isRepeatWen|bool|Y|수요일 반복 여부|
|isRepeatThu|bool|Y|목요일 반복 여부|
|isRepeatFri|bool|Y|금요일 반복 여부|
|isRepeatSat|bool|Y|토요일 반복 여부|
|isRepeatSun|bool|Y|일요일 반복 여부|
|isChecked|bool|Y|완료 여부|

### 투두 여러개 수정
```
PATCH /todos
```
#### Params
|field name|value type|optional|descriptions|
|----|----|----|----|
|date|localdate(yyyy-mm-dd)|Y|일자|
|isChecked|bool|Y|완료 여부|

#### request
|field name|value type|optional|descriptions|
|----|----|----|----|
|contents|string|Y|내용|
|date|localdate|Y|일자|
|startRepeatDate|localdate|Y|반복시작일자|
|endRepeatDate|localdate|Y|반복종료일자|
|isRepeatMon|bool|Y|월요일 반복 여부|
|isRepeatTue|bool|Y|화요일 반복 여부|
|isRepeatWen|bool|Y|수요일 반복 여부|
|isRepeatThu|bool|Y|목요일 반복 여부|
|isRepeatFri|bool|Y|금요일 반복 여부|
|isRepeatSat|bool|Y|토요일 반복 여부|
|isRepeatSun|bool|Y|일요일 반복 여부|
|isChecked|bool|Y|완료 여부|

### 투두 목표&순서 수정
```
PATCH /todos/order
```
#### request (list)
|field name|value type|optional|descriptions|
|----|----|----|----|
|id|number||key|
|goalId|number||바꿀 목표 key|
|orderNo|number||바꿀 정렬순서|

### 투두 1개 삭제
```
DELETE /todos/{id}
```

### 투두 여러개 삭제
```
DELETE /todos
```
#### Params
|field name|value type|optional|descriptions|
|----|----|----|----|
|date|localdate(yyyy-mm-dd)|Y|일자|
|isChecked|bool|Y|완료여부|

-----

## Like

### 좋아요
```
POST /likes/{todo-id}
```

### 좋아요 해제
```
DELETE /likes/{todo-id}
```

-----

## Follow

### 내가 팔로우 한 사람 목록
```
GET /follows/followings
```
#### Response (list)
|field name|value type|descriptions|
|----|----|----|
|id|number|key|
|following|object|팔로우한 유저|

##### following
|field name|value type|descriptions|
|----|----|----|
|id|number|유저 key|
|account|string|계정|
|email|string|이메일|
|introText|string|자기소개|

### 나를 팔로우 한 사람 목록
```
GET /follows/followers
```
|field name|value type|descriptions|
|----|----|----|
|id|number|key|
|follower|object|팔로우한 유저|

##### follower
|field name|value type|descriptions|
|----|----|----|
|id|number|유저 key|
|account|string|계정|
|email|string|이메일|
|introText|string|자기소개|

### 팔로우
```
POST /follows/{user-id}
```

### 언팔로우
```
DELETE /follows/{id}
```
