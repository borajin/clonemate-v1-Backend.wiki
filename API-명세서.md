# API 목록

### User
|method|url|Descriptions|
|----|----|----|
|POST|/users|회원가입|
|POST|/login|로그인|

### Goal
|method|url|Descriptions|
|----|----|----|
|GET|/goals/{id}|목표 1개 조회|
|GET|/goals|목표 전체 조회|
|POST|/goals|목표 1개 생성|
|PATCH|/goals/{id}|목표 1개 수정|
|DELETE|/goals/{id}|목표 1개 삭제|

### Todo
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

### Like
|method|url|Descriptions|
|----|----|----|
|POST|/likes/{todo-id}|좋아요|
|DELETE|/likes/{todo-id}|좋아요 취소|

### Follow
|method|url|Descriptions|
|----|----|----|
|GET|/follows/followings|목표 1개 조회|
|GET|/follows/followings|목표 1개 조회|
|GET|/goals|목표 전체 조회|
|POST|/likes/{todo-id}|좋아요|
|DELETE|/likes/{todo-id}|좋아요 취소|

-----
-----

# Api 상세
## User
### 회원가입
```css
POST /users
```
#### request
|field name|value type|optional|
|----|----|----|
|userId|string||
|email|string||
|password|string||
|introText|string||

### 로그인
```css
POST /login
```
#### request
|field name|value type|optional|
|----|----|----|
|account|string||
|password|string||

## Goal
|POST|/goals|목표 1개 생성|
|PATCH|/goals/{id}|목표 1개 수정|
|DELETE|/goals/{id}|목표 1개 삭제|

### 목표 1개 조회
```css
GET /goals/{id}
```
#### response
|field name|value type|
|----|----|
|id|number|
|orderNo|number|
|contents|string|
|color|foramt string("#xxxxxx")|
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")|
|introText|string|

### 목표 전체 조회
```css
GET /goals/{id}
```
#### response (list)
|field name|value type|
|----|----|
|id|number|
|orderNo|number|
|contents|string|
|color|foramt string("#xxxxxx")|
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")|
|introText|string|

### 목표 1개 생성
```css
POST /goals
```
#### request
|field name|value type|optional|
|----|----|----|
|orderNo|number||
|contents|string||
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")||
|color|foramt string("#xxxxxx")||

### 목표 1개 수정
```css
PATCH /goals
```
#### request
|field name|value type|optional|
|----|----|----|
|contents|string|Y|
|privacy|enum string("PUBLIC", "PRIVATE", "FOLLOWINGS", "HIDDEN")|Y|
|color|foramt string("#xxxxxx")|Y|

### 목표 1개 삭제
```css
POST /goals
```

## Todo

### 투두 1개 조회
```css
GET /todos/{id}
```
#### response
|field name|value type|
|----|----|
|id|number|
|goalId|number|
|orderNo|number|
|contents|string|
|date|localdate|
|startRepeatDate|localdate|
|endRepeatDate|localdate|
|repeatDays|object|
|isChecked|bool|
|likes|object|

##### repeatDays
|field name|value type|
|----|----|
|MON|bool|
|TUE|bool|
|WEN|bool|
|THU|bool|
|FRI|bool|
|SAT|bool|
|SUN|bool|

##### likes (list)   
|field name|value type|
|----|----|
|id|number|
|user|object|

##### user  
|field name|value type|
|----|----|
|id|number|
|account|string|
|name|string|
|email|string|
|introText|string|

### 투두 리스트 조회
```css
GET /todos
```
#### response (list)
투두 1개 가져오기 response 와 동일

#### Params
|field name|value type|optional|
|----|----|----|
|userId|number||
|date|localdate(yyyy-mm-dd)||

#### 1달 투두 현황 조회
```css
GET /todos/overview
```
#### Params
|field name|value type|optional|
|----|----|----|
|userId|number||
|dateYm|localdate(yyyy-mm)||

#### Response (list)
|field name|value type|
|----|----|
|numTodoDay|number|
|numTodoCount|number|
|isCompleted|bool|

### 투두 1개 생성
```css
POST /todos
```
#### request
|field name|value type|optional|
|----|----|----|
|goalId|number||
|orderNo|number||
|contents|string||
|date|localdate||
|startRepeatDate|localdate||
|endRepeatDate|localdate||
|isRepeatMon|bool||
|isRepeatTue|bool||
|isRepeatWen|bool||
|isRepeatThu|bool||
|isRepeatFri|bool||
|isRepeatSat|bool||
|isRepeatSun|bool||

### 투두 1개 수정
```css
PATCH /todos/{id}
```
#### request
|field name|value type|optional|
|----|----|----|
|contents|string|Y|
|date|localdate|Y|
|startRepeatDate|localdate|Y|
|endRepeatDate|localdate|Y|
|isRepeatMon|bool|Y|
|isRepeatTue|bool|Y|
|isRepeatWen|bool|Y|
|isRepeatThu|bool|Y|
|isRepeatFri|bool|Y|
|isRepeatSat|bool|Y|
|isRepeatSun|bool|Y|
|isChecked|bool|Y|

### 투두 여러개 수정
```css
PATCH /todos
```
#### Params
|field name|value type|optional|
|----|----|----|
|date|localdate(yyyy-mm-dd)|Y|
|isChecked|bool|Y|

#### request
|field name|value type|optional|
|----|----|----|
|contents|string|Y|
|date|localdate|Y|
|startRepeatDate|localdate|Y|
|endRepeatDate|localdate|Y|
|isRepeatMon|bool|Y|
|isRepeatTue|bool|Y|
|isRepeatWen|bool|Y|
|isRepeatThu|bool|Y|
|isRepeatFri|bool|Y|
|isRepeatSat|bool|Y|
|isRepeatSun|bool|Y|
|isChecked|bool|Y|

### 투두 목표&순서 수정
```css
PATCH /todos/order
```
#### request (list)
|field name|value type|optional|
|----|----|----|
|id|number||
|goalId|number||
|orderNo|number||

### 투두 1개 삭제
```css
DELETE /todos/{id}
```

### 투두 여러개 삭제
```css
DELETE /todos
```
#### Params
|field name|value type|optional|
|----|----|----|
|date|localdate(yyyy-mm-dd)|Y|
|isChecked|bool|Y|