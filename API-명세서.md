## 회원
### 회원가입

`POST /api/v1/users/signup`
* Request

`
{
"email" : "abc", /n
"password" : " ", /n
"phone_number" : "010-1234-5678",/n
"name" : "홍길동", /n
}
`
* Response

`SUCCESS { "code" : 200, "message" : "Success" }`

`FAIL { "code" : 500, "message" : "Fail" }`