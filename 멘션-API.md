# 멘션 API

## 멘션 API 목록
### 📌 **멘션 등록**
- **Method**: POST
- **URL**: `/api/mentions/reg`
- **Description**: 멘션 등록
- **Request Parameters**:
    - `postId`: 게시물 ID
    - `commentId`: 댓글 ID
    - `replyId`: 답글 ID
    - `mentionedUserId`: 멘션받는 유저 ID 
    - `content`: 멘션 내용
- **Response Status Code**:
    - `200 OK`: 멘션 데이터 목록
- **Response**:
```json
{
	"data": {
		"mentionId": 1,
		"mentionedUserId": 1,
                "mentionedNickname": "nickname",
                "postId": 1,
                ...
	}
}
```
***