# 마이페이지 / 유저페이지 API & View

## 마이페이지 / 유저페이지 API 목록

### 📌 **마이페이지 정보 로드 API**
- **Method**: GET
- **URL**: `/api/mypage/info`
- **Description**: 마이페이지에 보여지는 유저 정보 로드
- **View Template**: X
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok` : 요청한 유저의 마이페이지 정보 로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "nickname": "User Nickname",
  "postList": "Post List",
  "followerCount" : "follower Count",
  "followCount" :  "follow Count",
  "petName" : "pet name",
  "petSex" : "Pet Sex",
  "petAge" : "Pet Age",
  "intro" : "User Intro",
  "fileUrl" : "profile Image Url"
}

```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "ME-001",
  "message": "마이페이지를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 **프로필 정보 로드 API**
- **Method**: GET
- **URL**: `/api/mypage/profiles/info`
- **Description**: 프로필 편집에 보여지는 프로필 정보 로드
- **View Template**: 
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok` : 나의 프로필 정보 로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "nickname": "Nickname",
  "email": "User Email",
  "intro": "Profile introduction",
  "petName": "Pet name",
  "petSex": "Pet sex",
  "petAge": "Pet age",
  "petCategory": "Pet category",
  "publicStatus": "Profile visibility status",
   "fileUrl" : "profile Image Url"
}
```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 **프로필 정보 업데이트 API**
- **Method**: PATCH
- **URL**: `/api/mypage/profiles/edit`
- **Description**: 사용자의 프로필 관련 정보를 업데이트
- **View Template**: X
- **Request Parameters**:
    - `nickname` : 유저명
    - `username` : 요청시 변경한 닉네임
    - `intro` : 소개
    - `petName` : 반려동물 이름
    - `petSex` : 반려동물 성별
    - `petAge` : 반려동물 나이
    - `PetCategory` : 반려동물 카테고리
    - `public_status` : 계정 공개 여부

- **Response Status Code**:
    - `200 ok` : 나의 프로필 업데이트 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "nickname": "Nickname",
  "email": "User Email",
  "intro": "Profile introduction",
  "petName": "Pet name",
  "petSex": "Pet sex",
  "petAge": "Pet age",
  "petCategory": "Pet category",
  "publicStatus": "Profile visibility status",
  "fileUrl" : "profile Image Url"
}
```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 **유저명 중복 확인 API**
- **Method**: GET
- **URL**: `/api/mypage/profiles/check-username`
- **Description**: 유저명 변경 중 중복 확인 
- **View Template**: X
- **Request Parameters**:
    - `nickname` : 유저명
- **Response Status Code**:
    - `200 ok` : 중복 확인 완료
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "result":"Nickname duplicate result"
}
```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 **프로필 이미지 삭제 API**
- **Method**: DELETE
- **URL**: `/api/mypage/profiles/images/delete`
- **Description**: 프로필 이미지 삭제
- **View Template**: X
- **Request Parameters**:
    - `nickname` : 유저명
- **Response Status Code**:
    - `200 ok` : 프로필 이미지 삭제 성공
    - `404 not found`: 응답 코드, 메세지
    - `422 Unprocessable Entity` : 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "result":"registration result"
}
```
``` json
{
  "code": "ME-002",
  "message": "이미지를 업로드해야합니다."
}
```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 **프로필 이미지 업데이트 API**
- **Method**: PATCH
- **URL**: `/api/mypage/profiles/images/edit`
- **Description**: 프로필 이미지 업데이트
- **View Template**: X
- **Request Parameters**:
    - `nickname` : 유저명
    - `MultipartFile` : 파일
- **Response Status Code**:
    - `200 ok` : 프로필 이미지 수정 성공
    - `404 not found`: 응답 코드, 메세지
    - `422 Unprocessable Entity` : 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "result":"registration result"
}
```
``` json
{
  "code": "ME-002",
  "message": "이미지를 업로드해야합니다."
}
```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 **회원 탈퇴 API**
- **Method**: POST
- **URL**: `/api/users/withdraw`
- **Description**: 회원 탈퇴
- **View Template**: X
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
    - `HttpServletResponse`: 서버의 HTTP 응답
- **Response Status Code**:
    - `200 ok` : 유저 탈퇴 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "result":"registration result"
}
```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 **유저페이지 정보 로드API**
- **Method**: GET
- **URL**: `/api/users/pages`
- **Description**: 유저페이지에 보여지는 유저 정보 로드
- **View Template**: X
- **Request Parameters**:
    - `nickname` : 유저명
- **Response Status Code**:
    - `200 ok` : 유저 정보 로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "postList": "Post List",
  "followerCount" : "follower Count",
  "followCount" :  "follow Count",
  "petName" : "pet name",
  "petSex" : "Pet Sex",
  "petAge" : "Pet Age",
  "intro" : "User Intro",
  "fileUrl" : "profile Image Url"
}
```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
### 📌 유저 차단 API

- **Method**: POST
- **URL**: `/api/users/block`
- **Description**: 유저를 차단
- **View Template**:
- **Request Parameters**:
    - `HttpServletRequest`: 클라이언트의 HTTP 요청
    - `nickname`: 차단할 유저 닉네임
- **Response Status Code**:
    - `200 ok`: 유저 차단 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**

```json
{
  "userBlockResult" : "user block result"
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
### 📌 유저 차단 해제 API

- **Method**: DELETE
- **URL**: `/api/users/unblock`
- **Description**: 유저 차단을 해제
- **View Template**:
- **Request Parameters**:
    - `HttpServletRequest`: 클라이언트의 HTTP 요청
    - `nickname`: 차단 해제할 유저 닉네임
- **Response Status Code**:
    - `200 ok`: 유저 차단 해제 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**

```json
{
  "userBlockResult" : "user unblock result"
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
```json
{
  "code": "GE-009",
  "message": "서버 에러"
}

```
### 📌 유저 차단 목록 업로드 API
- **Method**: GET
- **URL**: `/api/users/block/list`
- **Description**: 차단한 유저의 목록 로드
- **View Template**:
- **Request Parameters**:
    - `HttpServletRequest`: 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok`: 유저 차단 목록 로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "blockUserList" : "user block list"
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
## 마이페이지 / 유저페이지 View 목록

### 📌 **마이페이지 화면 View**
- **Method**: GET
- **URL**: `/mypage/{id}`
- **Description**: 마이페이지 페이지 로드
- **View Template**: mypages.html
- **Request Parameters**:
    - `nickname` : 유저명
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok` : 마이페이지 페이지 로드 성공
 
### 📌 **프로필 편집 화면 View**
- **Method**: GET
- **URL**: `/mypage/profile/edit/{id}`
- **Description**: 사용자의 프로필 편집(화면) 페이지 로드
- **View Template**: /mypage/edit.htm
- **Request Parameters**:
    - `nickname` : 유저명
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok` : 프로필 편집 페이지 로드 성공
### 📌 **유저페이지 화면 View**
- **Method**: GET
- **URL**: ` /userpages/{id}`
- **Description**: 유저페이지 로드
- **View Template**: /users/userpages.html
- **Request Parameters**:
    - `nickname` : 유저명
- **Response Status Code**:
    - `200 ok` : 유저페이지 로드 성공 
