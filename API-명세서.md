# clonemate-v1 wiki

# User
### 회원가입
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



