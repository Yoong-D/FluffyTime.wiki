# 로그인 / 회원가입 API & View

## 로그인 / 회원가입 API 목록
### 📌 **아이디, 비밀번호 검증 API**
- **Method**: POST
- **URL**: `/api/users/login?redirectURL={redirectURL}`
- **Description**: 로그인 / 아이디(이메일), 비밀번호 검증
- **View Template**: x
- **Request Parameters**:
    - `redirectURL` : 리디렉션 경로
    - `email` : ID(이메일)
    - `password` : 비밀번호
- **Response Status Code**:
    - `200 ok` : access token cookie, refresh token cookie
    - `400 bad request` : 응답 코드, 메세지
    - `404 not found`: 응답 코드, 메세지
    - `401 unauthorized`: 응답 코드, 메세지
- **Response**
```json
{
    "code": "GE-010",
    "message": "잘못된 요청"
}
```
```json
{
    "code": "GE-001",
    "message": "유저를 찾을 수 없습니다"
}
```
```json
{
    "code": "LE-001",
    "message": "비밀번호가 일치하지 않습니다."
}
```

<br></br>

### 📌 **임시 회원가입 API**
- **Method**: POST
- **URL**: `/api/users/temp-join`
- **Description**: 임시 회원가입
- **View Template**: x
- **Request Parameters**:
    - email : 이메일(ID)
    - password : 패스워드
    - nickname : 유저명
- **Response Status Code**:
    - `200 ok` : 이메일, 유저명
    - `400 bad request` : 응답 코드, 응답 메세지
- **Response**
```json
{
	  "email": "user@example.com",
	  "nickname": "UserNickname"  
}
```
```json
{
    "code": "GE-010",
    "message": "잘못된 요청"
}
```
<br></br>

### 📌 **회원가입 API**
- **Method**: POST
- **URL**: `/api/users/join`
- **Description**: 회원가입
- **View Template**: x
- **Request Parameters**:
    - email : 이메일(ID)
- **Response Status Code**:
    - `200 ok` : 이메일, 유저명
    - `404 not found`: 응답 코드, 응답 메세지
    - `401 unauthorized` : 응답 코드, 응답 메세지
    - `400 bad request` : 응답 코드, 응답 메세지
- **Response**
```json
{
	  "email": "user@example.com",
	  "nickname": "UserNickname"  
}
```
```json
{
    "code": "JE-003",
    "message": "임시유저를 찾을 수 없습니다."
}
```
```json
{
    "code": "JE-004",
    "message": "인증되지 않은 임시유저"
}
```
```json
{
    "code": "GE-010",
    "message": "잘못된 요청"
}
```

<br></br>

### 📌 **유저명 중복 확인 API**
- **Method**:  GET
- **URL**: `/api/users/check-nickname`
- **Description**: 유저명 중복 확인
- **View Template**: X
- **Request Parameters**:
    - `nickname` : 유저명
- **Response Status Code**:
    - `200 ok` : 유저명 존재 여부
    - `400 ok` : 응답 코드, 응답 메세지
- **Response**
```json
{
    "isExists":false
}
```
```json
{
    "code": "JE-002",
    "message": "중복된 유저명이 존재합니다.",
}
```
<br></br>

📌 **이메일 중복 확인 API**
- **Method**:  GET
- **URL**: `/api/users/check-email`
- **Description**: 이메일 중복 확인
- **View Template**: X
- **Request Parameters**:
    - `email` : 이메일
- **Response Status Code**:
    - `200 ok` : 이메일 존재 여부
    - `400 ok` : 응답 코드, 응답 메세지
- **Response**
```json
{
    "isExists":false
}
```
```json
{
    "code": "JE-001",
    "message": "중복된 이메일이 존재합니다.",
}
```

<br></br>

### 📌 **이메일 인증번호 발송 요청 API**
- **Method**:  POST
- **URL**: `/api/users/email-certification/send`
- **Description**: 이메일 인증번호 발송 요청
- **View Template**: X
- **Request Parameters**:
    - `email` : 이메일
- **Response Status Code**:
    - `200 ok` : 발송 이메일
    - `400 bad request` : 응답코드, 응답메세지
- **Response**
```json
{
    "email" : "test1234@gmail.com"
}
```
```json
{
    "code": "JE-005",
    "message": "인증 메일 전송 실패"
}
```
```json
{
    "code": "GE-010",
    "message": "잘못된 요청"
}
```

<br></br>

### 📌 **이메일 인증 API**
- **Method**:  GET
- **URL**: `/api/users/email-certification`
- **Description**: 이메일 인증번호 발송 요청
- **View Template**: X
- **Request Parameters**:
    - `email` : 이메일
- **Response Status Code**:
    - `200 ok` : 인증 성공 이메일
    - `404 Not Found` : 응답 코드, 응답 메세지
    - `400 bad request` : 응답 코드, 응답 메세지
- **Response**
```json
{
    "email" : "test1234@gmail.com"
}
```
```json
{
    "code": "JE-003",
    "message": "임시유저를 찾을 수 없습니다"
}
```
```json
{
    "code": "GE-010",
    "message": "잘못된 요청"
}
```

<br></br>

***
## 로그인 / 회원가입 View 목록

### 📌 **로그인 화면**
- **Method**: GET
- **URL**: `/login`
- **Description**: 로그인 화면
- **View Template**: `login.html`
- **Request Parameters**: x
- **Response Status Code**:
    - `200 ok` : login 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>

### 📌 **회원가입 화면**
- **Method**: GET
- **URL**: `/join`
- **Description**: 회원가입 화면
- **View Template**: `join.html`
- **Request Parameters**: x
- **Response Status Code**:
    - `200 ok` : 회원가입 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>

### 📌 **이메일 인증 대기 화면**
- **Method**: GET
- **URL**: `/join/email-certificate/{email}`
- **Description**: 회원가입 화면
- **View Template**: `EmailCertificationStay.html`
- **Request Parameters**:
    - `email` : 인증 요청 이메일
- **Response Status Code**:
    - `200 ok` : 이메일 인증 요청 대기 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>

### 📌 **이메일 인증 결과 화면**
- **Method**: GET
- **URL**: `/join/email-certificate/result/{email}`
- **Description**: 이메일 인증 결과 화면
- **View Template**: `EmailCertificationResult.html`
- **Request Parameters**:
    - `email` : 인증 요청 이메일
- **Response Status Code**:
    - `200 ok` : 이메일 인증 결과 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>

### 📌 **회원가입 성공 화면**

- **Method**: GET**URL**: `/join/resul`
- **URL**: `/join/success`
- **Description**: 회원가입 성공 화면
- **View Template**: `joinSuccess.html`
- **Request Parameters**: x
- **Response Status Code**:
    - `200 ok` : 회원가입 성공 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>

### 📌 **회원가입 실패 화면**

- **Method**: GET
- **URL**: `/join/fail`
- **Description**: 회원가입 실패 화면
- **View Template**: `joinFail.html`
- **Request Parameters**: x
- **Response Status Code**:
    - `200 ok` : 회원가입 실패 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>
***
