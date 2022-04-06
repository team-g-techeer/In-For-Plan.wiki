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