# clonemate-v1 wiki

# User
### 회원가입
```javascript
POST /users
```
- header
```
Content-Type: application/json
Connection: keep-alive
X-Requested-With: XMLHttpRequest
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
    
### 로그인
```
POST /login
```
- header
```
Content-Type: application/json
Connection: keep-alive
X-Requested-With: XMLHttpRequest
```

- request
```json
{
  "account":"borajin",
  "password":"1234"
}
```

- response

### 이메일 인증

- request
- response

### 비밀번호 변경

- request
- response

### 탈퇴

- request
- response

### 회원 1명 정보 Read
```
GET /users/{user-id}
```

- request
- response

### 회원 정보 변경
```
UPDATE /users/{user-id}
```
- request
- response  