# 회원 로그인/회원가입
### Request
```json
POST /api/login
Content-Type: application/json;charset=UTF-8

{
  "name": "이름"
}
```

### Response
```json
200 OK or 201 Created
Content-Type: application/json

{
  "token" : "아주좋은토큰"
}
```