# 좋아요 API & View

## 좋아요 API 목록
### 📌 **게시물 좋아요 기능**
- **Method**: POST
- **URL**: `/api/likes/post/{postId}`
- **Description**: 게시글 좋아요
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 데이터 목록
    - `404 Not Found` : 좋아요를 할 게시글 찾을 수 없음
    - `400 Bad Request` : 데이터 요청 잘못됨
- **Response:**
```json
{
	"data": {
		"userId": 123,
		"nickname": "abc",
		"likeCount": 1,
		"isLiked": true
	}
}
```
```json
{
  "code": "GE-002",
  "message": "게시글을 찾을 수 없습니다"
}
```
***
### 📌 **게시물 좋아요 취소 기능**
- **Method**: DELETE
- **URL**: `/api/likes/post/{postId}`
- **Description**: 게시글 좋아요 취소
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 데이터 목록
    - `404 Not Found` : 좋아요를 할 게시글 찾을 수 없음
- **Response:**
```json
{
	"data": {
		"userId": 123,
		"nickname": "abc",
		"likeCount": 1,
		"isLiked": false
	}
}
```
***
### 📌 **게시물 좋아요 목록 조회 **
- **Method**: GET
- **URL**: `/api/likes/post/{postId}/list`
- **Description**: 게시글 좋아요를 한 유저 목록 조회
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 한 유저 목록
- **Response:**
```json
{
  "data": {
    "likesuser": {
     "userId": 456,
     "nickname": "user1",
     ...
     }
   }
}
```
***
### 📌 **댓글 좋아요 기능**
- **Method**: POST
- **URL**: `/api/like/comment/{commentId}`
- **Description**: 댓글 좋아요/취소
- **Request Parameters**:
    - `commentId` : 댓글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 업데이트 성공
    - `404 Not Found` : 좋아요 할 댓글을 찾을 수 없음
    - `400 Bad Request` : 데이터 요청 잘못됨
    - **Response:**
```json
{
	"data": {
		"userId": 123,
		"nickname": "abc",
		"likeCount": 1,
		"isLiked": true
	}
}
```
```json
{
  "code": "GE-003",
  "message": "댓글을 찾을 수 없습니다"
}
```
***
### 📌 **댓글 좋아요 취소 기능**
- **Method**: DELETE
- **URL**: `/api/like/comment/{commentId}`
- **Description**: 댓글 좋아요 취소
- **Request Parameters**:
    - `commentId` : 댓글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 업데이트 성공
    - `404 Not Found` : 좋아요 할 댓글을 찾을 수 없음
    - **Response:**
```json
{
	"data": {
		"userId": 123,
		"nickname": "abc",
		"likeCount": 1,
		"isLiked": false
	}
}
```
***
### 📌 **댓글 좋아요 목록 조회**
- **Method**: GET
- **URL**: `/api/likes/cooment/{commentId}/list`
- **Description**: 댓글 좋아요를 한 유저 목록 조회
- **Request Parameters**:
    - `commentId` : 댓글 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 한 유저 목록
- **Response:**
```json
{
  "data": {
    "likesuser": {
     "userId": 456,
     "nickname": "user1",
     ...
     }
   }
}
```
***
### 📌 **답글 좋아요 기능**
- **Method**: POST
- **URL**: `/api/like/reply/{replyId}`
- **Description**: 답글 좋아요
- **Request Parameters**:
    - `replyId` : 답글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 업데이트 성공
    - `404 Not Found` : 좋아요 할 답글을 찾을 수 없음
    - `400 Bad Request` : 데이터 요청 잘못됨
- **Response:**
```json
{
	"data": {
		"userId": 123,
		"nickname": "abc",
		"likeCount": 1,
		"isLiked": true
	}
}
```
```json
{
  "code": "GE-004",
  "message": "답글을 찾을 수 없습니다"
}
```
***
### 📌 **답글 좋아요 취소 기능**
- **Method**: DELETE
- **URL**: `/api/like/reply/{replyId}`
- **Description**: 답글 좋아요 취소
- **Request Parameters**:
    - `replyId` : 답글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 업데이트 성공
    - `404 Not Found` : 좋아요 할 답글을 찾을 수 없음
    - `400 Bad Request` : 데이터 요청 잘못됨
- **Response:**
```json
{
	"data": {
		"userId": 123,
		"nickname": "abc",
		"likeCount": 1,
		"isLiked": false
	}
}
```
***
### 📌 **답글 좋아요 목록 조회**
- **Method**: GET
- **URL**: `/api/likes/reply/{replyId}/list`
- **Description**: 답글 좋아요를 한 유저 목록 조회
- **Request Parameters**:
    - `replyId` : 답글 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 한 유저 목록
- **Response:**
```json
{
  "data": {
    "likesuser": {
     "userId": 456,
     "nickname": "user1",
     ...
     }
   }
}
```