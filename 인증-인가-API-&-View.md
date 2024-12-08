# 인증 / 인가 API & View

## 인증 / 인가 API 목록
### 📌 AccessToken 재발급
- **Method**: POST
- **URL**: `*/api/auth/refreshToken*`
- **Description**: RefreshToken 이용하여 AccessToken 재발급
- **View Template**: x
- **Request Parameters**: x
- **Response Status Code**:
    - `200 ok` : access token cookie
    - `401 unauthorized`: 응답 코드, 메세지
- **Response:**
```json
{
    "code": "JWTE-002",
    "message": "토큰을 찾을 수 없습니다."
}
```
```json
{
    "code": "JWTE-003",
    "message": "유효하지 않은 토큰"
}
```
***
## 인증 / 인가 View 목록