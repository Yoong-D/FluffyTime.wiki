# 알림 API & View

## 알림 API 목록
### 📌 **알림 화면**
- **Method**: GET
- **URL**: `/notifications`
- **Description**: 알림 확인 화면
- **View Template**: notificationView.html
- **Request Parameters**:x
- **Response Status Code**:
    - `200 OK`: 알림 페이지 렌더링
    - `404 Not Found` : Error Page 렌더링
***
### 📌 **알림 전송**
- **Method**: GET
- **URL**: `/api/notifications/stream`
- **Description**: 알림 전송
- **Request Parameters**:
    - `userId` : 알림을 받을 유저 아이디
- **Response Status Code**:
    - `200 OK`: SseEmitter 연결
***
### 📌 **현재 유저 조회**
- **Method**: GET
- **URL**: `/api/notifications/current-user`
- **Description**: 알림 받을 사용자 정보를 얻어옴
- **Request Parameters**:
    - `HttpServletRequest` : 현재 로그인 한 사용자의 accessToken
- **Response Status Code**:
    - `200 OK`: 현재 로그인한 사용자의 아이디, 닉네임
- **Response**:
```json
{
	"data": {
		"userId": 123,
		"nickname": "abc"
	}
}
```
***
### 📌 **알림 조회**
- **Method**: GET
- **URL**: `/api/notifications/all`
- **Description**: 알림들을 조회
- **Request Parameters**:
    - `userId` : 알림을 받은 유저 아이디(현재 로그인 아이디)
- **Response Status Code**:
    - `200 OK`: 알림 목록
- **Response**:
```json
{
	"data": {
		"notificationId": 1,
		"message": "message",
                ...
	}
}
```
***
### 📌 **알림 읽음 상태 변경**
- **Method**: POST
- **URL**: `/api/notifications/{notificationId}/read`
- **Description**: 알림 읽음 상태를 변경
- **Request Parameters**:
    - `notificationId` : 알림 ID
- **Response Status Code**:
    - `200 OK`: 읽음 상태 변경 성공 여부
***
### 📌 **알림 삭제**
- **Method**: DELETE
- **URL**: `/api/notifications/{notificationId}/delete`
- **Description**: 알림 삭제
- **Request Parameters**:
    - `notificationId` : 알림 ID
- **Response Status Code**:
    - `200 OK`: 읽음 삭제 성공 여부
***

### 📌 **관리자 알림 SSE 연결**
- **Method**: GET
- **URL**: `/api/notifications/admin/connect`
- **Description**: 관리자 알림 SSE 연결
- **Request Parameters**: 
    - x
- **Response Status Code**:
    - `200 OK`:  sseEmitter event data
- **Response**:
```json
// text type
{
		data: Admin Connected successfully
}
```
***

### 📌 **사용자 등록, 삭제 알림**
- **Method**: GET
- **URL**: `/api/notifications/admin/joinNotification`
- **Description**: 사용자 등록, 삭제 알림
- **Request Parameters**: 
    - x
- **Response Status Code**:
    - `200 OK`:  sseEmitter event data
- **Response**:
```json
// text type
{
	adminNotificationId: 49, 
	message: '[rjsgud1956@naver.com]\n유저가 계정을 삭제하였습니다.', 
	type: 'JOIN_NOTIFICATION', 
	createdAt: '2024-09-05T01:47:33.850970994'
}
```
***

### 📌 **콘텐츠 등록 삭제 알림**
- **Method**: GET
- **URL**: `/api/notifications/admin/postNotification`
- **Description**: 콘텐츠 등록 삭제 알림
- **Request Parameters**: 
    - x
- **Response Status Code**:
    - `200 OK`:  sseEmitter event data
- **Response**:
```json
// text type
{
	adminNotificationId: 47, 
	message: '[rjsgud19566@gmail.com]\n게시물 ID : 25번\n게시물을 등록하였습니다.', 
	type: 'POST_NOTIFICATION', 
	createdAt: '2024-09-05T01:44:23.598218075'
}
```
***
