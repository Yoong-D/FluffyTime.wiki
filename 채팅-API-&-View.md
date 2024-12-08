# 채팅 API & View
## 채팅 API 목록

### 📌  토픽 목록 업로드 API

- **Method**: GET
- **URL**: `/chat/topics`
- **Description**: 토픽 목록 업로드
- **View Template**:
- **Request Parameters**
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok` : 토픽 목록 업로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "recipient" : "recipient list"
  "chatRoomList" : "chatRoom list"
  "recentChat" : "recentChat list"
}
```
```json
{
  "code": "JWTE-002",
  "message": "토큰을 찾을 수 없습니다."
}
```
```json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌  토픽 생성 API

- **Method**: PUT
- **URL**: `/chat/topics/{nickname}`
- **Description**: 토픽 생성
- **View Template**
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
    - `nickname` : 수신자 닉네임
- **Response Status Code**:
    - `200 ok` : 토픽 생성 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
 "chatRoomName" : "chatRoomName"
 "success" : "topic create result"
}
```
```json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}

```
```json
{
  "code": "JWTE-002",
  "message": "토큰을 찾을 수 없습니다."
}
```
```json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌  토픽 참여 API

- **Method**: GET
- **URL**: `/chat/topcis/{roomName}`
- **Description**: 토픽 참여
- **View Template**
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
    - `roomName` : 토픽 명
- **Response Status Code**:
    - `200 ok` : 토픽 참여 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
 "chatRoomName" : "chatRoomName"
 "success" : "topic join result"
}
```
```json
{
  "code": "JWTE-002",
  "message": "토큰을 찾을 수 없습니다."
}
```
```json
{
  "code": "DM-001",
  "message": "메시지방이 없습니다."
}
```
```json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌  수신자 정보 업로드 API

- **Method**: GET
- **URL**: `/chat/recipient/{nickName}`
- **Description**: 수신자 정보 업로드
- **View Template**
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
    - `nickname` : 수신자 닉네임
- **Response Status Code**:
    - `200 ok` : 수신자 정보 업로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "fileUrl" : "recipient profile Image File Url"
  "nickname" : "recipient nickname"
  "petName" : "petName"
}
```
```json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}

```
```json
{
  "code": "JWTE-002",
  "message": "토큰을 찾을 수 없습니다."
}
```
```json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌  채팅 내역 업로드 API

- **Method**: GET
- **URL**: `/chat/log/{roomName}`
- **Description**: 채팅 내역 업로드
- **View Template**
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
    - `roomName` : 토픽 명
- **Response Status Code**:
    - `200 ok` :
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "roomName" : "roomName"
  "sender" : "sender"
  "chatLog" : "chat log list"
}
```
```json
{
  "code": "JWTE-002",
  "message": "토큰을 찾을 수 없습니다."
}
```
```json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
***
## 채팅 View 목록

### 📌  채팅 화면 View
- **Method**: GET
- **URL**: `/chat`
- **Description**: 채팅 페이지 로드
- **View Template**: chat.html
- **Request Parameters**
- **Response Status Code**:
    - `200 ok` : 채팅 페이지 업로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지