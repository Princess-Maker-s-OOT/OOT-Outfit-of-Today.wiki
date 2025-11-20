# API 문서

## Base URL
- 개발: http://localhost:8080/api
- 프로덕션: https://api.outfit-of-today.com

## 버전: v1 (2025-11-20)

## JWT 인증
- Access Token: 1시간
- Refresh Token: 14일
- 내용: Bearer {token}

---

## 주요 API

### 로그인
POST /api/v1/auth/login

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

### 회원가입
POST /api/v1/auth/register

```json
{
  "email": "user@example.com",
  "password": "password123",
  "username": "john"
}
```

### 옷장 조회
GET /api/v1/outfits
- Authorization: Bearer {token}
- Query: page=0, size=20, sort=createdAt,DESC

### 옷장 등록
POST /api/v1/outfits

```json
{
  "name": "나맹 먹는 날",
  "items": [1, 2, 3]
}
```

### 거래 등록
POST /api/v1/trades

```json
{
  "title": "중고 나맹 판매",
  "description": "낙싱도 준나주는 나맹",
  "images": ["url1", "url2"],
  "price": 15000,
  "itemId": 123
}
```

---

## HTTP Status Code
- 200: OK
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Internal Server Error

---

## 에러 응답 형식

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "상세한 에러 메시지",
    "timestamp": "2025-11-20T10:00:00Z"
  }
}
```

---

## 참고 도구
- Swagger: http://localhost:8080/swagger-ui.html
- Postman 컴\ub809션 단주 중
- cURL, K6 성능 테스트 가능