# 게시물 / 릴스 /댓글 / 답글 API & View

## 게시물 / 릴스 / 댓글 / 답글 API 목록
### 📌 **댓글 등록**

- **Method**: GET
- **URL**: `/api/comments/reg`
- **Description**: 댓글 등록
- **View Template:** X
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `userId` : 유저 ID
    - `content` : 댓글 내용
    - `createdAt` : 댓글 생성일자
- **Response Status Code**:
    - `201 Created`: 댓글 등록 성공
    - `400 Bad Request`: 입력 값 오류
***
### 📌 **댓글 삭제**

- **Method**: DELETE
- **URL**: `/api/comments/delete/{commentId}`
- **Description**: 댓글 삭제
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
- **Response Status Code**:
    - `200 OK`: 댓글 삭제 성공
    - `400 Bad Request`: 댓글 아이디 값 잘못됨
***
### 📌 **댓글 수정**

- **Method**: PUT
- **URL**: `/api/comments/edit/{commentId}`
- **Description**: 댓글 수정
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
- **Response Status Code**:
    - `200 OK`: 댓글 수정 성공
    - `400 Bad Request`: 댓글 아이디 값 잘못됨
***
### 📌 **댓글 조회**

- **Method**: GET
- **URL**: `/api/comments/post/{postId}`
- **Description**: 댓글 목록 조회
- **View Template**: X
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 OK`: 댓글 목록 (Array)
- **Response**:
```json
{
  "message": "댓글 조회 성공!"
  "data": {
		"comment": {
		"commentId": 1,
		"postId": 1,
		"content": "content",
		"createdAt": "2024-07-30",
		...
		}
	}
}
```
***
### 📌 **답글 등록**

- **Method**: GET
- **URL**: `/api/replies/reg`
- **Description**: 답글 등록
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
    - `userId` : 유저 ID
    - `content` : 답글 내용
    - `createdAt` : 답글 생성일자
- **Response Status Code**:
    - `201 Created`: 답글 작성 성공
***
### 📌 **답글 삭제**

- **Method**: DELETE
- **URL**: `/api/replies/delete/{replyId}`
- **Description**: 답글 삭제
- **View Template**:
- **Request Parameters**:
    - `replyId` : 답글 ID
- **Response Status Code**:
    - `200 OK`: 답글 삭제 성공
    - `400 Bad Request`: 답글 아이디 요청 잘못됨
***
### 📌 **답글 수정**

- **Method**: PUT
- **URL**: `/api/replies/edit/{replyId}`
- **Description**: 댓글 수정
- **View Template**: X
- **Request Parameters**:
    - `replyId` : 답글 ID
- **Response Status Code**:
    - `200 OK`: 답글 수정 성공
    - `400 Bad Request`: 답글 아이디 요청 잘못됨
***
### 📌 **답글 조회**

- **Method**: GET
- **URL**: `/api/replies/comment/{commentId}`
- **Description**: 답글 목록 조회
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
- **Response Status Code**:
    - `200 OK`: 답글 목록
- **Response**:
```json
{
    {
  "message": "답글 조회 성공!"
  "data": {
		"reply": {
		"replyId": 1,
		"commentId": 1,
		"content": "content",
		"createdAt": "2024-07-30",
		...
		}
	}
}
}
```
***
### 📌 **게시글 상세보기 화면**

- **Method**: GET
- **URL**: `/posts/detail/{id}`
- **Description**: 게시글 상세보기 화면
- **View Template**: `/posts/postDetail.html`
- **Request Parameters**: 없음
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 ok`: 게시글 상세보기 화면 성공

***
### 📌 **새 게시물 등록하기 화면**

- **Method**: GET
- **URL:**  `/common/createModal.html`
- **Description**: 게시물 새 게시물 등록하기 화면
- **View Template**: 모달창으로 등록됨
- **Request Parameters**:
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 ok`  :  새 게시물 등록하기 화면

***
### 📌 **게시물 상세보기 조회**

- **Method**: GET
- **URL:**  `/api/posts/detail/{id}`
- **Description**: 게시물 상세보기
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 ok`  : 게시글 상세보기 조회 성공
    - `404 not found`: 응답 코드, 응답 메세지
- **Response:**

```json
{
    "code": GE-001,
    "message": "유저를 찾을 수 없습니다"
}

```

```json
{
    "code": GE-002,
    "message": "게시글을 찾을 수 없습니다"
}

```

***
### 📌 **게시물 등록하기**

- **Method**: POST
- **URL:** `/api/posts/reg`
- **Description**: 게시물 등록하기
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `content` : 내용
    - `created_at` : 생성일
    - `updated_at` : 수정일
    - `userId` : 유저 ID
    - `temp_status` : 임시저장 유무(0이 임시저장)
- **Response Status Code**:
    - `200 ok`  : 게시글 등록 성공
    - `400 bad request` : 응답 코드, 응답 메세지
    - `404 not found`: 응답 코드, 메세지
    - `415 Unsupported Media Type` :응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response:**

```json
{
   "postId": "Post Id",
   "content": "게시글 등록하는 내용",
   "created_at": "생성일",
   "updated_at": null
   "userId": "User Id"
   "temp_status": "1",
   
}
```

```json
{
    "code": GE-001,
    "message": "유저를 찾을 수 없습니다"
}

```

```json
{
    "code": GE-002,
    "message": "게시글을 찾을 수 없습니다"
}

```

```json
{
    "code": GE-009,
    "message": "서버 에러"
}

```

```json
{
    "code": PE-001,
    "message": "최대 10개의 이미지만 업로드할 수 있습니다."
}

```

```json
{
    "code": PE-002,
    "message": "파일 업로드 실패했습니다."
}

```

```json
{
    "code": PE-003,
    "message": "파일 크기가 허용 범위를 초과했습니다."
}

```

```json
{
    "code": PE-004,
    "message": "지원하지 않는 파일 형식입니다."
}

```

```json
{
    "code": PE-005,
    "message": "본문 길이가 2200자를 초과했습니다."
}

```

***
### 📌 **게시물 수정하기**

- **Method**: POST
- **URL:** `/api/posts/edit`
- **Description**: 게시물 수정하기
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `content` : 내용
    - `created_at` : 생성일
    - `updated_at` : 수정일
    - `userId` : 유저 ID
    - `temp_status` : 임시저장 유무(0이 임시저장)
- **Response Status Code**:
    - `200 ok`  : 게시글 수정 성공
    - `400 bad request` : 응답 코드, 응답 메세지
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response:**

```json
{
   "postId": "Post Id",
   "content": "게시글 등록하는 내용",
   "created_at": "생성일",
   "updated_at": "수정일"
   "userId": "User Id"
   "temp_status": "1",
   
}
```

```json
{
    "code": GE-001,
    "message": "유저를 찾을 수 없습니다"
}

```

```json
{
    "code": GE-002,
    "message": "게시글을 찾을 수 없습니다"
}

```

```json
{
    "code": GE-009,
    "message": "서버 에러"
}

```

```json
{
    "code": PE-005,
    "message": "본문 길이가 2200자를 초과했습니다."
}

```

***
### 📌 **게시물 삭제하기**

- **Method**: POST
- **URL:** `/api/posts/delete`
- **Description**: 게시물 삭제하기
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 ok`  : 게시글 삭제 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response:**

```json
{
    "code": GE-001,
    "message": "유저를 찾을 수 없습니다"
}

```

```json
{
    "code": GE-002,
    "message": "게시글을 찾을 수 없습니다"
}

```

```json
{
    "code": GE-009,
    "message": "서버 에러"
}

```

***
### 📌 **게시물 파일 등록**

- **Method**: POST
- **URL:** `/api/posts/upload`
- **Description**: 게시물 이미지 등록하기
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `image_id` : 이미지 ID
    - `filename` : 파일 이름
    - `filepath` : 파일 주소 (버킷 주소)
    - `filesize` : 파일 크기
    - `userId` : 유저 ID
    - `mimetype` : 파일 타입(jpeg)
    - `description` : 이미지에 대한 설명
    - `upload_date` : 등록일
- **Response Status Code**:
    - `200 ok`  : 이미지 등록 성공
- **Response:**

```json
{
  "postId": "post Id",
  "imageId": "Image Id",
  "filename": "5acb10ff-a42c-4020-8b43-05d693bb2419_333333.JPG",
  "filepath": "https://fluffytime-bucket.s3.ap-northeast-2.amazonaws.com/d6a89bac-a0a6-419d-8ba9-0b5452e13547_3.JPG",
  "filesize": 65063,
  "userId": "User Id",
  "mimetype": "image/jpeg",
  "description": null,
  "uploadDate": "등록일"
}

```

***
### 📌 **게시물 임시 등록**

- **Method**: POST
- **URL:** `/api/posts/temp-reg`
- **Description**: 게시물 임시등록
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `content` : 내용
    - `created_at` : 생성일
    - `updated_at` : 수정일
    - `userId` : 유저 ID
    - `temp_status` : 임시저장 유무(0이 임시저장)
- **Response Status Code**:
    - `200 ok`  : 임시 등록 성공
    - `400 bad request` : 응답 코드, 응답 메세지
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response:**

```json
{
   "postId": "Post Id",
   "content": "게시글 등록하는 내용",
   "created_at": "생성일",
   "updated_at": null
   "userId": "User Id"
   "temp_status": "0",
   
}
```

```json
{
    "code": GE-001,
    "message": "유저를 찾을 수 없습니다"
}

```

```json
{
    "code": GE-002,
    "message": "게시글을 찾을 수 없습니다"
}

```

```json
{
    "code": GE-009,
    "message": "서버 에러"
}

```

```json
{
    "code": PE-006,
    "message": "게시글이 임시저장 상태가 아닙니다."
}

```

***
### 📌 **임시 등록 게시물 삭제하기**

- **Method**: POST
- **URL:** `/api/posts/temp-delete`
- **Description**: 임시 등록 게시물 삭제하기
- **Request Parameters**:
    - `tempId` : 임시저장 ID
- **Response Status Code**:
    - `200 ok`  : 임시 등록 게시물 삭제 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response:**

```json
{
    "code": GE-001,
    "message": "유저를 찾을 수 없습니다"
}

```

```json
{
    "code": GE-002,
    "message": "게시글을 찾을 수 없습니다"
}

```

```json
{
    "code": GE-009,
    "message": "서버 에러"
}

```

***
### 📌 **임시 등록 게시물 목록 불러오기**

- **Method**: POST
- **URL:**  `/api/posts/temp-posts/list`
- **Description**: 임시 등록 게시물 목록 불러오기
- **Request Parameters**:
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 ok`  : 임시 등록 게시물 목록 불러오기 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response:**

```json
{
    "code": GE-001,
    "message": "유저를 찾을 수 없습니다"
}

```

```json
{
    "code": GE-002,
    "message": "게시글을 찾을 수 없습니다"
}

```

```json
{
    "code": GE-009,
    "message": "서버 에러"
}

```
***
### 📌**현재 사용자가 게시물의 작성자인지 확인**

- **Method**: GET
- **URL**: `/api/posts/is-author/{id}`
- **Description**: 현재 요청을 보낸 사용자가 특정 게시물의 작성자인지 확인
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 ok`  : 성공
- **Response:**
```
{
  "isAuthor": true  // 또는 false
}
```

***
### 📌**게시물 댓글 기능 설정**

- **Method**: POST
- **URL:**  `/api/posts/toggle-comments/{id}`
- **Description**: 특정 게시물의 댓글 기능을 켜거나 끕니다
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 ok`  : 댓글 기능 상태 변경 성공

***
### 📌 **다른사람에게 게시물 좋아요  숨기기 기능**

- **Method**: POST
- **URL:**  `*/api/posts/toggle-like-visibility/{id}*`
- **Description**: 특정 게시물의 좋아요 수를 다른 사용자에게 숨기거나 표시합니다.
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 ok`  : 좋아요 숨기기 상태 변경 성공

***
### 📌 **모든 릴스 불러오기**
- **Method**: GET
- **URL**: `/api/reels`
- **Description**: 모든 릴스 정보 반환
- **Request Parameters**:
    - `HttpServletRequest`: 사용자 인증 및 세션 정보가 포함
- **Response Status Code**:
    - `200 OK`: 릴스 불러오기 성공
- **Response Body**:
```
[
  {
    "reelsId": 1,
    "postId": 123,
    "userId": 456,
    "filename": "example.mp4",
    "filepath": "/videos/example.mp4",
    "filesize": 2048,
    "mimetype": "video/mp4",
    "content": "이것은 릴스 포스트의 내용입니다.",
    "nickname": "user123",
    "profileImageUrl": "/images/profile/user123.png",
    "isBookmarked": false,
    "likeCount": 100,
    "isLiked": true},
  ...
]
```

***
### 📌 **릴스 페이지 불러오기**

- **Method**: GET
- **URL**: `/reels`
- **Description**: 릴스 페이지를 반환 (HTML로 렌더링된 페이지)
- **View Template**: `post/reels`
- **Request Parameters**:
    - `HttpServletRequest`: 사용자 인증 및 세션 정보가 포함
- **Response Status Code**:
    - `200 OK`: 릴스 페이지 반환 성공
- **Response Body**:
    - `Model`에 `reelsList` 추가 후 `post/reels` 템플릿으로 페이지 반환

</aside>

