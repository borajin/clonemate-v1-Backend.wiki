# clonemate-v1 wiki

### User
|method|url|Descriptions|
|----|----|----|
|<span style="color:red">POST</span>|/users|회원가입|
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

# User
### 회원가입
`POST` /users
```javascript
POST /users
```

- request
```javascript
{
  "userId": "borajin",
  "email": "borajin.soft@gmail.com",
  "name": "보라",
  "password": "1234",
  "introText": "보라의 투두입니다~~"
}
```

- response
```javascript
SUCCESS { "success": true, "data": 7, "errorMessage": null }
FAIL 
```
    
### 로그인
```javascript
POST /login
```

- request
```javascript
{
  "account": "borajin",
  "password": "1234"
}
```

- response
```javascript
SUCCESS { "success": true, "data": { "account": "borajin" }, "errorMessage": null }
FAIL {}
```

# FOLLOW
### 팔로잉 목록 조회
```javascript
GET /follows/followings
```

- response
```javascript
SUCCESS { "success": true, "data": "[{
			"id": 1,
			"follower":
			{
			  "email": "borajin.soft@gmail.com",
			  "introText": "연로그 투두입니다~~",
			  "account": "yeonlog",
			  "name": "연로그",
			  "id": 2
			},
		}, ...]", "errorMessage": null }
```

### 팔로우
```javascript
POST /follows/{user-id}
```

- response
```javascript
SUCCESS { "success": true, "data": "", "errorMessage": null }
FAIL { "success": false, "data": null, "errorMessage": "[ERROR] 해당 사용자가 없습니다.id : 3443" }
```

### 언팔로우
```javascript
DELETE /follows/{user-id}
```

- response
```javascript
SUCCESS { "success": true, "data": "", "errorMessage": null }
FAIL { "success": false, "data": null, "errorMessage": "No class com.ndex.clonemate.follow.domain.Follow entity with id 434 exists!" }
```



