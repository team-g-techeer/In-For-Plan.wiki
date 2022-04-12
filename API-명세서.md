## 회원
### 회원가입

```python
POST /api/v1/users/signup
```

* Request

```json
{    
"email" : "abc",    
"password" : " ",   
"phone_number" : "010-1234-5678",      
"name" : "홍길동",     
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL {    
"code" : 500,    
"message" : "Fail"   
}
```

### 로그인

```python
POST /api/v1/users/login
```

* Request


{    
"email" : "abc",    
"password" : " ", 
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 로그아웃

```python
POST /api/v1/users/logout
```

* Request


{    
"email" : "abc",    
"password" : " ",   
"phone_number" : "010-1234-5678",      
"name" : "홍길동",     
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 아이디찾기

```python
POST /api/v1/users/{userid}
```

* Request


{       
"phone_number" : "010-1234-5678",      
"name" : "홍길동", ??    
}

* Response

SUCCESS {   
"code" : 200,    
"email" : "a@a.com"   
}

FAIL {    
"code" : 500,    
"message" : "No user"   
}

### 비밀번호찾기

```python
POST /api/v1/users/password
```

* Request


{    
"email" : "abc",    
"phone_number" : "010-1234-5678",      
}

* Response

SUCCESS {   
"code" : 200,    
"password" : ""   ??
}

FAIL {    
"code" : 500,    
"message" : "No User"   
}

### 보드 생성

```python
POST /api/v1/boards
```

* Request


{    
"title" : "abc",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 보드 수정

```python
PUT /api/v1/boards/{board-id}
```

* Request


{    
"title" : "def",
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 보드 삭제

```python
DELETE /api/v1/boards/{board-id}
```

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 리스트 생성

```python
POST /api/v1/boards/{board-id}/lists
```

* Request


{    
"title" : "done",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 리스트 수정

```python
PUT /api/v1/boards/{board-id}/lists/{list-id}
```

* Request


{    
"title" : "doing",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 리스트 삭제

```python
DELETE /api/v1/boards/{board-id}/lists/{list-id}
```

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### task 생성

```python
POST /api/v1/boards/{board-id}/tasks
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### task 수정

```python
PUT /api/v1/boards/{boards-id}/tasks/{task-id}
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### task 삭제

```python
DELETE /api/v1/boards/{boards-id}/tasks/{task-id}
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 보드 내 검색

```python
GET /api/v1/boards/{boards-id}/{search-word}
```

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 특정 보드 조회

```python
GET /api/v1/boards/{boards-id}
```

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 멤버 추가 ????????

```python
POST /api/v1/boards/{boards-id}/members
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 캘린더 일정 등록

```python
POST /api/v1/calendar
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 할 일 등록

```python
POST /api/v1/todo/tasks
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 할 일 수정

```python
PUT /api/v1/todo/tasks/{task-id}
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 할 일 삭제

```python
DELETE /api/v1/todo/tasks/{task-id}
```

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 할 일 전체 조회

```python
GET /api/v1/todo
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}


### 특정 할 일 조회

```python
GET /api/v1/todo/tasks/{task-id}
```

* Request


{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}

### 할 일 검색

```python
GET /api/v1/todo/{search-word}
```

* Response

SUCCESS {   
"code" : 200,    
"message" : "Success"   
}

FAIL {    
"code" : 500,    
"message" : "Fail"   
}