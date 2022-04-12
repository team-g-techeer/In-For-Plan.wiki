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
SUCCESS { "code" : 201, "message" : "Success" }
```

```json
FAIL { "code" : 400, "message" : "Fail" },
FAIL { "code" : 409, "message" : "already exist" } #메일 주소가 이미 있는 경우
```

### 로그인

```python
POST /api/v1/users/login
```

* Request

```json
{    
"email" : "abc",    
"password" : " ", 
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 400, "message" : "email or password is incorrect" }
```

### 로그아웃

```python
POST /api/v1/users/logout
```

* Request

```json
{    
"email" : "abc",    
"user-token" : " ",
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 아이디찾기

```python
POST /api/v1/users/{userid}
```

* Request

```json
{       
"phone_number" : "010-1234-5678",      
"name" : "홍길동", ??    
}
```

* Response

```json
SUCCESS { "code" : 200, "email" : "a@a.com" }
```

```json
FAIL { "code" : 500, "message" : "No user" }
```

### 비밀번호찾기

```python
POST /api/v1/users/password
```

* Request

```json
{    
"email" : "abc",    
"phone_number" : "010-1234-5678",      
}
```

* Response

```json
SUCCESS { "code" : 200, "password" : "" ?? }
```

```json
FAIL { "code" : 500, "message" : "No User" }
```



## 칸반보드
### 프로젝트 생성

```python
POST /api/v1/projects
```

* Request

```json
{    
"title" : "abc",   
"member" : "a@a.com", "b@b.com",
}
```

* Response

```json
SUCCESS { "code" : 201, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 프로젝트 수정

```python
PUT /api/v1/projects/{project-id}
```

* Request

```json
{    
"title" : "def",
"member" : "a@a.com", "b@b.com", "c@c.com",
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 프로젝트 삭제

```python
DELETE /api/v1/projects/{project-id}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 리스트 생성

```python
POST /api/v1/projects/{project-id}/lists
```

* Request

```json
{    
"list_name" : "done",    
}
```

* Response

```json
SUCCESS { "code" : 201, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 리스트 수정

```python
PUT /api/v1/projects/{project-id}/lists/{list-id}
```

* Request

```json
{    
"list_name" : "doing",    
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 리스트 삭제

```python
DELETE /api/v1/projects/{project-id}/lists/{list-id}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### task 생성

```python
POST /api/v1/projects/{project-id}/tasks
```

* Request

```json
{    
"task_name" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",   
"label" : "yellow", "red",
"member" : "a@a.com",
"attachment" : "url",
}
```

* Response

```json
SUCCESS { "code" : 201, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### task 수정

```python
PUT /api/v1/projects/{project-id}/tasks/{task-id}
```

* Request

```json
{    
"title" : "techeer meeting",
"description" : "deciding what to do~",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
"label" : "yellow", "red",
"member" : "a@a.com", "c@c.com"
"attachment" : "url",
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### task 삭제

```python
DELETE /api/v1/projects/{project-id}/tasks/{task-id}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### 프로젝트 내 검색

```python
GET /api/v1/projects/{project-id}/{search-word}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### 특정 보드 조회

```python
GET /api/v1/projects/{project-id}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 멤버 추가 ????????

```python
POST /api/v1/projects/{project-id}/members
```

* Request

```json
{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```



## 캘린더
### 캘린더 일정 등록

```python
POST /api/v1/calendar
```

* Request

```json
{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```



## Todo
### 할 일 등록

```python
POST /api/v1/todo/tasks
```

* Request

```json
{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### 할 일 수정

```python
PUT /api/v1/todo/tasks/{task-id}
```

* Request

```json
{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### 할 일 삭제

```python
DELETE /api/v1/todo/tasks/{task-id}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### 할 일 전체 조회

```python
GET /api/v1/todo
```

* Request

```json
{    
"title" : "do sth",
"description" : "techeer meeting",
"start_date" : "0000-00-00",
"end_date" : "0000-00-00",    
}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```


### 특정 할 일 조회

```python
GET /api/v1/todo/tasks/{task-id}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```

### 할 일 검색

```python
GET /api/v1/todo/{search-word}
```

* Response

```json
SUCCESS { "code" : 200, "message" : "Success" }
```

```json
FAIL { "code" : 500, "message" : "Fail" }
```