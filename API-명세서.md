## 회원
### 회원가입

`POST /api/v1/users/signup`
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

### 로그인

`POST /api/v1/users/login`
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

`POST /api/v1/users/logout`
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

`POST /api/v1/users/{userid}`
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

`POST /api/v1/users/password`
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

`POST /api/v1/boards`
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

`PUT /api/v1/boards/{board-id}`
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

`DELETE /api/v1/boards/{board-id}`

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

`POST /api/v1/boards/{board-id}/lists`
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

`PUT /api/v1/boards/{board-id}/lists/{list-id}`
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

`DELETE /api/v1/boards/{board-id}/lists/{list-id}`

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

`POST /api/v1/boards/{boards-id}/tasks`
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