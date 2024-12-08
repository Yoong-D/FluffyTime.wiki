#  관리자 페이지 API & View

## 관리자 페이지 API 목록
### 📌 **사용자 일일  등록 통계 불러오기 API**
- **Method**: GET
- **URL**: `/api/admin/statistics/user`
- **Description**: 사용자 일일  등록 통계 불러오기
- **View Template**: x
- **Request Parameters**:
    - `redirectURL` : 리디렉션 경로
    - `email` : ID(이메일)
    - `password` : 비밀번호
- **Response Status Code**:
    - `200 ok` : 200 ok : {요일:가입자 수}
- **Response**
```json
{
	  "2024-09-05": 12,
	  "2024-09-04": 8,
	  "2024-09-03": 21,
	  "2024-09-02": 33,
	  "2024-09-01": 42,
	  ...
}
```

<br></br>

### 📌 **콘텐츠 일일  등록 통계 불러오기 API**
- **Method**: GET
- **URL**: `/api/admin/statistics/contents`
- **Description**: 콘텐츠 일일  등록 통계 불러오기
- **View Template**: x
- **Request Parameters**:
    - `redirectURL` : 리디렉션 경로
    - `email` : ID(이메일)
    - `password` : 비밀번호
- **Response Status Code**:
    - `200 ok` : 200 ok : {요일:콘텐츠 등록 수}
- **Response**
```json
{
	  "2024-09-05": 12,
	  "2024-09-04": 8,
	  "2024-09-03": 21,
	  "2024-09-02": 33,
	  "2024-09-01": 42,
	  ...
}
```

<br></br>

### 📌 **사용자 목록 불러오기 (페이징) API**
- **Method**: GET
- **URL**: `/api/admin/managment/user`
- **Description**: 사용자 목록 불러오기 (페이징)
- **View Template**: x
- **Request Parameters**:
    - `page` : 페이지
- **Response Status Code**:
    - `200 ok` : 사용자 목록
- **Response**
```json
{
	  {
		  "userId":"test123",
		  "email":"test11@gmail.com",
		  "nickname":"ii1_123",
		  "loginType":"Social",
		  "registrationAt":"2024-08-14 02:40:48.528788",
		  "roles":["USER","ADMIN"]
	  },
	  ...
}
```
***

## 관리자 페이지 View 목록

### 📌 **관리자 페이지 통계 화면**
- **Method**: GET
- **URL**: `/admin`
- **Description**: 관리자 페이지 통계 화면
- **View Template**: `admin.html`
- **Request Parameters**: x
- **Response Status Code**:
    - `200 ok` : admin 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>

### 📌 **관리자 페이지 사용자 관리 화면**
- **Method**: GET
- **URL**: `/admin/user`
- **Description**: 관리자 사용자 관리 화면
- **View Template**: `userManagementPage.html`
- **Request Parameters**: x
- **Response Status Code**:
    - `200 ok` : userManagementPage 페이지 렌더링
    - `404 ok` : Error Page 페이지 렌더링

<br></br>


