### 회원가입&로그인

Request

```jsx
POST /login
{
	name: "이름"
}
```

Response

```jsx
200 or 201
{
	token: "토큰"
}
```

### 사용자 정보 조회

Request

```jsx
GET /member
Authorization: Bearer 이것은토큰
```

Response

```jsx
200
{
	id: 1,
	name: "이름"
}
```

### 회고 시간 조회

Request

```jsx
GET /time
Authorization: Bearer 이것은토큰
```

Response

```jsx
200 ok
{
    [
        {
            id: 1,
            conferenceTime: "18:00:00"
        },
        {
            id: 2,
            conferenceTime: "22:00:00"
        }
    ]
}
```

### 회고 신청

Request

```jsx
POST /time
Authorization: Bearer 이것은토큰
{
	conferenceTimeId: 1 or 2 (6 or 10). //회의 시간 아이디
	memberId: 1 // 멤버 아이디
}
```

Response

```jsx
200 ok
```

### 회고 삭제

Request

```jsx
DELETE /time
Authorization: Bearer 이것은토큰
{
	conferenceTimeId: 1 or 2 (6 or 10). //회의 시간 아이디
	memberId: 1 // 멤버 아이디
}
```

Response

```jsx
204 noContent
```

### 회고 목록 조회

Request

```jsx
GET /time/1 or 2 
Authorization: Bearer 이것은토큰
```

Response

```jsx
200 ok
{
	conferenceTimeId: 1 or 2, //회의시간 아이디
	members: [
		{ id: 1, name: "이름" },
		{ id: 2, name: "이름" }
	]
}
```

### 페어 매칭 조회

Request

```jsx
GET /pair?6 or 10
Authorization: Bearer 이것은토큰
```

Reponse

```jsx
200 ok
{
	time: 6 or 10,
	pairs: [
		{
			id: 페어에도 아이디가 있나요?,
			members: [
				{ id: 1, name: "이름" },
				{ id: 2, name: "이름" }
			]
		},
		{
			id: 2,
			members: [
				{ id: 3, name: "이름" },
				{ id: 4, name: "이름" }
			]
		},
	]
}
```

### 예외 발생
Response
```jsx
에러 코드 (400, 401, 404, ...)
{
	message: "이러저러한 에러입니다."
}
```