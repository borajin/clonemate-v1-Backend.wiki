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