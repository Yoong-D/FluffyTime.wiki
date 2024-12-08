# 북마크 API & View

## 북마크 API 목록
### 📌 **북마크 생성하기**

- **Method**: GET
- **URL**: `/api/bookmarks/reg`
- **Description**: 게시글에 대한 북마크를 생성합니다.
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 ok`: 북마크 성공
```
{
  "bookmarkId": Long,
  "postId": Long,
  "userId": Long
}
```

```
{
  "errorCode": "BE-001",
  "errorMessage": "이미 이 게시물에 대한 북마크가 존재합니다."
}

```
***
### 📌 **북마크 삭제하기**

- **Method**: POST
- **URL**: `/api/bookmarks/delete/{bookmarkId}`
- **Description**:  북마크 ID를 통해 특정 북마크를 삭제합니다.
- **Request Parameters**:
    - `bookmarkId`: 삭제할 북마크 ID
- **Response Status Code**:
    - `200 OK`:  북마크 삭제 성공
```
{
  "errorCode": "BE-002",
  "errorMessage": "북마크를 찾을 수 없습니다."
}

```
***

### 📌 **사용자가 북마크한 게시물 목록 조회하기**

- **Method**: GET
- **URL**: `/api/bookmarks/user/{userId}`
- **Description**: 특정 사용자가 북마크한 게시물들의 목록을 조회합니다.
- **Request Parameters:**
    - `userId`: 유저 ID
    - `HttpServletRequest`: 사용자 인증 및 세션 정보가 포함
- **Response Status Code**:
    - `200 OK`: 요청 성공 시 북마크 목록을 반환
- **Response:**
```
[
  {
    "bookmarkId": Long,
    "userId": Long,
    "postId": Long
  }
]
```
***
### 📌 **사용자가 북마크한 사용자 조회하기**

- **Method**: GET
- **URL**: `/api/bookmarks/post/{postId}`
- **Description**: 특정 게시물을 북마크한 사용자들의 정보를 조회합니다.
- **Request Parameters:**
    - `postId`: 게시물 ID
- **Response Status Code**:
    - `200 OK`: 요청 성공 시 게시물을 북마크한 사용자 목록을 반환
- **Response:**
```
[
  {
    "bookmarkId": Long,
    "userId": Long,
    "postId": Long
  }
]
```
***
### 📌 **사용자가 게시물을 북마크했는지 조회하기**

- **Method**: GET
- **URL**: `/api/bookmarks/check`
- **Description**: 사용자가 특정 게시물을 북마크했는지 확인합니다.
- **Request Parameters:**
    - `postId`: 게시물 ID
    - `HttpServletRequest`: 사용자 인증 및 세션 정보가 포함
- **Response Status Code**:
    - `200 OK`: 북마크 여부를 반환
- **Response:**
```
{
  "isBookmarked": true
}
```

